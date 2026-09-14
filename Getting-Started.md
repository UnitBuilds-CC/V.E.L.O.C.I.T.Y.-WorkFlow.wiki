# Getting Started

Get your first Velocity workflow running in under 5 minutes.

---

## Quick Start (Dev Server)

The fastest way to start is the dev server with built-in UI:

```bash
# Clone and build
git clone https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow.git
cd V.E.L.O.C.I.T.Y.-WorkFlow
cargo build --release -p velocity-dev-server

# Start the dev server
cargo run --release -p velocity-dev-server -- --auth-token "dev-token"
```

Open the UI at `http://localhost:7233` (authenticate with `dev-token`).

---

## Python SDK (5 Minutes)

### Install
```bash
pip install velocity-workflow
```

### Write a Workflow
```python
# hello.py
from velocity_sdk import workflow, activity, VelocityClient

@activity
def greet(name: str) -> str:
    return f"Hello, {name}!"

@workflow
def hello_workflow(name: str) -> str:
    return greet(name)

# Run
client = VelocityClient("localhost:50051", api_key="dev-token")
result = client.execute_workflow("hello-workflow", "World")
print(result)  # "Hello, World!"
```

---

## TypeScript SDK

### Install
```bash
npm install @velocity-workflow/sdk
```

### Write a Workflow
```typescript
import { VctpRpcClient } from '@velocity-workflow/sdk';

const client = new VctpRpcClient('127.0.0.1', 7234);
const token = client.authenticate(
    { apiKey: 'your-api-key', expiresInMs: 3600000 },
    'hs256-secret'
);

const result = await client.startWorkflow('hello-workflow', { name: 'World' });
```

---

## Go SDK

### Install
```bash
go get github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow/server/sdk-go
```

### Write a Client
```go
package main

import (
    "fmt"
    sdk "github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow/server/sdk-go"
)

func main() {
    creds := sdk.NewAPIKeyStaticCredentials("your-api-key")
    client, err := sdk.NewClient("localhost:50051", creds)
    if err != nil {
        panic(err)
    }
    defer client.Close()

    result, err := client.StartWorkflow("hello-workflow", map[string]string{"name": "World"})
    if err != nil {
        panic(err)
    }
    fmt.Println(result)
}
```

---

## Docker (Production)

### Start a Hardened Server
```bash
docker run -d --name velocity \
  -p 7234:7234/udp \
  -p 50051:50051 \
  -p 50052:50052 \
  -p 8095:8095 \
  velocity-server:latest \
  --ip 0.0.0.0 \
  --api-keys "prod-key" \
  --rate-limit-burst 100 \
  --rate-limit-refill 10.0 \
  --audit-enabled
```

### Verify
```bash
# Health check
curl http://localhost:8095/health

# Metrics
curl http://localhost:8095/metrics

# gRPC (with grpcurl)
grpcurl -plaintext -H "x-api-key: prod-key" localhost:50051 list
```

---

## Kubernetes (Production)

```bash
# Install via Helm
helm install velocity ./infra/deploy/helm/velocity \
  --set image.repository=velocity-server \
  --set image.tag=latest \
  --set replicaCount=3

# Check status
kubectl get pods -l app=velocity
kubectl logs -l app=velocity
```

---

## Choosing a Flavor

| I want to... | Use this flavor |
|-------------|----------------|
| Replace Temporal | **Server** (VCTP + gRPC) |
| Replace Restate | **Binary** (NMCP shmem + WS) |
| Replace DBOS | **Embedded** (PostgreSQL) |
| Develop locally | **Dev Server** (built-in UI) |

See [Deployment Flavors](Deployment-Flavors) for detailed comparison.

---

## Next Steps

- [Architecture](Architecture) — understand the slab memory model
- [Security Hardening](Security-Hardening) — configure authentication
- [SDK Guide](SDK-Guide) — all 7 SDKs with examples
- [Production Deployment](Production-Deployment) — Docker and Kubernetes guides
- [Migration Guide](Migration-Guide) — migrate from Temporal, Restate, or DBOS

---

*See also: [Architecture](Architecture) | [Deployment Flavors](Deployment-Flavors) | [SDK Guide](SDK-Guide)*
