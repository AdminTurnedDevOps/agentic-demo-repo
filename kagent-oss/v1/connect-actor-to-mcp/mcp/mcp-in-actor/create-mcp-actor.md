# Create the MCP Actor

Run from this directory. Use a `kubectl ate` identity with permission to create
atespaces and Actors. The template selects the `kagent/kagent-default` WorkerPool
and uses the cluster-wide snapshot location. Confirm the pool is ready and has
capacity for the MCP Actor and the consuming agent. Use those WorkerPool labels
or update `mcp-template.yaml` to match your pool.

```bash
kubectl ate create atespace mcp
kubectl ate create actor-template -f mcp-template.yaml
kubectl ate get actor-template my-mcp -a mcp -o yaml
kubectl ate create actor testmcp-1 --template=my-mcp -a mcp
kubectl ate get actor testmcp-1 -a mcp
```

Skip `create atespace` if `mcp` already exists. The frontend's first MCP request
can wake the Actor. Continue with the [frontend setup](../../frontend/README.md).
