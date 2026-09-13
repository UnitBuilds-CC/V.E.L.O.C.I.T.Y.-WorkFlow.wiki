# Testing

Velocity has comprehensive test coverage across all layers: unit tests, integration tests, chaos engineering, penetration testing, and soak tests.

---

## Test Overview

| Category | Count | Description |
|----------|-------|-------------|
| **Workspace unit/integration** | 3,014 tests (61 suites) | Core engine, all flavors, SDKs |
| **Python SDK** | 81 tests | Client library, wire protocol |
| **gRPC e2e** | 10 tests | Hardened binary end-to-end |
| **VCTP enforcement** | 46/46 | Auth denial, rate limiting, replay |
| **Penetration** | 30/30 | Attack surface validation |
| **Chaos** | 12/12 | Failure injection and recovery |
| **Supply chain** | 0 advisories | 429 cargo audit dependencies |

---

## Workspace Tests

Run the full workspace test suite:
```bash
cargo test --workspace --release 2>&1 | tee test_results.txt
```

### Key Test Suites
| Suite | Package | Tests |
|-------|---------|-------|
| velocity-workflow-engine | `shared/velocity-workflow-engine` | Core engine, WAL, VCTP, gRPC, auth |
| velocity-workflow-core | `shared/velocity-workflow-core` | Slab allocator, state machine |
| velocity-classic-server | `binary/server/classic-server` | Binary flavor, NMCP router |
| velocity-embedded-server | `embedded/server/embedded-server` | Embedded flavor, PostgreSQL |
| velocity-workflow-server | `server/server/velocity-workflow-server` | Server flavor, CLI wiring |
| velocity-dev-server | `binary/dev-server` | Dev server, auth gate |
| velocity-nmcp-protocol | `shared/velocity-nmcp-protocol` | NMCP shmem + WebSocket |
| velocity-server-bootstrap | `shared/velocity-server-bootstrap` | Health endpoints, auth |
| velocity-sdk (Rust) | `shared/sdk/rust` | Rust SDK, gRPC e2e |
| velocity-test-framework | `shared/velocity-test-framework` | Shared test utilities |

### gRPC e2e Tests
**File**: `shared/sdk/rust/tests/grpc_e2e.rs`

End-to-end tests against a hardened binary:
1. `grpc_e2e_auth_required` â€” unauthenticated requests rejected
2. `grpc_e2e_api_key_accepted` â€” valid API key succeeds
3. `grpc_e2e_jwt_accepted` â€” valid JWT succeeds
4. `grpc_e2e_brute_force_is_rate_limited` â€” burst exhaustion returns ResourceExhausted
5. `grpc_e2e_tls_handshake` â€” TLS connection succeeds
6. Plus 5 more covering workflow lifecycle over gRPC

### VCTP Enforcement Tests
**File**: `shared/velocity-workflow-engine/src/vctp_rpc.rs`

46 tests covering:
- Auth denial on missing/invalid API keys
- Auth denial on expired/invalid JWT
- Constant-time comparison verification
- Rate limiting enforcement
- Replay protection (64-depth window)
- Fragmentation and reassembly
- Circuit breaker activation
- All 15 dispatch arms with auth

---

## Python SDK Tests

```bash
cd sdk/python
python -m pytest tests/ -v
```

81 tests covering:
- Client connection and authentication
- Workflow start, signal, query, cancel, terminate
- Activity execution
- Timer and child workflow
- Error handling and retries
- Wire protocol compatibility (3 tests against hardened binary)

---

## Penetration Testing

**File**: `test_penetration.py`

30 penetration tests validating attack surface:

| Category | Tests | Status |
|----------|-------|--------|
| **Authentication bypass** | 8 | All rejected |
| **Injection attacks** | 6 | All sanitized |
| **DoS attacks** | 5 | Rate limited |
| **Data exfiltration** | 4 | No data leaked |
| **TLS downgrade** | 3 | Enforced |
| **Privilege escalation** | 4 | All denied |

### Key penetration scenarios:
- Unauthenticated gRPC request â†’ rejected (PermissionDenied)
- Invalid JWT â†’ rejected (PermissionDenied)
- Brute force API key â†’ rate limited (ResourceExhausted)
- Oversized payload â†’ rejected (64 MiB WAL guard)
- TLS downgrade attempt â†’ rejected
- VCTP replay attack â†’ rejected (sliding window)
- NMCP WebSocket without auth â†’ 401 Unauthorized
- Dev-server without token â†’ 401 on all routes except /health

---

## Chaos Engineering

**File**: `test_chaos.py`, Kubernetes kind cluster

| Test | Description | Result |
|------|-------------|--------|
| Pod kill | Kill server pod, verify recovery | New pod in ~5s |
| PostgreSQL kill | Kill PG pod, verify server health | Server stays healthy |
| Scale up | 1 â†’ 3 replicas | All Ready in ~20s |
| Scale down | 3 â†’ 1 replicas | Clean shutdown |
| Rolling restart | Sequential pod restart | Zero downtime |
| Network partition | Isolate pod from cluster | Failover to healthy nodes |

---

## Soak Testing

**File**: `test_soak.py`, `bench/bench-suite/prod-bench/`

306,347 workflows executed over sustained period:
- **Duration**: multi-hour continuous run
- **Throughput**: 1,021 wf/s sustained
- **Failures**: 0
- **Memory**: stable at ~15 MB (no leaks)
- **Latency**: p99 maintained under 4ms

---

## TLS Soak Testing

**File**: `test_tls_soak.py`

Long-duration TLS connection testing:
- Certificate rotation during active connections
- mTLS handshake stability
- Session resumption behavior

---

## Multi-Instance Testing

**File**: `test_multi_instance.py`

Tests multi-node Raft consensus:
- Leader election
- Log replication
- Split-brain detection
- Failover on leader loss

---

## DR Scale Testing

**File**: `test_dr_scale.py`

Disaster recovery testing across regions:
- Cross-region failover
- Data consistency after failover
- Read-replica promotion

---

## Build Verification

All four server binaries compile successfully:
```bash
cargo build --release --workspace 2>&1
```

| Binary | Package |
|--------|---------|
| `velocity-workflow-server` | Server flavor |
| `velocity-classic-server` | Binary flavor |
| `velocity-embedded-server` | Embedded flavor |
| `velocity-dev-server` | Dev server |

---

*See also: [Security Hardening](Security-Hardening) | [Architecture](Architecture) | [Development](Development)*
