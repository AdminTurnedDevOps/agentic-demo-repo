# Frontend for an MCP server running in an Actor

A kagent Agent can't call an MCP server that runs as an Agent Substrate Actor directly. The only way into an Actor is `atenet-router`, and the router admits a request only when:

- the caller presents an mTLS client certificate whose SPIFFE ID is on the router's allowlist, and
- the request carries `ate-target-actor: <atespace>/<actor>`.

A `RemoteMCPServer` only takes a URL, so it can do neither. The frontend is a small reverse proxy, deployed as a normal Kubernetes Deployment and Service, that does both for you.

```text
Agent Actor ──▶ atenet-egress ──▶ mcp-frontend Service ──mTLS + ate-target-actor──▶ atenet-router ──▶ MCP Actor (mcp/testmcp-1)
```

Substrate's identity guide documents this pattern for Actor-to-Actor calls. Per-atespace ingress authorization ([agent-substrate/substrate#3589](https://github.com/agent-substrate/substrate/issues/3589)) is planned to remove the need for it.

## Prerequisites

- Kubernetes 1.37+ with the PodCertificate and ClusterTrustBundle APIs (GKE 1.37+, or kind with the gates enabled).
- kagent 1.0.x and its Agent Substrate runtime, installed with `kagent install`. These steps assume its default names: Substrate in `ate-system` as Helm release `substrate`.
- The MCP Actor from [`../mcp/mcp-in-actor`](../mcp/mcp-in-actor), created as `testmcp-1` in atespace `mcp`.
- `kubectl` 1.37+, `kubectl ate`, `helm` 3.x or 4.x, and a container registry you can push to.

## 1. Build the reverse proxy

Write or pick a reverse proxy that does the following:

1. Forwards every request to `https://atenet-router.ate-system.svc:443`.
2. Sets `ate-target-actor: mcp/testmcp-1` from its own configuration. It must overwrite any value the caller sent, or a caller could pick any Actor.
3. Presents the pod's podidentity certificate as its TLS client certificate. The kubelet rotates this certificate in place, so the proxy has to reload it, for example on every TLS handshake. The file is a single PEM bundle holding both the private key and the certificate chain.
4. Verifies the router's certificate against the `servicedns.podcert.ate.dev` trust bundle, with server name `atenet-router.ate-system.svc`.
5. Streams responses without buffering. MCP Streamable HTTP and SSE responses arrive in pieces.

Any of these work:

- A small Go program built on `net/http/httputil.ReverseProxy`. This is the shortest path, and the kagent controller loads its router client certificate the same way (`kagent/go/core/internal/substrate/client.go`).
- Envoy or agentgateway, if you configure a client certificate that's loaded from a file and reloaded when it changes.

Build the image, push it, and pin it by digest.

## 2. Deploy it

Create a namespace and a dedicated ServiceAccount. The ServiceAccount sets the frontend's SPIFFE ID, which the router allowlist needs in step 3:

```text
spiffe://cluster.local/ns/mcp-frontend/sa/mcp-frontend
```

Mount the same two projected volumes the kagent controller uses to reach the router (`kagent/helm/kagent/templates/controller-deployment.yaml`):

```yaml
volumes:
- name: substrate-servicedns           # CA that signed the router's certificate
  projected:
    sources:
    - clusterTrustBundle:
        signerName: servicedns.podcert.ate.dev/identity
        labelSelector:
          matchLabels:
            podcert.ate.dev/canarying: live
        path: trust-bundle.pem
- name: substrate-podidentity          # this pod's client certificate and key
  projected:
    sources:
    - podCertificate:
        signerName: podidentity.podcert.ate.dev/identity
        keyType: ECDSAP256
        credentialBundlePath: credential-bundle.pem
```

Mount them at `/run/substrate-servicedns` and `/run/substrate-podidentity`, and point the proxy at:

- `/run/substrate-servicedns/trust-bundle.pem` as the router CA.
- `/run/substrate-podidentity/credential-bundle.pem` as the client certificate and key.

Expose it with a Service named `mcp-frontend` on port `8080`, so the URL matches the `RemoteMCPServer` in [`../agent-and-connect.yaml`](../agent-and-connect.yaml):

```text
http://mcp-frontend.mcp-frontend.svc.cluster.local:8080/mcp
```

