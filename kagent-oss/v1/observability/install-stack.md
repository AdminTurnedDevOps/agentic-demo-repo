# kagent + Substrate observability stack

This sends traces, metrics and logs from kagent and Agent Substrate through one OpenTelemetry Collector. Tempo stores the traces, Loki the logs, and kube-prometheus-stack runs Prometheus and Grafana. agentevals scores the agent runs and sends each score back through the Collector as a log event.

```
kagent controller + agents ─┐                ┌─> Tempo       (traces)
Substrate (api, controller, ├─> otel-collector ├─> Loki        (logs)
           atelet, workers) ─┘   (telemetry)   └─> Prometheus  (metrics, scraped on :8889)
```

## 1. Install the  observability and evals stack

### Observability

```bash
kubectl create namespace telemetry

helm upgrade --install tempo tempo \
  --repo https://grafana.github.io/helm-charts \
  -n telemetry -f values/tempo.yaml --wait

helm upgrade --install loki loki \
  --repo https://grafana.github.io/helm-charts \
  -n telemetry -f values/loki.yaml --wait

helm upgrade --install kube-prometheus-stack kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts \
  -n telemetry -f values/kube-prometheus-stack.yaml --wait

helm upgrade --install otel-collector opentelemetry-collector \
  --repo https://open-telemetry.github.io/opentelemetry-helm-charts \
  -n telemetry -f values/otel-collector.yaml --wait

kubectl apply -f manifests/otel-collector-servicemonitor.yaml
kubectl apply -f manifests/agentgateway-podmonitor.yaml
```

`manifests/agentgateway-podmonitor.yaml` scrapes the agentgateway router (ingress) and egress pods in `ate-system` on port 15020.

Install kube-prometheus-stack before applying the ServiceMonitor, because it provides the CRD.

Two settings in these values are easy to get wrong:

- In `values/otel-collector.yaml`, the `transform/harness_native_genai` regex needs doubled backslashes (`\\.`). With a single backslash the Collector fails to parse its config and crash-loops, and nothing reaches the backends.
- In `values/kube-prometheus-stack.yaml`, the Grafana Tempo datasource uses port **3200**. The Tempo Service has no port 3100.


### agentevals

`values/agentevals.yaml` turns on evaluation events and sends them to the Collector over OTLP HTTP. Each score lands in Loki as a `gen_ai.evaluation.result` event that carries the trace and span ID of the turn it scored.

It also loads the key for the LLM judge from the `agentevals-judge` Secret. agentevals reads `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GOOGLE_API_KEY` from its environment, and the LLM-backed metrics (`final_response_match_v2`, `hallucinations_v1` and the `rubric_based_*` metrics) fail without one. This copies the OpenAI key the agents already use from kagent's `default-model-config` Secret, without printing it. Create the Secret before installing, or the pod won't start:

```bash
kubectl create namespace agentevals

kubectl get secret default-model-config -n kagent -o jsonpath='{.data.OPENAI_API_KEY}' | base64 -d \
  | kubectl create secret generic agentevals-judge -n agentevals --from-file=OPENAI_API_KEY=/dev/stdin

helm upgrade --install agentevals oci://ghcr.io/agentevals-dev/agentevals/helm/agentevals \
  --version 0.15.1 -n agentevals \
  -f values/agentevals.yaml --wait
```

The Collector's `traces/agentevals` and `logs/agentevals` pipelines in `values/otel-collector.yaml` send agent telemetry to agentevals. Until agentevals is installed, the Collector logs export errors for them. Those pipelines only forward telemetry from agent runtimes (resources with `kagent.runtime`). agentevals turns any trace without a conversation ID into its own session, so Substrate and agentgateway traces would otherwise fill the UI. They also drop kagent's per-chunk TaskStore spans, because agentevals keeps only the first 10,000 spans of a trace.

Check that agentevals receives sessions after you chat with an agent:

```bash
kubectl get --raw "/api/v1/namespaces/agentevals/services/agentevals:8001/proxy/api/streaming/sessions" | jq '.data'
```

This leaves the Substrate and kagent telemetry settings in place. They then log export errors until you point them somewhere else.

## 2. Point Substrate at the Collector

