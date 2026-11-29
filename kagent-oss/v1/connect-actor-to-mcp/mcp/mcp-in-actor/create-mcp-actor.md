```
kubectl ate create actor-template -f mcp-template.yaml
```

```
kubectl ate get actor-template my-mcp -a mcp -o yaml
```

```
kubectl ate create actor testmcp-1 --template=my-mcp -a mcp
```

```
kubectl ate get actor testmcp-1 -a mcp
```