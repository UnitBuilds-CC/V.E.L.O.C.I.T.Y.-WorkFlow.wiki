# Configuration Reference

Complete CLI flags, environment variables, and Helm values for all deployment flavors.

---

## Server Flavor (velocity-workflow-server)

### Network
| Flag | Default | Description |
|------|---------|-------------|
| `--ip` | `127.0.0.1` | Bind IP address |
| `--vctp-port` | `7234` | VCTP/UDP port |
| `--grpc-port` | `50051` | gRPC plaintext port |
| `--grpc-tls-port` | `50052` | gRPC TLS port |
| `--http-port` | `8095` | Health/readiness/metrics port |

### Authentication
| Flag | Default | Description |
|------|---------|-------------|
| `--api-keys` | *(none)* | Comma-separated API keys for data-plane auth |
| `--jwt-secret` | *(none)* | HS256 secret for JWT validation |
| `--jwt-issuer` | *(none)* | Required JWT issuer claim |
| `--jwt-audience` | *(none)* | Required JWT audience claim |

### TLS / mTLS
| Flag | Default | Description |
|------|---------|-------------|
| `--tls-cert` | *(none)* | PEM server certificate file |
| `--tls-key` | *(none)* | PEM server private key file |
| `--mtls-ca-cert` | *(none)* | PEM CA certificate for mTLS client auth |

### Rate Limiting
| Flag | Default | Description |
|------|---------|-------------|
| `--rate-limit-burst` | `0` | Max burst requests per credential (0 = disabled) |
| `--rate-limit-refill` | `0.0` | Token refill rate per second |

### Observability
| Flag | Default | Description |
|------|---------|-------------|
| `--audit-enabled` | `false` | Enable structured velocity_audit events |
| `--metrics-token` | *(none)* | Bearer token required for /metrics endpoint |

### Persistence
| Flag | Default | Description |
|------|---------|-------------|
| `--wal-path` | `./velocity.wal` | WAL file location |
| `--slab-path` | `./velocity.slab` | Slab file location |
| `--wal-fsync-mode` | `Production` | `Production` (every event) or `WalOnly` (background) |
| `--wal-max-record-size` | `67108864` | Max WAL record size in bytes (64 MiB) |

### Multi-Node
| Flag | Default | Description |
|------|---------|-------------|
| `--raft-enabled` | `false` | Enable Raft consensus for replication |
| `--raft-node-id` | *(auto)* | Unique node identifier |
| `--raft-peers` | *(none)* | Comma-separated peer addresses |

---

## Binary Flavor (velocity-classic-server)

| Flag | Default | Description |
|------|---------|-------------|
| `--ws-bind` | `127.0.0.1:8233` | NMCP WebSocket bind address |
| `--http-bind` | `127.0.0.1:7233` | HTTP API bind address |
| `--api-keys` | *(none)* | Comma-separated API keys for WS auth |
| `--wal-path` | `./velocity.wal` | WAL file location |

### Dev Server (velocity-dev-server)

| Flag | Default | Description |
|------|---------|-------------|
| `--port` | `7233` | HTTP server port |
| `--auth-token` | *(none)* | Bearer token for all routes except /health |
| `--tls-cert` | *(none)* | TLS certificate (auto-generated if omitted) |
| `--tls-key` | *(none)* | TLS private key |
| `--slab-capacity` | `10000` | Max concurrent workflows |

---

## Embedded Flavor (velocity-embedded-server)

| Flag | Default | Description |
|------|---------|-------------|
| `--ws-bind` | `127.0.0.1:8234` | NMCP WebSocket bind address |
| `--http-bind` | `127.0.0.1:8080` | HTTP API bind address |
| `--api-keys` | *(none)* | Comma-separated API keys |
| `--pg-host` | `localhost` | PostgreSQL host |
| `--pg-port` | `5432` | PostgreSQL port |
| `--pg-database` | `velocity` | PostgreSQL database name |
| `--pg-user` | `velocity` | PostgreSQL user |
| `--pg-password` | *(none)* | PostgreSQL password |
| `--pg-max-connections` | `10` | Connection pool size |

---

## Helm Values (infra/deploy/helm/velocity/values.yaml)

Key values for Kubernetes deployment:

```yaml
replicaCount: 3
image:
  repository: velocity-server
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  httpPort: 5000
  grpcPort: 50051
  grpcTlsPort: 50052
  healthPort: 8080
resources:
  limits:
    cpu: "2"
    memory: "512Mi"
  requests:
    cpu: "500m"
    memory: "256Mi"
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
monitoring:
  prometheus:
    enabled: true
  serviceMonitor:
    enabled: true
networkPolicy:
  enabled: true
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 999
```

---

*See also: [Deployment Flavors](Deployment-Flavors) | [Security Hardening](Security-Hardening) | [Production Deployment](Production-Deployment)*