Give the proxy its own health endpoint for the readiness probe, at a path the MCP server doesn't use. Probing `/mcp` would send traffic through the router and wake the Actor.

## 3. Allowlist the frontend on the router

Add the frontend's SPIFFE ID to `atenetRouter.ingressAllowedSPIFFEIDs` in the Substrate chart. The list replaces the existing one, so start from the current values and keep every ID already there, including the kagent controller's:

```bash
helm -n ate-system get values substrate -o yaml
```

Write the full list to `allowlist.yaml`:

```yaml
atenetRouter:
  ingressAllowedSPIFFEIDs:
    - "spiffe://cluster.local/ns/kagent/sa/kagent-controller"   # keep the IDs you already have
    - "spiffe://cluster.local/ns/mcp-frontend/sa/mcp-frontend"
```

Upgrade the release at its current version:

```bash
helm upgrade substrate oci://ghcr.io/kagent-dev/substrate/helm/substrate \
  --version "$(helm -n ate-system get metadata substrate -o json | jq -r .version)" \
  -n ate-system --reuse-values -f allowlist.yaml
```

The router's NetworkPolicy already admits any source on port 443, so the frontend needs no other network change to reach it. The mTLS allowlist is the access control.

## 4. Restrict who can call the frontend

Any client of the router on the allowlist can reach every Actor, so the frontend is the only access control in front of the MCP server. Two callers need access:

- Agent Actors, which reach it through `atenet-egress`.
- The kagent controller, which calls the URL directly from its own pod to discover tools for `status.discoveredTools` and the UI.

Admit only those two:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-gateway
  namespace: mcp-frontend
spec:
  podSelector:
    matchLabels:
      app: mcp-frontend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ate-system
      podSelector:
        matchLabels:
          app: atenet-egress
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kagent
      podSelector:
        matchLabels:
          app.kubernetes.io/name: kagent
          app.kubernetes.io/component: controller
    ports:
    - protocol: TCP
      port: 8080
```

To check which agent is calling, set `actorJwt` on the `RemoteMCPServer`, for example `audiences: ["mcp-frontend"]`. `atenet-egress` then attaches a JWT that identifies the calling Agent Actor. The frontend can verify it against `https://idp.ate-system.svc/openid/v1/jwks`. Two side effects:

- `actorJwt` can't be combined with an `Authorization` header in `headersFrom`.
- The controller can't get an actor JWT, so with `actorJwt` set it doesn't discover tools. Tools are discovered inside the Agent's Actor at run time instead, and `status.discoveredTools` stays empty.

## 5. Point the RemoteMCPServer at the frontend

Use the Service's full DNS name. Actor DNS only answers hostnames in the egress policy, so a short name like `mcp-frontend` doesn't resolve. kagent adds the frontend's origin to the Agent's egress policy automatically, so you don't need an `EgressPolicy`.

```bash
kubectl apply -f ../agent-and-connect.yaml
kubectl -n kagent get rmcps lab-mcp
kubectl -n kagent get rmcps lab-mcp -o jsonpath='{.status.discoveredTools[*].name}'
```

`discoveredTools` should list `add`, `echo`, `get_count`, `increment`, and `server_info`. This confirms the frontend, router, and MCP Actor path from the controller. The Agent's own path, through `atenet-egress`, is confirmed only when the Agent calls a tool in a conversation.

Don't set `headersFrom` on this `RemoteMCPServer`. testmcp needs no auth, and the controller reads every `headersFrom` Secret itself. A missing Secret fails discovery with `failed to resolve RemoteMCPServer headers`.

## Troubleshooting

| Symptom | Check |
|---|---|
| Frontend logs a TLS error | The `podCertificate` volume is mounted, and the cluster serves the PodCertificate API |
| Router returns 403 | The frontend's SPIFFE ID is in `ingressAllowedSPIFFEIDs`, and the upgrade finished |
| Router returns 404 | `ate-target-actor` names an existing Actor (`kubectl ate get actor testmcp-1 -a mcp`) |
| Router returns 503 | No worker has room for the Actor (`kubectl ate get workers`) |
| `discoveredTools` is empty | Frontend logs, then `kubectl ate logs actor testmcp-1 -a mcp` |
| Actor is `CRASHED` | `kubectl ate revert actor testmcp-1 -a mcp` |
