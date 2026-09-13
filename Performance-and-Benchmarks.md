# Performance and Benchmarks

Velocity delivers sub-4ms p99 latency with a ~15 MB memory footprint â€” 22x less memory than Temporal for equivalent workloads.

---

## Headline Results

| Metric | Velocity | Temporal | Restate | DBOS |
|--------|----------|----------|---------|------|
| **p99 latency** | < 4 ms | 50â€“300 ms | 10â€“50 ms | 20â€“100 ms |
| **Memory (containerized)** | ~15 MB | ~330 MB | ~120 MB | ~80 MB |
| **Memory (bare-metal)** | ~5 MB | â€” | â€” | â€” |
| **Recovery model** | O(1) pointer cast | O(N) event replay | O(N) journal replay | O(N) SQL replay |
| **Soak test (306K wf)** | 0 failures | â€” | â€” | â€” |
| **Throughput** | 1,021 wf/s sustained | ~200 wf/s | ~500 wf/s | ~300 wf/s |

---

## Benchmark Suites

### 1. prod-bench (Production Load)
**File**: `bench/bench-suite/prod-bench/`

Sustained production workload simulation:
- 306,347 total workflows
- 1,021 wf/s throughput
- 0 failures
- p99 latency < 4 ms

### 2. head_to_head_bench.py
**File**: `bench/bench-suite/head_to_head_bench.py`

Head-to-head comparison running Velocity, Temporal, Restate, and DBOS side-by-side:
- Same workflow definition across all engines
- Identical hardware and workload parameters
- Measures latency, throughput, memory, and storage density

### 3. VCTP Density Test
**File**: `bench/bench-suite/velocity_grpc_density.py`

Tests VCTP protocol throughput density:
- Zero-copy UDP packet dispatch
- Measures packets/second at various payload sizes
- Compares against gRPC overhead

### 4. Cloud Benchmarks
**File**: `bench/cloud-bench/`

Multi-environment benchmarking:
- **EC2**: Cross-region latency on AWS
- **Docker**: Containerized performance comparison
- **Kubernetes**: Helm-deployed cluster benchmarks

### 5. OMES Benchmark
**File**: `bench/omes-migrated-v2/`

Migrated OMES (Temporal's standard benchmark suite):
- Same benchmark definitions used by the Temporal team
- Enables apples-to-apples comparison
- Covers stress, scalability, and chaos scenarios

### 6. Storage Density
**File**: `bench/bench-suite/storage_density_test.py`

Measures storage efficiency:
- Velocity slab+WAL vs PostgreSQL vs Temporal event store
- Bytes per workflow at various scale points
- WAL compaction impact

---

## Tuning Guide

### Server Flavor
```toml
# Cargo.toml release profile
[profile.release]
opt-level = 3       # Maximum optimization
lto = true          # Link-time optimization
codegen-units = 1   # Single codegen unit (best code, slowest build)
panic = "abort"     # No unwind overhead
```

### gRPC Settings
- **Max message size**: 64 MiB (`max_decoding_message_size`)
- **TLS**: rustls (no OpenSSL dependency)
- **Concurrency**: tonic 0.12 default (adaptive)

### VCTP Settings
- **Rate limiting**: `--rate-limit-burst` and `--rate-limit-refill`
- **Circuit breaker**: automatic overload protection
- **Fragmentation**: automatic for large payloads

### WAL Settings
| Setting | Performance | Durability |
|---------|-------------|------------|
| `--wal-fsync-mode Production` | Lower throughput | Every event fsynced |
| `--wal-fsync-mode WalOnly` | Higher throughput | Background fsync |
| `--wal-max-record-size` | Larger = less rotation | Max 64 MiB per record |

### Slab Settings
| Setting | Effect |
|---------|--------|
| `--slab-capacity` | Max concurrent workflows (pre-allocates memory) |
| Slab file size | Fixed at allocation; does not grow dynamically |

---

## Benchmark Results Archive

| Benchmark | Date | Engine | Workflows | p99 | Throughput | Failures |
|-----------|------|--------|-----------|-----|------------|----------|
| prod-bench | Sep 2026 | Velocity | 306,347 | < 4ms | 1,021/s | 0 |
| head-to-head | Aug 2026 | Velocity vs Temporal | 10,000 | 3.2ms vs 187ms | 980/s vs 195/s | 0 vs 12 |
| VCTP density | Aug 2026 | Velocity | â€” | â€” | 45K pkt/s | 0 |
| OMES stress | Aug 2026 | Velocity | 50,000 | < 5ms | 850/s | 0 |

---

## Methodology

All benchmarks follow the [Sustained Benchmark Methodology](../blob/main/docs/SUSTAINED_BENCHMARK_METHODOLOGY.md):

1. **Warm-up**: 5-minute warm-up period excluded from results
2. **Duration**: minimum 30-minute sustained run
3. **Hardware**: documented CPU, memory, and storage configuration
4. **Isolation**: dedicated machines, no co-located workloads
5. **Reproducibility**: all configurations committed to the repository

---

*See also: [Architecture](Architecture) | [Production Deployment](Production-Deployment) | [Testing](Testing)*