```bash
helm upgrade substrate oci://ghcr.io/kagent-dev/substrate/helm/substrate \
  --version 1.0.1 -n ate-system \
  -f values/substrate.yaml --wait --timeout 10m
```

`values/substrate.yaml` holds the full set of values for the release, so this doesn't use `--reuse-values`. It sends `ate-api-server`, `ate-controller`, `atelet` and the workers to the Collector, with trace sampling at 100%.

It also enables the `GoldenEgressPolicy` preview gate. kagent 1.0.0-rc3 and later set a golden egress policy on every ActorTemplate. Without the gate, Substrate rejects them and Agents show `Ready=False` with reason `ActorTemplateRejected`.

## 3. Point kagent at the Collector

`config.telemetry` covers the kagent controller, and `config.runtimeDefaults.telemetry` covers the agents. `captureContent` puts prompts, responses and tool arguments on spans. agentevals needs that to score responses, so don't use sensitive data in the demo.

```bash
OTEL=http://otel-collector.telemetry.svc.cluster.local:4317

helm upgrade kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent \
  --version "$(helm get metadata kagent -n kagent -o json | jq -r .version)" \
  -n kagent --reuse-values \
  --set-string config.telemetry.traces.endpoint=$OTEL \
  --set-string config.telemetry.metrics.endpoint=$OTEL \
  --set-string config.telemetry.logs.endpoint=$OTEL \
  --set-string config.runtimeDefaults.telemetry.traces.endpoint=$OTEL \
  --set-string config.runtimeDefaults.telemetry.metrics.endpoint=$OTEL \
  --set-string config.runtimeDefaults.telemetry.logs.endpoint=$OTEL \
  --set config.runtimeDefaults.telemetry.captureContent=true \
  --wait
```

If you changed the model API key in the kagent UI, this upgrade can conflict with the chart's `default-model-config`. See the note in [recover/README.md](../recover/README.md#prerequisites).

kagent bakes telemetry settings into each agent revision. Wait until each Agent's desired and latest revisions match, and use a new chat after that:

```bash
kubectl get agents -n kagent \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,DESIRED:.status.desiredRevision,LATEST:.status.latestSuccessfulRevision'
```

## What gets scraped?

```
│ kagent controller                                           │ traces, metrics, logs                                    │
├─────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ Agents (kagent runtimes such as smoke-agent)                │ traces (invoke_agent, chat, execute_tool), metrics, logs │
├─────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ Substrate (ate-api-server, ate-controller, atelet, workers) │ traces, metrics, logs                                    │
├─────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ agentgateway router and egress                              │ traces, access logs                                      │
├─────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ agentevals                                                  │ logs (the gen_ai.evaluation.result score events)
```

### What about gentgateway

Agentgateway is both the ingress and egress for Agent Substrate.

- Two endpoints: both gateways serve `:15020/metrics`, but the port is named `gw-metrics` on the router and stats on egress. Each pod only has one of those names, so each pod is scraped once.

`agentgateway-podmonitor.yaml` is needed because the router has a prometheus.io/scrape annotation, but kube-prometheus-stack ignores it. There are no network changes needed for this because Substrate's `ate-system-observability` NetworkPolicy already allows ingress on both port names.

Once it's applied you'll get:
- `agentgateway_requests_total`, by route and status
- `agentgateway_request_duration_seconds`
- `agentgateway_upstream_call_duration_seconds`
- `agentgateway_atenet_router_route_duration_seconds`, router only

## Demo

The demo runs two agents with the same prompt and tools on different models, scores the cheaper one against the other with agentevals, then follows the same turns through Grafana: the agent's traces and metrics, and the agentgateway traffic in Substrate.

### 1. **Open the port-forwards**, each in its own terminal

```bash
kubectl port-forward -n kagent svc/kagent-ui 8081:8080                        # kagent UI
kubectl port-forward -n kagent svc/kagent-controller 8083:8083                # kagent CLI
kubectl port-forward -n agentevals svc/agentevals 8001:8001                   # agentevals UI
kubectl port-forward -n telemetry svc/kube-prometheus-stack-grafana 3000:80   # Grafana
```

Grafana's login is `admin`, and the password is in the chart's Secret:

