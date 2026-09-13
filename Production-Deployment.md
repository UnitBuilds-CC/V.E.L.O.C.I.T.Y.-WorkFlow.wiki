# Production Deployment

This page covers Docker images, Kubernetes Helm charts, scaling strategies, and disaster recovery.

---

## Docker Images

### Server Flavor
```bash
# Build
docker build -f server/docker/Dockerfile -t velocity-server:latest .

# Run (hardened)
docker run -d --name velocity \
  -p 7234:7234/udp \
  -p 50051:50051 \
  -p 50052:50052 \
  -p 8095:8095 \
  -v /certs:/certs:ro \
  -u 999:999 \
  velocity-server:latest \
  --ip 0.0.0.0 \
  --api-keys "prod-key" \
  --jwt-secret "hs256-secret" \
  --tls-cert /certs/server.crt \
  --tls-key /certs/server.key \
  --rate-limit-burst 100 \
  --rate-limit-refill 10.0 \
  --audit-enabled
```

### Image Details
- **Base**: Ubuntu 24.04 (runtime stage)
- **User**: non-root (uid 999, `velocity`)
- **TLS cert**: Self-signed PFX generated at build time for .NET server; mount your own for production
- **Size**: ~80 MB (server flavor)

### .NET Admin Server
The Dockerfile at `server/docker/Dockerfile` builds a multi-stage image:
1. **Rust 1.88** â€” compiles the Rust engine
2. **.NET SDK 10.0-preview** â€” compiles the admin server
3. **ASP.NET runtime** â€” final runtime stage

---

## Kubernetes Deployment

### Helm Chart
```bash
# Install
helm install velocity ./infra/deploy/helm/velocity \
  --set image.repository=velocity-server \
  --set image.tag=latest \
  --set replicaCount=3

# Upgrade
helm upgrade velocity ./infra/deploy/helm/velocity
```

### kind Cluster (Development/Testing)
```bash
kind create cluster --name velocity-test
kind load docker-image velocity-server:latest --name velocity-test

helm install velocity ./infra/deploy/helm/velocity \
  -f ./infra/deploy/helm/velocity/kind-values.yaml
```

The `kind-values.yaml` disables features incompatible with single-node clusters:
- `autoscaling.enabled: false`
- `topologySpreadConstraints.enabled: false`
- `serviceMonitor.enabled: false`
- `networkPolicy.enabled: false`

### Verified Chaos Tests (kind cluster)
| Scenario | Result |
|----------|--------|
| Pod kill | New pod Running in ~5s |
| PostgreSQL pod kill | Server stays healthy |
| Scale 1 to 3 replicas | All Ready in ~20s |
| Rolling restart | Zero downtime |
| Scale 3 to 1 + 50 workflows | All pass |

---

## Scaling

### Horizontal Scaling
- **Replicas**: Helm `autoscaling` with HPA based on CPU/memory
- **Load balancing**: gRPC client-side or Kubernetes Service
- **Stateless**: Each server instance is independent; workflow state in slab/WAL or PostgreSQL

### Resource Requirements
| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 500m | 2 cores |
| Memory | 256 Mi | 512 Mi |
| Disk | 1 Gi | 10 Gi (WAL) |

### Performance at Scale
- 306,347 workflows executed in soak test with 0 failures
- 1,021 workflows/second sustained throughput
- p99 latency maintained under 4ms

---

## Disaster Recovery

### Embedded Flavor (PostgreSQL)
- **Multi-region tables**: `005_add_multi_region_tables.sql`
- **Primary region**: read-write
- **Replica regions**: read-only with automatic failover
- **Failover**: automatic promotion of replica to primary

### Server/Binary Flavors (WAL)
- **WAL replication**: Raft consensus for multi-node clusters
- **Slab snapshots**: periodic checkpoint to disk
- **Recovery**: O(1) slab remap + WAL replay of recent events

### Backup Strategy
1. **WAL files**: backup `*.wal` files to object storage
2. **Slab files**: backup `*.slab` files
3. **PostgreSQL**: standard pg_dump for Embedded flavor

---

## Monitoring

### Prometheus Metrics
The server exposes 20+ Prometheus metrics on `/metrics`:
- `velocity_workflows_total` â€” total workflows started
- `velocity_workflow_duration_seconds` â€” p50/p95/p99 latency histogram
- `velocity_grpc_requests_total` â€” gRPC request counters
- `velocity_vctp_packets_total` â€” VCTP packet counters
- `velocity_auth_denials_total` â€” authentication failure counters
- `velocity_slab_utilization` â€” slab memory utilization

### OpenTelemetry
OTLP tracing export for distributed tracing with Jaeger, Grafana Tempo, etc.

### Grafana Dashboards
Pre-built dashboards in `infra/deploy/helm/velocity/dashboards/`

---

*See also: [Security Hardening](Security-Hardening) | [Configuration Reference](Configuration-Reference) | [Performance and Benchmarks](Performance-and-Benchmarks)*
