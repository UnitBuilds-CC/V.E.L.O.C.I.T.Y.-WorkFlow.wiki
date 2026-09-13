# Development

Building Velocity from source, project structure, and contributing guidelines.

---

## Prerequisites

- **Rust**: 1.75+ (nightly not required)
- **.NET SDK**: 10.0-preview (for admin server)
- **PostgreSQL**: 15+ (for Embedded flavor testing)
- **Docker**: 24+ (for integration tests)
- **Go**: 1.21+ (for Go SDK)
- **Python**: 3.9+ (for Python SDK)

---

## Building from Source

### Full Workspace Build
```bash
# Clone
git clone https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow.git
cd V.E.L.O.C.I.T.Y.-WorkFlow

# Build all crates (release)
cargo build --release --workspace

# Build specific flavor
cargo build --release -p velocity-workflow-server    # Server
cargo build --release -p velocity-classic-server     # Binary
cargo build --release -p velocity-embedded-server    # Embedded
cargo build --release -p velocity-dev-server          # Dev server
```

### Build Profiles
| Profile | LTO | Codegen Units | Use Case |
|---------|-----|---------------|----------|
| `release` | true | 1 | Production (best perf, slowest build) |
| `ci` | false | 16 | CI/Docker builds (faster compile) |
| `dev` (default) | false | 256 | Local development |

### .NET Admin Server
```bash
cd server/net/Velocity.Workflow.Server
dotnet build
dotnet run
```

---

## Running Tests

### Full Workspace
```bash
cargo test --workspace --release
```

### Specific Suite
```bash
# Core engine tests
cargo test -p velocity-workflow-engine --release

# VCTP tests
cargo test -p velocity-workflow-engine --release -- vctp

# gRPC auth tests
cargo test -p velocity-workflow-engine --release -- grpc_auth

# SDK e2e tests
cargo test -p velocity-sdk --release -- grpc_e2e

# Dev server tests
cargo test -p velocity-dev-server --release
```

### Python SDK Tests
```bash
cd sdk/python
pip install -e ".[dev]"
python -m pytest tests/ -v
```

### Go SDK Tests
```bash
cd server/sdk-go
go test ./...
```

---

## Project Structure

```
V.E.L.O.C.I.T.Y.-WorkFlow/
â”œâ”€â”€ shared/                          # Shared libraries
â”‚   â”œâ”€â”€ velocity-workflow-core/      # Slab allocator, state machine
â”‚   â”œâ”€â”€ velocity-workflow-engine/    # Core engine (WAL, VCTP, gRPC, auth)
â”‚   â”œâ”€â”€ velocity-workflow-daemon/    # Daemon process management
â”‚   â”œâ”€â”€ velocity-nmcp-protocol/      # NMCP (shmem + WebSocket)
â”‚   â”œâ”€â”€ velocity-server-bootstrap/   # Health endpoints, auth middleware
â”‚   â”œâ”€â”€ velocity-test-framework/     # Shared test utilities
â”‚   â”œâ”€â”€ sdk/                         # Rust SDK
â”‚   â”‚   â””â”€â”€ rust/
â”‚   â””â”€â”€ proto/                       # Protobuf definitions
â”‚
â”œâ”€â”€ server/                          # Flavor 1: Server (VCTP + gRPC)
â”‚   â”œâ”€â”€ server/velocity-workflow-server/  # Server binary
â”‚   â”œâ”€â”€ docker/                      # Dockerfile
â”‚   â”œâ”€â”€ net/                         # .NET admin server
â”‚   â”œâ”€â”€ sdk-go/                      # Go SDK
â”‚   â”œâ”€â”€ sdk-java/                    # Java SDK
â”‚   â”œâ”€â”€ sdk-python/                  # Python SDK (in-process)
â”‚   â””â”€â”€ sdk-typescript/              # TypeScript SDK
â”‚
â”œâ”€â”€ binary/                          # Flavor 2: Binary (NMCP)
â”‚   â”œâ”€â”€ server/classic/              # Classic server library
â”‚   â”œâ”€â”€ server/classic-server/       # Classic server binary
â”‚   â”œâ”€â”€ dev-server/                  # Dev server (with UI)
â”‚   â””â”€â”€ bench/                       # Binary benchmarks
â”‚
â”œâ”€â”€ embedded/                        # Flavor 3: Embedded (PostgreSQL)
â”‚   â”œâ”€â”€ server/embedded/             # Embedded server library
â”‚   â””â”€â”€ server/embedded-server/      # Embedded server binary
â”‚
â”œâ”€â”€ infra/                           # Infrastructure
â”‚   â”œâ”€â”€ deploy/helm/velocity/        # Helm chart
â”‚   â”œâ”€â”€ migrations/                  # Database migrations
â”‚   â””â”€â”€ tools/                       # Migration tools
â”‚
â”œâ”€â”€ bench/                           # Benchmarks
â”‚   â”œâ”€â”€ bench-suite/                 # Comprehensive benchmark suite
â”‚   â”œâ”€â”€ cloud-bench/                 # Cloud environment benchmarks
â”‚   â”œâ”€â”€ omes-migrated-v2/            # Migrated OMES benchmarks
â”‚   â””â”€â”€ omes-temporal-benchmark/     # Original OMES benchmarks
â”‚
â”œâ”€â”€ sdk/python/                      # Python SDK (standalone)
â”œâ”€â”€ docs/                            # Documentation
â”œâ”€â”€ .github/workflows/               # CI/CD pipelines
â”‚   â”œâ”€â”€ ci.yml                       # Build + test
â”‚   â”œâ”€â”€ e2e.yml                      # End-to-end tests
â”‚   â”œâ”€â”€ benchmark.yml                # Benchmark runs
â”‚   â””â”€â”€ release.yml                  # Release automation
â”‚
â””â”€â”€ Cargo.toml                       # Workspace manifest
```

