# Security Hardening

Every remote-reachable transport in Velocity enforces authentication with constant-time comparisons. All auth denials emit structured `velocity_audit` events when audit logging is enabled.

---

## Transport Security Matrix

| Transport | Auth | Rate Limiting | Audit Events |
|:----------|:-----|:--------------|:-------------|
| **gRPC** | API keys + JWT HS256 | Per-credential token bucket | `grpc_auth_denied`, `grpc_auth_rate_limited` |
| **VCTP/UDP** | API keys + JWT HS256 | Per-client-address token bucket | `vctp_auth_denied` |
| **NMCP WebSocket** | API keys | — | `nmcp_ws_auth_denied` |
| **Dev-server HTTP** | Bearer token (all routes except `/health`) | — | — |
| **.NET admin UI** | JWT on `/api/*` | — | — |
| **Health/metrics HTTP** | Optional `--metrics-token` or full auth | Rate-limited | Audit events when enabled |

---

## Server Flavor — Full Security CLI

```bash
cargo run --release -p velocity-workflow-server -- \
  # Authentication (enforced on gRPC + VCTP/UDP data planes)
  --api-keys "key1,key2,key3" \
  --jwt-secret "your-hs256-secret" \
  --jwt-issuer "velocity-workflow" \
  --jwt-audience "velocity-workflow-api" \
  # TLS / mTLS
  --tls-cert /certs/server.crt \
  --tls-key /certs/server.key \
  --mtls-ca-cert /certs/ca.crt \
  # Rate Limiting
  --rate-limit-burst 100 \
  --rate-limit-refill 10.0 \
  # Audit & Metrics
  --audit-enabled \
  --metrics-token "prometheus-bearer"
```

---

## gRPC Data Plane

**File**: `shared/velocity-workflow-engine/src/grpc_auth.rs`

- **API key**: constant-time comparison against configured keys via tonic interceptor
- **JWT**: HMAC-SHA256 signature validation (exp, iss, aud claims)
- **Rate limiting**: `AuthRateLimiter` — per-credential token bucket
  - `burst`: max failed attempts before `ResourceExhausted`
  - `refill`: tokens/second recovery rate
  - Opportunistic prune at 4,096 keys (prevents map growth attacks)
- **TLS**: `run_server_with_security` — TLS configured before `add_service`
- **mTLS**: `GrpcTlsConfig` with client CA certificate

**SDK examples**:
```bash
# API key
grpcurl -H "x-api-key: YOUR_API_KEY" localhost:50051 ...
# JWT
grpcurl -H "authorization: Bearer eyJhbG..." localhost:50051 ...
# TLS
grpcurl -insecure -H "x-api-key: YOUR_API_KEY" localhost:50052 ...
```

---

## VCTP/UDP Data Plane

**File**: `shared/velocity-workflow-engine/src/vctp_rpc.rs`

- **API key**: `ct_eq` constant-time byte comparison
- **JWT**: HMAC-SHA256 with base64url encoding (real `hmac` crate)
- **Rate limiting**: per-client-address token bucket
- **Health check**: always allowed (no auth required)
- **Circuit breaker**: per-server overload protection
- **Encryption**: XOR cipher + AES-256-GCM defense-in-depth

Credentials are carried in the VCTP request payload:
```json
{ "method": 100, "api_key": "YOUR_KEY", "auth_token": "eyJhbG...", ... }
```

**Wiring**: Server flavor `main.rs` builds `VctpSecurityConfig` from CLI flags and calls `VctpRpcServer::with_security`. Previously used the open `VctpRpcServer::new` constructor — fixed in September 2026 adversarial audit.

---

## NMCP WebSocket (Binary/Embedded)

**File**: `shared/velocity-nmcp-protocol/src/ws.rs`

- Handshake auth via `AuthCallback`
- API key checked constant-time
- Rejection: 401 Unauthorized
- Audit: `nmcp_ws_auth_denied` on every rejection

---

## Dev Server

**File**: `binary/dev-server/src/main.rs`

When `--auth-token` is set, **all routes except `/health`** require the bearer token:
- Dashboard UI: `/`, `/workflows/*`, `/schedules`, `/task-queues`, `/batch-operations`, `/search`
- API endpoints: `/api/*`
- Token comparison: `ct_eq_str` constant-time

```bash
cargo run --release -p velocity-dev-server -- --auth-token "your-token"
```

---

## Audit Events

When `--audit-enabled` is set, the server emits structured events on the `velocity_audit` target:

| Event | Transport | Fields |
|-------|-----------|--------|
| `grpc_auth_denied` | gRPC | method, client identity |
| `grpc_auth_rate_limited` | gRPC | credential key |
| `vctp_auth_denied` | VCTP/UDP | method, client address |
| `nmcp_ws_auth_denied` | NMCP WS | remote URI |

Credentials are truncated to 20 characters in audit events to prevent secret leakage.

---

## Encryption

| Layer | Algorithm | Notes |
|-------|-----------|-------|
| Transport | TLS 1.3 (rustls) | gRPC + HTTP endpoints |
| VCTP packets | XOR + AES-256-GCM | Defense-in-depth |
| Workflow state | AES-256-GCM | Automatic key rotation |
| API key compare | Constant-time | Prevents timing attacks |
| JWT signature | HMAC-SHA256 | Real `hmac` crate |

---

## Supply Chain

```
cargo audit: 0 security advisories over 429 locked dependencies
Warnings only: unmaintained rustls-pemfile, yanked chacha20
```

---

## Design Boundaries (Not Holes)

- **NMCP shmem**: same-host local-worker fast path, unauthenticated by design; isolation via OS file permissions
- **/health and /ready**: public K8s probes, expose only `{"status":"ok"}`
- **/metrics**: public when no token configured; operational counters only (no workflow data)

---

*See also: [Architecture](Architecture) | [Configuration Reference](Configuration-Reference) | [Testing](Testing)*
