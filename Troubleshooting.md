# Troubleshooting

Common issues, diagnostic procedures, and solutions for Velocity deployments.

---

## Quick Diagnostics

### Health Check
```bash
# Server flavor
curl http://localhost:8095/health
curl http://localhost:8095/ready

# Binary flavor
curl http://localhost:8093/health

# Embedded flavor
curl http://localhost:8094/health

# .NET admin server
curl http://localhost:5000/health
```

### Metrics
```bash
curl http://localhost:8095/metrics
# Or with token:
curl -H "Authorization: Bearer <token>" http://localhost:8095/metrics
```

### Logs
Velocity uses `tracing` for structured logging. Set the log level:
```bash
RUST_LOG=info cargo run --release -p velocity-workflow-server
RUST_LOG=debug cargo run --release -p velocity-workflow-server
RUST_LOG=velocity_audit=info cargo run ...  # audit events only
```

---

## Common Issues

### Server Won't Start

**Symptom**: Process exits immediately or fails to bind port.

**Causes**:
1. **Port already in use**: Check with `netstat -tlnp | grep 7234`
2. **Missing TLS certificate**: If `--tls-cert` is set, the file must exist
3. **Permission denied**: Non-root user (999) may lack file permissions
4. **Slab file locked**: Another process holds the `.slab` file lock

**Fix**:
```bash
# Check port usage
netstat -tlnp | grep 7234

# Verify cert files exist
ls -la /certs/server.crt /certs/server.key

# Check file permissions
ls -la velocity.slab velocity.wal
```

---

### Authentication Failures

**Symptom**: `PermissionDenied` or `Unauthenticated` errors from SDK clients.

**Causes**:
1. **API key mismatch**: Client key not in server `--api-keys` list
2. **JWT expired**: Token past expiration time
3. **JWT issuer/audience mismatch**: `--jwt-issuer` or `--jwt-audience` don't match token claims
4. **Missing auth header**: Client not sending `x-api-key` or `authorization` header

**Fix**:
```bash
# Test with grpcurl
grpcurl -plaintext -H "x-api-key: YOUR_KEY" localhost:50051 list

# Decode JWT (check claims)
echo "eyJhbG..." | cut -d. -f2 | base64 -d | jq .
```

---

### Rate Limiting (ResourceExhausted)

**Symptom**: `ResourceExhausted` error after burst of failed auth attempts.

**Cause**: `AuthRateLimiter` token bucket drained.

**Fix**:
- Increase `--rate-limit-burst` (default 0 = disabled)
- Increase `--rate-limit-refill` (tokens/second recovery rate)
- Fix the root cause of auth failures

---

### VCTP Connection Timeout

**Symptom**: VCTP client times out, no response from server.

**Causes**:
1. **Firewall blocking UDP**: VCTP uses UDP on port 7234
2. **Auth not configured**: Server started without `--api-keys` â€” VCTP rejects unauthenticated requests
3. **Server not binding external IP**: Default `--ip 127.0.0.1` blocks external access

**Fix**:
```bash
# Start server with external IP binding
cargo run --release -p velocity-workflow-server -- \
  --ip 0.0.0.0 \
  --api-keys "prod-key"

# Test VCTP connectivity
echo '{"method":500}' | nc -u localhost 7234
```

---

### WAL Corruption

**Symptom**: Server fails to replay WAL on startup, data loss detected.

**Causes**:
1. **Unclean shutdown**: Power loss without fsync
2. **Disk full**: WAL grew beyond available space
3. **Oversized record**: Record exceeded 64 MiB guard

**Fix**:
1. Check disk space: `df -h`
2. Inspect WAL: look for truncated records at end of file
3. Truncate corrupted tail: `truncate --size=<last_good_offset> velocity.wal`
4. Restart server â€” slab data is intact, only recent WAL events lost

---

### Memory Pressure

**Symptom**: OOM kills, high memory usage.

**Causes**:
1. **Slab capacity too large**: Pre-allocates memory for all slots
2. **WAL unbounded growth**: No compaction running
3. **Auth rate limiter map growth**: Too many unique failed credentials

**Fix**:
- Reduce `--slab-capacity` to match actual concurrent workflows
- Enable WAL compaction (runs periodically)
- Rate limiter auto-prunes at 4,096 keys

---

### PostgreSQL Connection Issues (Embedded)

**Symptom**: `connection refused` or `too many connections` errors.

**Causes**:
1. **PostgreSQL not running**: Check `systemctl status postgresql`
2. **Wrong connection parameters**: Verify `--pg-host`, `--pg-port`, `--pg-user`, `--pg-password`
3. **Connection pool exhausted**: Default pool size is 10

**Fix**:
```bash
# Increase connection pool
cargo run --release -p velocity-embedded-server -- --pg-max-connections 50

# Verify PostgreSQL connectivity
pg_isready -h localhost -p 5432
```

---

### Kubernetes Pod Pending

**Symptom**: Pod stuck in `Pending` state.

**Causes**:
1. **Insufficient resources**: Node lacks CPU/memory for requests
2. **Topology spread constraints**: Single-node cluster (kind) lacks zone labels
3. **Image pull failure**: Private registry auth not configured

**Fix**:
- For kind clusters, use `kind-values.yaml` which disables topology spread constraints
- Check events: `kubectl describe pod <name>`
- Verify resources: `kubectl describe node`

---

### gRPC TLS Handshake Failure

**Symptom**: `transport: authentication handshake failed`

**Causes**:
1. **Certificate mismatch**: Client CA doesn't match server cert
2. **Self-signed cert**: Client needs `--insecure` or the CA cert
3. **Hostname mismatch**: Cert CN/SAN doesn't match connection hostname

**Fix**:
```bash
# Use insecure for testing
grpcurl -insecure localhost:50052 list

# Provide CA cert
grpcurl -cacert ca.crt localhost:50052 list
```

---

## Log Analysis

### Audit Events
```bash
# Filter auth denials
grep "velocity_audit" server.log | grep "auth_denied"

# Count rate-limited requests
grep "velocity_audit" server.log | grep "rate_limited" | wc -l
```

### Structured Fields
Velocity audit events include:
- `event_type`: `grpc_auth_denied`, `grpc_auth_rate_limited`, `vctp_auth_denied`, `nmcp_ws_auth_denied`
- `method`: RPC method number
- `client`: client identity (truncated to 20 chars)
- `timestamp`: ISO 8601

---

## Debugging Tools

| Tool | Purpose |
|------|---------|
| `grpcurl` | Test gRPC endpoints |
| `nc -u` | Test VCTP/UDP |
| `wscat` | Test NMCP WebSocket |
| `kubectl port-forward` | Access pod directly |
| `cargo audit` | Supply chain security |
| `RUST_LOG=trace` | Maximum log verbosity |

---

*See also: [Security Hardening](Security-Hardening) | [Production Deployment](Production-Deployment) | [Configuration Reference](Configuration-Reference)*
