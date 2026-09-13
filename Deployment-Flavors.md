# Deployment Flavors

V.E.L.O.C.I.T.Y.-WorkFlow ships in three deployment flavors, each sharing the same core Rust engine but optimized for different use cases.

---

## Flavor Comparison

| Feature | Server | Binary | Embedded |
|---------|--------|--------|----------|
| **Transport** | VCTP (UDP) + gRPC | NMCP (shmem + WS) + HTTP | NMCP (shmem + WS) + PostgreSQL |
| **Persistence** | WAL (slab files) | WAL (slab files) | PostgreSQL |
| **Use case** | Temporal replacement | Restate replacement | DBOS replacement |
| **Default ports** | 7234 (VCTP), 50051 (gRPC), 50052 (gRPC+TLS), 8095 (health) | 7233 (HTTP), 8233 (UI), 8093 (health) | 8080 (HTTP), 8234 (UI), 8094 (health) |
| **Admin UI** | .NET gRPC+HTTP (port 5000) | Built-in Hyper (port 8233) | Built-in Hyper (port 8234) |
| **Memory** | ~15 MB | ~12 MB | ~10 MB + PostgreSQL |
| **Binary** | `velocity-workflow-server` | `velocity-classic-server` | `velocity-embedded-server` |
| **SDK transport** | gRPC | NMCP WS | NMCP WS |

---

## Flavor 1: Server (VCTP + WAL)

The Server flavor replaces Temporal. It uses VCTP (zero-copy UDP) for maximum throughput and the WAL for durability.

### When to use
- Migrating from Temporal
- Maximum performance requirements
- Full 33-RPC BenchmarkService compatibility
- Multi-node Raft consensus

### Quick start
```bash
cargo run --release -p velocity-workflow-server -- \
  --ip 0.0.0.0 \
  --vctp-port 7234 \
  --api-keys "prod-key" \
  --tls-cert /certs/server.crt \
  --tls-key /certs/server.key
```

### Endpoints
| Port | Protocol | Purpose |
|------|----------|---------|
| 7234 | VCTP/UDP | Data plane (auth required) |
| 50051 | gRPC | Data plane (auth required) |
| 50052 | gRPC+TLS | Data plane with TLS |
| 8095 | HTTP | Health/readiness/metrics |

---

## Flavor 2: Binary (NMCP + WAL)

The Binary flavor replaces Restate. It uses NMCP (shared memory + WebSocket) for local workers and remote clients.

### When to use
- Local worker deployments (shmem fast path)
- Remote client access (WebSocket)
- Temporal-compatible HTTP API
- Development and testing (dev-server variant)

### Quick start
```bash
# Classic server (production)
cargo run --release -p velocity-classic-server -- \
  --ws-bind 0.0.0.0:8233 \
  --api-keys "prod-key"

# Dev server (development with UI)
cargo run --release -p velocity-dev-server -- \
  --auth-token "dev-token" \
  --tls-cert /certs/server.crt \
  --tls-key /certs/server.key
```

### Dev Server features
- Built-in web UI dashboard (`/`)
- Workflow detail views (`/workflows/*`)
- Schedule, task queue, and batch operation pages
- TLS support with auto-generated or custom certificates
- Bearer token authentication on all routes except `/health`

---

## Flavor 3: Embedded (PostgreSQL)

The Embedded flavor replaces DBOS. It uses PostgreSQL for persistence, providing a DBOS-compatible in-process execution model.

### When to use
- Migrating from DBOS
- PostgreSQL-backed durability
- Embedded in-process execution
- Multi-region disaster recovery

### Quick start
```bash
cargo run --release -p velocity-embedded-server -- \
  --ws-bind 0.0.0.0:8234 \
  --api-keys "prod-key" \
  --pg-host localhost \
  --pg-port 5432 \
  --pg-database velocity \
  --pg-user velocity \
  --pg-password "secure-password"
```

### Multi-Region DR
The Embedded flavor supports cross-region disaster recovery:
- **Primary region**: read-write PostgreSQL
- **Replica regions**: read-only replicas with automatic failover
- **DB schema**: `005_add_multi_region_tables.sql` defines replication tables
- **Failover**: automatic promotion of replica to primary

---

## .NET Admin Server

All flavors can be wrapped by the .NET `Velocity.Workflow.Server` which provides:
- **gRPC services**: `WorkflowGrpcService`, `AdminGrpcService`
- **REST API**: `/api/*` endpoints with JWT authentication
- **SSE events**: real-time workflow updates
- **Prometheus metrics**: `/metrics` endpoint
- **TLS**: auto-generated self-signed cert (dev) or custom cert (production)

### Ports
| Port | Protocol | Purpose |
|------|----------|---------|
| 5000 | HTTP | REST API + Web UI |
| 50051 | gRPC | Workflow operations |
| 50052 | gRPC+TLS | Encrypted gRPC |

---

*See also: [Architecture](Architecture) | [Security Hardening](Security-Hardening) | [Configuration Reference](Configuration-Reference)*
