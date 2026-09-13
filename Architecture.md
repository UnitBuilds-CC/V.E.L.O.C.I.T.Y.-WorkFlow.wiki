# Architecture

## Overview

V.E.L.O.C.I.T.Y.-WorkFlow replaces the event-sourcing replay architecture used by Temporal with an O(1) slab pointer-cast model built on `#![no_std]` Rust. Instead of replaying event history to reconstruct workflow state after a crash, the engine casts a memory-mapped slab pointer to recover instantly.

```
┌───────────────────────────────────────────────────────────────┐
│  Client SDKs (Python / TypeScript / Go / Java / Rust / PHP)  │
├───────────────────────────────────────────────────────────────┤
│  Transport Layer                                              │
│  ┌──────────┐  ┌────────────┐  ┌──────────┐  ┌───────────┐  │
│  │  gRPC    │  │ VCTP (UDP) │  │   NMCP   │  │ HTTP/REST │  │
│  │ (HTTP/2) │  │ zero-copy  │  │shmem+WS  │  │  (JSON)   │  │
│  └────┬─────┘  └─────┬──────┘  └────┬─────┘  └─────┬─────┘  │
├───────┼───────────────┼──────────────┼───────────────┼────────┤
│  WorkflowEngine (Rust core)                                  │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  Slab Allocator (zero-alloc, repr(C))                   │  │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │  │
│  │  │Workflow │ │Activity  │ │ Timer    │ │ Signal     │  │  │
│  │  │ Tables  │ │ Tables   │ │ Wheel    │ │ Queue      │  │  │
│  │  └─────────┘ └──────────┘ └──────────┘ └────────────┘  │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  Persistence Layer                                            │
│  ┌──────────┐  ┌────────────────┐  ┌──────────────────────┐  │
│  │   WAL    │  │ Merkle Roots   │  │ PostgreSQL (embed)   │  │
│  │  (fsync) │  │ (SHA-256)      │  │                      │  │
│  └──────────┘  └────────────────┘  └──────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Slab Memory Model

The core uses a fixed-capacity **slab allocator** with `repr(C)` layout. Each workflow occupies a fixed-size slot in the slab, accessed by a numeric key (`u64`). This eliminates:

- **Heap allocation** — no `malloc`/`free` per workflow
- **GC pauses** — no garbage collector
- **Serialization overhead** — data is stored in-place, not serialized to JSON/protobuf

### O(1) Crash Recovery

Traditional engines (Temporal, Restate) use **event sourcing**: every state change is an event appended to a log. On crash recovery, the engine replays all events to reconstruct state — O(N) where N is the number of events.

Velocity's approach:

1. Workflow state lives in a memory-mapped slab file (`.slab`)
2. On crash, the slab is re-mapped — the pointer cast takes O(1) time
3. A **WAL (Write-Ahead Log)** ensures durability of recent changes
4. **Merkle roots** (SHA-256) per slab page verify data integrity

| Metric | Event Sourcing (Temporal) | Slab Model (Velocity) |
|--------|--------------------------|----------------------|
| Recovery time | O(N) event replay | O(1) pointer cast |
| Memory overhead | Heap + GC | Fixed slab |
| State verification | Trust database admin | SHA-256 Merkle root |
| p99 latency | 50–300 ms | < 4 ms |

## Write-Ahead Log (WAL)

The WAL ensures durability before slab mutations:

1. **Append** — write the mutation record to the WAL
2. **Fsync** — flush to disk (`Production` mode: every event; `WalOnly` mode: background thread)
3. **Apply** — mutate the slab in-memory
4. **Checkpoint** — periodically compact the WAL

### WAL Record Size Guard

A 64 MiB maximum record size prevents oversized writes from corrupting the log. Atomic rotation ensures old WAL segments are archived before new ones begin.

## VCTP Protocol (Velocity Cluster Transport Protocol)

VCTP is a custom UDP-based protocol for the Server flavor, designed for maximum throughput and minimum latency:

- **Zero-copy** — packets are dispatched directly to slab slots
- **HMAC-SHA256** — every packet authenticated (real `hmac` crate, not simulated)
- **Base64url encoding** — JWT signatures match standard format
- **XOR cipher + AES-256-GCM** — defense-in-depth encryption
- **Replay protection** — 64-depth sliding window
- **Fragmentation** — large payloads split across multiple UDP packets with reassembly buffer
- **Circuit breaker** — per-server overload protection
- **Rate limiting** — per-client-address token bucket
- **15 dispatch arms**: START_WORKFLOW, SIGNAL, QUERY, CANCEL, TERMINATE, DESCRIBE, LIST, RESET, UPDATE, COMPLETE, BATCH_SIGNAL, COUNT, REGISTER_NAMESPACE, DESCRIBE_NAMESPACE, HEALTH_CHECK

## NMCP Protocol (Native Message Communication Protocol)

NMCP provides two transport modes for the Binary and Embedded flavors:

### Shared Memory (shmem)
- **Local IPC** — same-host workers communicate via memory-mapped files
- **Unauthenticated by design** — isolation relies on OS file permissions
- **Zero network overhead** — direct memory access

### WebSocket (WS)
- **Remote access** — cross-host communication over TCP
- **Handshake auth** — API key checked constant-time via `AuthCallback`
- **TLS optional** — WSS for encrypted connections
- **Audit events** — `nmcp_ws_auth_denied` on rejection

## Engine Components

| Component | File | Purpose |
|-----------|------|---------|
| Slab Allocator | `velocity-workflow-core/src/slab.rs` | Zero-alloc memory management |
| Workflow Engine | `velocity-workflow-engine/src/engine.rs` | State machine, lifecycle, exponential backoff |
| VCTP RPC | `velocity-workflow-engine/src/vctp_rpc.rs` | UDP protocol server (3,500+ lines) |
| gRPC Server | `velocity-workflow-engine/src/grpc_server.rs` | tonic-based gRPC with auth interceptor |
| gRPC Auth | `velocity-workflow-engine/src/grpc_auth.rs` | API key + JWT enforcement, rate limiting |
| WAL | `velocity-workflow-engine/src/wal.rs` | Write-ahead log with atomic rotation |
| Metrics | `velocity-workflow-engine/src/observability.rs` | Prometheus export, OpenTelemetry |
| Raft Consensus | `velocity-workflow-engine/src/raft_consensus.rs` | Multi-node replication |
| Multi-Region DR | `velocity-workflow-engine/src/multi_region.rs` | Cross-region failover |
| Visibility | `velocity-workflow-engine/src/visibility.rs` | Search attributes, paginated queries |
| NMCP Protocol | `velocity-nmcp-protocol/src/` | shmem + WebSocket transport |
| Server Bootstrap | `velocity-server-bootstrap/src/` | Health endpoints, auth, rate limiting |

## Determinism Model

Workflows must be deterministic — the same input must always produce the same sequence of operations. The engine enforces this via:

- **No direct I/O** — all side effects go through activities
- **No wall-clock time** — use timers and signals instead
- **No random numbers** — use workflow-provided deterministic seeds
- **No external state reads** — all state flows through the engine

The C# Roslyn source generators (`Velocity.Workflow.Generators`) perform compile-time determinism analysis, detecting non-deterministic patterns before deployment.

---

*See also: [Deployment Flavors](Deployment-Flavors) | [Security Hardening](Security-Hardening) | [Development](Development)*
