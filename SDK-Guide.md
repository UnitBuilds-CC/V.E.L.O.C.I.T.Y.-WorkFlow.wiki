# SDK Guide

Velocity supports 7 language SDKs across multiple transport protocols. All SDKs share the same Rust core via FFI or gRPC.

---

## SDK Overview

| SDK | Language | Transport | Package |
|-----|----------|-----------|---------|
| Python | Python 3.9+ | gRPC | `velocity-workflow` (PyPI) |
| TypeScript | Node.js 18+ | VCTP/UDP | `@velocity-workflow/sdk` (npm) |
| Go | Go 1.21+ | gRPC | `velocity-sdk-go` |
| Java | Java 17+ | gRPC | `velocity-sdk-java` (Maven) |
| Rust | Rust 1.75+ | gRPC | `velocity-sdk` (crates.io) |
| PHP | PHP 8.2+ | HTTP/REST | `velocity-sdk-php` (Packagist) |
| Ruby | Ruby 3.2+ | HTTP/REST | `velocity-sdk-ruby` (RubyGems) |

---

## Python SDK

### Installation
```bash
pip install velocity-workflow
```

### Authentication
```python
from velocity_sdk import VelocityClient

# API key authentication
client = VelocityClient("localhost:50051", api_key="your-api-key")

# JWT authentication
client = VelocityClient("localhost:50051", jwt_token="eyJhbG...")

# TLS connection
client = VelocityClient("localhost:50052",
    jwt_token="eyJhbG...",
    root_certificates=open("ca.crt").read())
```

### Workflow Example
```python
from velocity_sdk import workflow, activity

@activity
def greet(name: str) -> str:
    return f"Hello, {name}!"

@workflow
def hello_workflow(name: str) -> str:
    return greet(name)

# Execute
result = client.execute_workflow("hello-workflow", "Alice")
```

---

## TypeScript SDK

### Installation
```bash
npm install @velocity-workflow/sdk
```

### VCTP Client
```typescript
import { VctpRpcClient } from '@velocity-workflow/sdk';

const client = new VctpRpcClient('127.0.0.1', 7234);
const token = client.authenticate(
    { apiKey: 'your-api-key', expiresInMs: 3600000 },
    'hs256-secret'
);
```

### VCTP Auth Structure
```typescript
import { VctpAuth, AuthType } from '@velocity-workflow/sdk';

const auth: VctpAuth = {
    type: AuthType.ApiKey,
    credentials: 'your-api-key',
};
```

---

## Go SDK

### Installation
```bash
go get github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow/server/sdk-go
```

### Authentication
```go
import sdk "github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-WorkFlow/server/sdk-go"

// API key (static credentials)
creds := sdk.NewAPIKeyStaticCredentials("your-api-key")
client, err := sdk.NewClient("localhost:50051", creds)

// JWT
creds := sdk.NewJWTStaticCredentials("eyJhbG...")
client, err := sdk.NewClient("localhost:50051", creds)

// TLS
opts := []grpc.DialOption{
    grpc.WithTransportCredentials(credentials.NewClientTLSFromCert(caCertPool, "")),
}
conn, err := grpc.Dial("localhost:50052", opts...)
```

### Credential Types
| Type | Constructor | Description |
|------|-------------|-------------|
| API Key (static) | `NewAPIKeyStaticCredentials` | Fixed API key |
| API Key (callback) | `NewAPIKeyCallbackCredentials` | Dynamic key retrieval |
| JWT (static) | `NewJWTStaticCredentials` | Fixed JWT token |
| JWT (callback) | `NewJWTCallbackCredentials` | Dynamic token retrieval |

---

## Rust SDK

### Authentication
```rust
use velocity_sdk::client::GrpcClient;

// API key
let client = GrpcClient::connect_with_auth(
    "http://localhost:50051",
    "your-api-key",
).await?;

// TLS
let client = GrpcClient::connect_tls(
    "https://localhost:50052",
    Some(ca_cert_pem),
).await?;
```

---

## Java SDK

### Installation
```xml
<dependency>
    <groupId>io.velocity.workflow</groupId>
    <artifactId>velocity-sdk-java</artifactId>
    <version>0.4.1</version>
</dependency>
```

### Usage
```java
VelocityClient client = VelocityClient.newBuilder()
    .target("localhost:50051")
    .apiKey("your-api-key")
    .build();
```

---

## PHP SDK

```php
<?php
use Velocity\Workflow\VelocityClient;

\ = new VelocityClient('localhost:8080');
\->setApiKey('your-api-key');
\ = \->startWorkflow('my-workflow', ['name' => 'Alice']);
```

---

## Ruby SDK

```ruby
require 'velocity_sdk'

client = Velocity::Client.new(host: 'localhost', port: 8080)
client.api_key = 'your-api-key'
result = client.start_workflow('my-workflow', name: 'Alice')
```

---

*See also: [Security Hardening](Security-Hardening) | [Deployment Flavors](Deployment-Flavors) | [Architecture](Architecture)*
