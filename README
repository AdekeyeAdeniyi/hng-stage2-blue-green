# Blue/Green Deployment with Nginx Failover

Production-grade blue/green deployment with automatic failover using Nginx and Docker Compose.

## Architecture

```
Client Request
    ↓
Nginx (localhost:8080)
    ↓
Primary Pool (based on ACTIVE_POOL)
    ├─→ Blue (localhost:8081)  [if ACTIVE_POOL=blue]
    └─→ Green (localhost:8082) [if ACTIVE_POOL=green]
    ↓ (automatic failover on failure)
Backup Pool
```

## Quick Start

### 1. Configure Environment

Edit `.env` with your settings:

```bash
BLUE_IMAGE=your-registry/app:blue
GREEN_IMAGE=your-registry/app:green
ACTIVE_POOL=blue
RELEASE_ID_BLUE=blue-v1.0.0
RELEASE_ID_GREEN=green-v1.0.0
```

### 2. Start Services

```bash
docker-compose up -d
```

### 3. Verify Deployment

```bash
# Check all services are healthy
docker-compose ps

# Test the active pool (Blue by default)
curl -i http://localhost:8080/version

# Expected response headers:
# X-App-Pool: blue
# X-Release-Id: blue-v1.0.0
```

### 4. Test Failover

```bash
# Induce failure on Blue (primary)
curl -X POST http://localhost:8081/chaos/start?mode=error

# Next request automatically routes to Green (backup)
curl -i http://localhost:8080/version

# Expected response headers:
# X-App-Pool: green
# X-Release-Id: green-v1.0.0

# Stop chaos
curl -X POST http://localhost:8081/chaos/stop
```

## Endpoints

### Public Endpoint (via Nginx)

- `http://localhost:8080/version` - Get version info with pool/release headers
- `http://localhost:8080/healthz` - Health check

### Direct Access (for chaos testing)

- `http://localhost:8081/*` - Blue instance (direct)
- `http://localhost:8082/*` - Green instance (direct)

### Chaos Engineering

- `POST http://localhost:808x/chaos/start?mode=error` - Simulate 500 errors
- `POST http://localhost:808x/chaos/start?mode=timeout` - Simulate timeouts
- `POST http://localhost:808x/chaos/stop` - Stop chaos mode

## Failover Behavior

### Timing Configuration

- **Connect timeout**: 1 second
- **Read timeout**: 2 seconds
- **Failure threshold**: 1 failed request
- **Failure window**: 10 seconds
- **Retry attempts**: Up to 2 (primary + backup)

### What Triggers Failover

- Network errors
- Connection timeouts
- Read timeouts
- HTTP 500, 502, 503, 504 responses

### Expected Behavior

1. **Normal state**: All traffic to primary pool (0% failures)
2. **Primary fails**: Nginx marks it down, retries to backup
3. **Client experience**: Still receives 200 OK (failover happens within the same request)
4. **Recovery**: After 10s, Nginx retries primary (auto-recovery)

### Header Forwarding

- All application headers are forwarded unchanged
- `X-App-Pool`: Identifies which pool served the request
- `X-Release-Id`: Identifies the release version

### No Image Modifications

- Uses pre-built images as-is
- Configuration via environment variables only
- No Dockerfile, no rebuilds required
