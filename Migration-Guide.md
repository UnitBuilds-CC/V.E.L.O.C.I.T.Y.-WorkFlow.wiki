# Migration Guide

Tools and procedures for migrating from Temporal, Restate, and DBOS to Velocity.

---

## From Temporal â†’ Velocity (Server Flavor)

### Migration Tool: temporal2velocity

The `temporal2velocity` CLI transpiles Temporal workflow definitions into Velocity equivalents:

```bash
# Install
cargo install temporal2velocity

# Transpile a Temporal workflow file
temporal2velocity convert my_workflow.py --output velocity_workflow.py

# Transpile a directory
temporal2velocity convert ./workflows/ --output ./velocity-workflows/

# Dry run (preview changes without writing)
temporal2velocity convert my_workflow.py --dry-run
```

### API Mapping

| Temporal API | Velocity Equivalent |
|-------------|-------------------|
| `workflow.execute_activity()` | `engine.execute_activity()` |
| `workflow.sleep()` | `engine.create_timer()` |
| `workflow.get_external_signal()` | `engine.wait_for_signal()` |
| `workflow.start_child_workflow()` | `engine.start_child_workflow()` |
| `workflow.get_info()` | `engine.get_workflow_info()` |
| `Client.start_workflow()` | `client.start_workflow()` |
| `Client.signal_workflow()` | `client.signal_workflow()` |
| `Client.query_workflow()` | `client.query_workflow()` |

### Deployment Mapping

| Temporal Component | Velocity Equivalent |
|--------------------|--------------------|
| Temporal Server | velocity-workflow-server |
| Temporal Worker | Velocity SDK client |
| Temporal CLI (tctl) | velocity-cli (dev-server) |
| Temporal Web UI | .NET Admin UI (port 5000) |
| Visibility store | PostgreSQL search attributes |
| Namespace | Namespace (same concept) |
| Task Queue | Activity queue |

### Protocol
Temporal uses gRPC on port 7233. Velocity Server uses:
- **VCTP/UDP** on port 7234 (data plane)
- **gRPC** on port 50051 (SDK access)
- **gRPC+TLS** on port 50052 (encrypted SDK access)

### 33-RPC Compatibility
The Velocity Server implements all 33 RPCs of the BenchmarkService proto:
StartWorkflow, SignalWorkflow, QueryWorkflow, CancelWorkflow, TerminateWorkflow,
DescribeWorkflow, ListWorkflows, ResetWorkflow, UpdateWorkflow, CompleteWorkflow,
RecordHeartbeat, CountWorkflows, BatchSignal, RegisterNamespace, DescribeNamespace,
ListNamespaces, DeleteNamespace, CreateSchedule, DescribeSchedule, UpdateSchedule,
DeleteSchedule, ListSchedules, CreateBatchOperation, DescribeBatchOperation,
ListBatchOperations, StopBatchOperation, DescribeTaskQueue, ListTaskQueues,
GetWorkerBuildIdCompatibility, GetWorkerTaskReachability, UpdateWorkerBuildIdCompatibility,
DescribeWorkflowExecution, GetClusterInfo

---

## From Restate â†’ Velocity (Binary Flavor)

### Migration Tool: velocity-migrate

The `velocity-migrate` SDK converter handles Restate-to-Velocity migration:

```bash
velocity-migrate --source restate --target velocity --input ./src/ --output ./velocity-src/
```

### Key Differences

| Aspect | Restate | Velocity Binary |
|--------|---------|----------------|
| Transport | HTTP/gRPC | NMCP (shmem + WebSocket) |
| Persistence | Journal (event log) | WAL + Slab |
| Recovery | Journal replay | O(1) pointer cast |
| State model | Key-value per service | Slab slot per workflow |
| Default port | 8080 | 7233 (HTTP), 8233 (WS) |

### NMCP Migration
Restate's HTTP-based communication maps to NMCP:
- **Local workers**: Restate HTTP â†’ NMCP shmem (faster, no network)
- **Remote clients**: Restate HTTP â†’ NMCP WebSocket

---

## From DBOS â†’ Velocity (Embedded Flavor)

### Key Differences

| Aspect | DBOS | Velocity Embedded |
|--------|------|-------------------|
| Transport | PostgreSQL RPC | NMCP + PostgreSQL |
| Persistence | PostgreSQL tables | PostgreSQL (same) |
| Recovery | SQL replay | O(1) pointer cast |
| State model | Database rows | Slab + PostgreSQL |
| Default port | varies | 8080 (HTTP), 8234 (WS) |

### Multi-Region DR
Both DBOS and Velocity Embedded use PostgreSQL:
- **DBOS**: single-region PostgreSQL
- **Velocity Embedded**: multi-region with automatic failover (`005_add_multi_region_tables.sql`)

---

## Migration Checklist

1. [ ] Identify all workflow definitions in the source engine
2. [ ] Run `temporal2velocity` or `velocity-migrate` to transpile
3. [ ] Review transpiled code for non-deterministic patterns
4. [ ] Replace engine-specific imports with Velocity SDK imports
5. [ ] Configure authentication (API keys or JWT)
6. [ ] Set up TLS certificates
7. [ ] Run unit tests against Velocity engine
8. [ ] Execute integration tests with hardened binary
9. [ ] Run head-to-head benchmark to validate performance parity
10. [ ] Deploy to staging with Helm chart
11. [ ] Execute chaos tests (pod kill, scale, rolling restart)
12. [ ] Cut over to production

---

## C# / .NET Migration

For .NET applications, the Roslyn source generators (`Velocity.Workflow.Generators`) provide compile-time workflow transpilation:

```csharp
// Add to your .csproj
<ItemGroup>
  <ProjectReference Include="Velocity.Workflow.Generators.csproj"
                    OutputItemType="Analyzer"
                    ReferenceOutputAssembly="false" />
</ItemGroup>
```

The generator performs:
- Compile-time determinism analysis
- Non-determinism detection (DateTime.Now, Random, I/O)
- Workflow method transformation
- Automatic state machine generation

---

*See also: [Deployment Flavors](Deployment-Flavors) | [SDK Guide](SDK-Guide) | [Architecture](Architecture)*