---

## Key Source Files

| File | Lines | Purpose |
|------|-------|---------|
| `shared/velocity-workflow-engine/src/engine.rs` | ~2,000 | Core state machine |
| `shared/velocity-workflow-engine/src/vctp_rpc.rs` | ~3,500 | VCTP protocol server |
| `shared/velocity-workflow-engine/src/grpc_server.rs` | ~1,000 | gRPC server |
| `shared/velocity-workflow-engine/src/grpc_auth.rs` | ~500 | Auth interceptor + rate limiter |
| `shared/velocity-workflow-engine/src/wal.rs` | ~800 | Write-ahead log |
| `shared/velocity-workflow-core/src/slab.rs` | ~1,200 | Slab allocator |
| `shared/velocity-nmcp-protocol/src/ws.rs` | ~600 | NMCP WebSocket |

---

## Contributing

### Code Style
- Follow standard Rust formatting: `cargo fmt`
- Run clippy: `cargo clippy --workspace --release`
- All new code must include tests
- No `unsafe` blocks without justification comments

### Pull Request Process
1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Run `cargo test --workspace --release` (must pass)
5. Run `cargo clippy --workspace --release` (no warnings)
6. Run `cargo fmt --check` (must be formatted)
7. Submit PR with description

### Commit Messages
```
feat(engine): add workflow reset support
fix(vctp): constant-time comparison for API key check
test(grpc): add e2e rate limiting test
docs(security): update hardening guide with audit events
```

---

## CI/CD

### GitHub Actions Workflows
| Workflow | Trigger | Actions |
|----------|---------|---------|
| `ci.yml` | Push/PR | Build, test, clippy, fmt |
| `e2e.yml` | Push/PR | End-to-end tests with Docker |
| `benchmark.yml` | Manual | Run benchmark suite |
| `release.yml` | Tag push | Build release artifacts |

### Docker Build
```bash
# Server image
docker build -f server/docker/Dockerfile -t velocity-server:latest .

# Quick build (ci profile, no LTO)
docker build -f server/docker/Dockerfile --build-arg PROFILE=ci -t velocity-server:ci .
```

---

*See also: [Architecture](Architecture) | [Testing](Testing) | [Configuration Reference](Configuration-Reference)*
