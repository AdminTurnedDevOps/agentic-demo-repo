# Frontend for an MCP server running in an Actor

A kagent Agent can't call an MCP server that runs as an Agent Substrate Actor directly. The only way into an Actor is `atenet-router`, and the router admits a request only when:

- the caller presents an mTLS client certificate whose SPIFFE ID is on the router's allowlist, and
- the request carries `ate-target-actor: <atespace>/<actor>`.

A `RemoteMCPServer` accepts a URL and request headers. It has no setting for the router's mTLS client certificate. The frontend uses its own pod certificate and sets the Actor target before forwarding MCP requests. Deploy it as a Kubernetes Deployment and ClusterIP Service.

```text
Agent Actor ──▶ atenet-egress ──▶ mcp-frontend Service ──mTLS + ate-target-actor──▶ atenet-router ──▶ MCP Actor (mcp/testmcp-1)
```

## Prerequisites

- Kubernetes 1.37+ with the PodCertificate and ClusterTrustBundle APIs (GKE 1.37+, or kind with the gates enabled).
- kagent 1.0.x and its Agent Substrate runtime, installed with `kagent install`. These steps assume kagent namespace `kagent`, Substrate release `substrate` in `ate-system`, and cluster DNS domain `cluster.local`.
- A ready `kagent/kagent-default` WorkerPool with capacity for the MCP Actor and the consuming Agent, and a working `default-model-config` in `kagent`.
- [Create the MCP Actor](../mcp/mcp-in-actor/create-mcp-actor.md) as `testmcp-1` in atespace `mcp` before connecting kagent.
- NetworkPolicy enforcement. The frontend relies on the ingress policy to restrict access to its unauthenticated HTTP endpoint. Verify enforcement before applying the Deployment, especially on GKE Standard clusters.
- `kubectl` compatible with your cluster, `kubectl ate`, `helm` with `get metadata`, `jq`, Docker Buildx, and a container registry the cluster can pull from and you can push to.

## 1. Build the reverse proxy

Run the following steps from this directory. The included [Go proxy](main.go) does the following:

1. Forwards `GET`, `POST`, and `DELETE` on `/mcp` to `https://atenet-router.ate-system.svc:443`. The router's HTTPS path targets Actor port `80`.
2. Sets `ate-target-actor: mcp/testmcp-1` from its own configuration. It must overwrite any value the caller sent, or a caller could pick any Actor.
3. Presents the pod's podidentity certificate as its TLS client certificate. The kubelet rotates this certificate in place, so the proxy has to reload it, for example on every TLS handshake. The file is a single PEM bundle holding both the private key and the certificate chain.
4. Verifies the router's certificate against the `servicedns.podcert.ate.dev` trust bundle, with server name `atenet-router.ate-system.svc`.
5. Preserves MCP session and protocol headers and flushes streaming responses. It strips incoming `Authorization` before forwarding to `testmcp`.

The client certificate is reloaded on each new TLS handshake. The CA trust bundle is loaded at startup. Restart the frontend after a router CA rotation so it loads the updated bundle. An Envoy or Agentgateway implementation can also work with equivalent routing, certificate reload, and streaming behavior.

Build and push the image, then read its digest. Replace `FRONTEND_REPO` with your registry and repository.

```bash
FRONTEND_REPO=registry.example.com/my-project/mcp-frontend
build_metadata=$(mktemp)
docker buildx build --platform linux/amd64,linux/arm64 \
  --tag "$FRONTEND_REPO:demo" --metadata-file "$build_metadata" --push . &&
  FRONTEND_DIGEST=$(jq -er '."containerimage.digest"' "$build_metadata")
```

## 2. Deploy it

[`deploy.yaml`](deploy.yaml) creates a namespace, dedicated ServiceAccount, NetworkPolicy, Deployment, and ClusterIP Service. Apply it with the image digest from step 1.

```bash
test -n "$FRONTEND_DIGEST" &&
  sed "s|mcp-frontend:replace-me|$FRONTEND_REPO@$FRONTEND_DIGEST|" deploy.yaml \
  | kubectl apply -f -
kubectl -n mcp-frontend rollout status deploy/mcp-frontend --timeout=5m
```

The ServiceAccount sets the frontend's SPIFFE ID, which the router allowlist needs in step 3:

```text
spiffe://cluster.local/ns/mcp-frontend/sa/mcp-frontend
```

The Deployment mounts the same two projected volumes the kagent controller uses to reach the router (`kagent/helm/kagent/templates/controller-deployment.yaml`):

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

The proxy reads the projected files at:

- `/run/substrate-servicedns/trust-bundle.pem` as the router CA.
- `/run/substrate-podidentity/credential-bundle.pem` as the client certificate and key.

