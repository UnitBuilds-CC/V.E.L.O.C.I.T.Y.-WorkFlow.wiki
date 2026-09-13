# V.E.L.O.C.I.T.Y.-WorkFlow Wiki

> **V**elocity **E**xecution **L**ayer for **O**rchestration, **C**oncurrency, **I**ntegration, **T**ransactions, and **Y**ielding — a durable execution engine and state machine runtime.

A drop-in replacement for Temporal, Restate, and DBOS built on a zero-allocation Rust core with O(1) crash recovery.

---

## Quick Start

| What you want to do | Start here |
|---|---|
| Run your first workflow | [Getting Started](Getting-Started) |
| Choose a deployment mode | [Deployment Flavors](Deployment-Flavors) |
| Harden for production | [Security Hardening](Security-Hardening) |
| Deploy to Kubernetes | [Production Deployment](Production-Deployment) |
| Migrate from Temporal/Restate/DBOS | [Migration Guide](Migration-Guide) |
| Integrate an SDK | [SDK Guide](SDK-Guide) |

---

## Core Documentation

| Page | Description |
|---|---|
| [Architecture](Architecture) | Slab memory model, O(1) crash recovery, WAL, Merkle roots, VCTP protocol |
| [Deployment Flavors](Deployment-Flavors) | Server (VCTP), Binary (NMCP), Embedded (PostgreSQL) — when to use each |
| [Security Hardening](Security-Hardening) | Data-plane auth, TLS/mTLS, rate limiting, audit events, constant-time compares |
| [Configuration Reference](Configuration-Reference) | All CLI flags, environment variables, Helm values for every flavor |
| [SDK Guide](SDK-Guide) | All 7 SDKs (Python, TypeScript, Go, Java, Rust, PHP, Ruby) with auth examples |
| [Production Deployment](Production-Deployment) | Docker images, Kubernetes Helm charts, scaling, disaster recovery |
| [Performance and Benchmarks](Performance-and-Benchmarks) | Benchmark results, tuning guide, comparison with Temporal/Restate/DBOS |
| [Testing](Testing) | Test suites, chaos engineering, penetration testing, soak tests |
| [Migration Guide](Migration-Guide) | Migrating from Temporal, Restate, DBOS — tools and procedures |
| [Troubleshooting](Troubleshooting) | Common issues, debugging, log analysis |
| [Development](Development) | Building from source, contributing, project structure |

---

## Key Facts

| Metric | Value |
|---|---|
| **p99 latency** | < 4 ms (simple workflows) |
| **Memory footprint** | ~15 MB containerized, ~5 MB bare-metal |
| **Crash recovery** | O(1) — pointer cast, no event replay |
| **Soak test** | 306,347 workflows, 0 failures, 1,021 wf/sec sustained |
| **Workspace tests** | 3,014 passed, 0 failed (61 suites) |
| **Supply chain** | 0 cargo audit advisories over 429 dependencies |
| **SDKs** | 7 languages: Python, TypeScript, Go, Java, Rust, PHP, Ruby |
| **Protocols** | gRPC, VCTP/UDP, NMCP (shmem+WebSocket), HTTP/HTTPS |

---

## Project Status

**Production ready** — all three deployment flavors hardened and verified (September 2026):

- Data-plane security enforced on every transport (gRPC, VCTP, NMCP WS, HTTP)
- Constant-time comparisons on all secret checks
- Per-credential rate limiting with structured audit events
- Kubernetes deployment verified on kind (Helm, chaos, scale, rolling restart)
- Docker images non-root, supply chain clean
- 30/30 penetration tests passed
- 12/12 chaos tests passed

*Last updated: September 2026*