```bash
kubectl get secret -n telemetry kube-prometheus-stack-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

### 2. Generate traffic

#### From The CLI

The kagent CLI talks to the controller at `http://localhost:8083` as `admin@kagent.dev` in the `kagent` namespace by default. Each run creates a new session, and every session shows up in agentevals (because the Collector forwards every span from a kagent agent runtime to agentevals and agentevals groups those spans into sessions using the `gen_ai.conversation.id` that the runtime puts on each kagent session ID) as one conversation with two turns:

```bash
AGENTS=(smoke-agent)
RUNS=2

for agent in "${AGENTS[@]}"; do
  for run in $(seq 1 "$RUNS"); do
    session=$(kagent agent session create --agent "$agent" -o json | jq -r .session.id)
    echo "== $agent run $run ($session)"
    kagent agent invoke --session "$session" \
      -t "Use your tools to list the namespaces in this cluster, then tell me how many pods are running in the kagent namespace. Answer in two short sentences."
    kagent agent invoke --session "$session" \
      -t "Now use your tools to list the services in the agentevals namespace. One sentence."
  done
done
```

Add `-S` to `kagent agent invoke` to stream the answers on stage.

Check that agentevals received the sessions. Each one is marked complete a few seconds after its last answer:

```bash
kubectl get --raw "/api/v1/namespaces/agentevals/services/agentevals:8001/proxy/api/streaming/sessions" \
  | jq '.data[] | {sessionId, spanCount, isComplete}'
```

#### From The UI

The kagent UI creates sessions through the same controller API as the CLI, so each UI chat shows up in agentevals as one session, the same way.

1. Open http://localhost:8081 (the `kagent-ui` port-forward from step 1) and select `smoke-agent`.
2. Start a **New chat**. The UI also calls it **New conversation** in a few places. Both create a new session.
3. Send both prompts in that one chat. One chat with two messages is one agentevals session with two turns.
4. For a second session to compare, start another **New chat** and send the same two prompts again.

Check that agentevals received the chats with the same command as in the CLI steps above.


### 3. Agent data in Grafana

1. Open http://localhost:3000
2. Go to **Explore**.
3. Choose the **Tempo** data source
4. Switch the query type to **TraceQL**
5. Run this to find the agent turns:

```
{resource.service.name="smoke-agent" && name=~"invoke_agent.*"}
```

Open a trace. A turn reads top to bottom:

- the A2A request that entered through the kagent controller
- `invoke_agent`
- the model calls, with model and token counts
- the tool calls to `kagent-tool-server`

6. Choose the **Prometheus** data source
7. Look up the `kagent_runtime_revision_gc_duration_seconds_bucket` metric

### 4. agentgateway data in Grafana

Agent Substrate runs two agentgateway instances in `ate-system`:

- `atenet-router` is the ingress. It routes kagent controller → actor traffic and wakes suspended actors.
- `atenet-egress` is the egress. It intercepts every outbound call an actor makes, such as LLM APIs and MCP servers.

1. Choose the **Loki** data source
2. Switch the query editor (on the right side) from **Builder** to **Code**
3. Run the following query:

```
{service_name="agentgateway"}
```

### 5. Score the agents in agentevals

agentevals sends every score to the Collector as a `gen_ai.evaluation.result` log event, with the trace and span ID of the turn it scored. Because the `otel-collector.yaml` has the value to forward collected data to agentevals, that's how it shows up.

1. Open kagent
2. Prompt your agent in two separate sessions the same prompt: "What's the status of my Pods in the ate-system Namespace"
3. Open http://localhost:8001
4. Click **Local Development** - Each chat is one session card with two turns.
5. On a `smoke-agent` session card, click **Set as EvalSet**.
6. Click **Continue to Evaluation**.
7. Under **Evaluation Settings**, set **Judge Model** to `openai/gpt-4o`.
8. Select the metrics and click **Run Evaluation**:
   - `tool_trajectory_avg_score`: checks that each turn called the same tools with the same arguments. Set the match type to `ANY_ORDER` if the order doesn't matter.
   - `response_match_score`: compares each answer with the golden one (ROUGE-1 text overlap).
   - `final_response_match_v2`: has the judge model decide whether each answer means the same as the golden one, so different wording of the same answer still passes. It needs the judge key.
9. Click another `smoke-agent` session in the results to compare its expected and actual tool calls turn by turn. It shows how much the same agent varies from run to run.