The Service exposes port `8080`, matching the `RemoteMCPServer` in [`../agent-and-connect.yaml`](../agent-and-connect.yaml):

```text
http://mcp-frontend.mcp-frontend.svc.cluster.local:8080/mcp
```

The readiness probe uses the frontend's local `/healthz` endpoint. Probing `/mcp` would send traffic through the router and wake the Actor.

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
chart_version=$(helm -n ate-system get metadata substrate -o json | jq -er .version) &&
  helm upgrade substrate oci://ghcr.io/kagent-dev/substrate/helm/substrate \
    --version "$chart_version" -n ate-system --reuse-values -f allowlist.yaml \
    --wait --timeout 5m
```

The chart's router NetworkPolicy admits traffic to its HTTPS pod port. The Service exposes it on `443`; the mTLS allowlist controls which pod identities may route to Actors. Keep the frontend ID in your Substrate install values if you rerun `kagent install`.

## 4. Restrict who can call the frontend

The router allowlist grants its members reachability to every Actor. The frontend always targets one Actor, so a caller of this frontend cannot select a different one. Its NetworkPolicy admits two workload types:

- Agent Actors, which reach it through `atenet-egress`.
- The kagent controller, which calls the URL directly from its own pod to discover tools for `status.discoveredTools` and the UI.

The manifest includes this policy. Adjust the selectors if you changed the release names or labels:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mcp-frontend-ingress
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

The NetworkPolicy distinguishes the shared egress gateway from other pods. It does not distinguish individual Agent Actors. For per-Actor authorization, extend the proxy to validate the JWT signature, issuer, audience, and expiration and authorize the Actor identity before forwarding. Then set `actorJwt` on the `RemoteMCPServer`, for example `audiences: ["mcp-frontend"]`. `atenet-egress` attaches the calling Actor's JWT. Use the configured issuer's OIDC discovery and trust its ServiceDNS CA. With default values its JWKS endpoint is `https://idp.ate-system.svc/openid/v1/jwks`. Two side effects:

- `actorJwt` can't be combined with an `Authorization` header in `headersFrom`.
- The controller can't get an actor JWT, so with `actorJwt` set it doesn't discover tools. Tools are discovered inside the Agent's Actor at run time instead, and `status.discoveredTools` stays empty.

## 5. Point the RemoteMCPServer at the frontend

Use the Service's full DNS name. Actor DNS only answers hostnames in the egress policy, so a short name like `mcp-frontend` doesn't resolve. kagent adds the frontend's origin to the Agent's egress policy when the Agent references the server. If you use a different cluster DNS domain, update `spec.url`. The Harness snapshot URI assumes bundled RustFS. For external storage, set `spec.substrate.snapshotPolicy.location` to your configured URI before applying.

```bash
kubectl apply -f ../agent-and-connect.yaml
kubectl -n kagent wait --for=condition=Accepted rmcps/lab-mcp --timeout=3m
kubectl -n kagent get rmcps lab-mcp -o jsonpath='{.status.discoveredTools[*].name}'
kubectl -n kagent wait --for=condition=Ready agent/mcp-lab --timeout=5m
```

`discoveredTools` should list `add`, `echo`, `get_count`, `increment`, and `server_info`. This confirms the frontend, router, and MCP Actor path from the controller. To verify the Agent Actor path through `atenet-egress`, start a new `mcp-lab` conversation in the kagent UI and ask it to call `add` with `2` and `3`. Confirm the trace shows the MCP tool call returning `5`.

Don't set `headersFrom` on this `RemoteMCPServer`. testmcp needs no auth, and the controller reads every `headersFrom` Secret itself. A missing Secret fails discovery with `failed to resolve RemoteMCPServer headers`.

## Troubleshooting

| Symptom | Check |
|---|---|
| Frontend logs a TLS error | Check both projected volumes, the `PodCertificateRequest` API, the router certificate's DNS name, and the ServiceDNS CA |
| Router returns 403 | The frontend's SPIFFE ID is in `ingressAllowedSPIFFEIDs`, and the upgrade finished |
| `/mcp` returns 404 | Check for a router error and confirm the Actor exists (`kubectl ate get actor testmcp-1 -a mcp`). A 404 after initialization can also indicate an expired MCP session |
| Router returns 503 | Check the response for a pending resume, unavailable control plane, or lack of worker capacity (`kubectl ate get workers`) |
| `discoveredTools` is empty | Frontend logs, then `kubectl ate logs actor testmcp-1 -a mcp` |
| Actor is `CRASHED` | `kubectl ate revert actor testmcp-1 -a mcp` |
