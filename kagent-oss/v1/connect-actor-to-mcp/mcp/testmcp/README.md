# testmcp

A small [FastMCP](https://gofastmcp.com) server for testing MCP on Agent Substrate. It serves MCP over Streamable HTTP at `/mcp` on port 80, plus a `/healthz` check. Its counter and start time live in process memory, so you can see whether an actor came back from a memory snapshot (state kept) or a cold start (state reset).

Image: `docker.io/adminturneddevops/testmcp:0.1.0` (public, `linux/amd64` and `linux/arm64`)

Digest: `sha256:5c56cc1cf60d140eff36af59a57732ca6931c2d82373fbebf7e289ef6aaefa5d`

## Tools

| Tool | What it does |
|---|---|
| `echo(message)` | Returns the message |
| `add(a, b)` | Returns `a + b` |
| `increment(by=1)` | Adds to the in-memory counter, returns the new value |
| `get_count()` | Returns the counter |
| `server_info()` | Hostname, PID, start time, uptime |

## Prerequisites

- Python 3.13 and [uv](https://docs.astral.sh/uv/) 0.10+
- Docker 29+ with buildx (multi-platform push needs a builder that supports `linux/amd64,linux/arm64`, such as Docker Desktop)

## Quickstart

```bash
make setup   # create .venv and install pinned deps
make test    # pytest: in-memory and real HTTP tests
make lint    # mypy --strict
make smoke   # build the image, wait for its health check, call tools over HTTP
make run     # serve on http://localhost:8080/mcp
```

Connect any MCP client that speaks Streamable HTTP to `http://localhost:8080/mcp`.

`HOST` and `PORT` env vars change the listen address (default `0.0.0.0:80`). The container runs as UID 65532. Docker and both Substrate sandbox classes let non-root processes bind port 80.

## Publish

```bash
make push                 # tests + mypy, then multi-arch build and push
make push TAG=0.2.0       # new version
```

## Run as a Substrate actor

An example ActorTemplate, following the shape of the Substrate `counter` demo. Set `workerSelector` to match your WorkerPool's labels and size `resources` to its per-worker capacity.

```yaml
metadata:
  atespace: mcp
  name: testmcp
workerSelector:
  matchLabels:
    workload: testmcp
containers:
- name: testmcp
  image: docker.io/adminturneddevops/testmcp:0.1.0@sha256:5c56cc1cf60d140eff36af59a57732ca6931c2d82373fbebf7e289ef6aaefa5d
  wakeupProbe:
    httpGet:
      path: /healthz
      port: 80
resources:
  limits:
    cpuMillicores: 1000
    memoryBytes: 536870912
snapshotConfig:
  preferredFidelity: SNAPSHOT_FIDELITY_MEMORY
```

```bash
kubectl ate create atespace mcp
kubectl ate create actor-template -f testmcp-template.yaml
kubectl ate create actor testmcp-alice -a mcp --template testmcp
kubectl ate proxy actor testmcp-alice -a mcp   # local :8000 -> actor :80
```

Then point an MCP client at `http://localhost:8000/mcp`. Call `increment`, suspend and resume the actor, and call `get_count`: with `SNAPSHOT_FIDELITY_MEMORY` the count survives.

## Layout

```text
server.py            FastMCP server
tests/               pytest suite
Dockerfile           multi-stage build, base pinned by digest
smoke-test.sh        runs the image and calls it over HTTP
pyproject.toml       deps and tool config
requirements*.txt    pinned direct dependencies
Makefile             setup, test, lint, build, run, smoke, push, clean
```
