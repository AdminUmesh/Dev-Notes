## 2. Ports used by Qdrant

| Port | Purpose |
|---|---|
| `6333` | HTTP REST API and Web Dashboard |
| `6334` | gRPC API |
| `6335` | Distributed deployment / cluster communication |

For a normal local RAG project, you will commonly connect to:

```text
http://localhost:6333
```

Dashboard:

```text
http://localhost:6333/dashboard
```

---