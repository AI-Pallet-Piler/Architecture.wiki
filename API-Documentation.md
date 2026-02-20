## API Documentation

### API Gateway

**Base URL:** `http://localhost:8080`

**Health Endpoints:**
- `GET /health` - Basic health check
- `GET /live` - Liveness probe
- `GET /ready` - Readiness probe

**Monitoring:**
- `GET /metrics` - Prometheus metrics

**Interactive Documentation:**
- Access via API Gateway logs or dashboard

### Backend API

**Base URL:** `http://localhost:8000`

**Interactive Documentation:**
- `GET /docs` - Swagger UI
- `GET/openapi.json` - OpenAPI schema

**Main Endpoints:**
- `/api/orders/*` - Order management
- `/api/pallets/*` - Pallet operations
- `/api/warehouse/*` - Warehouse configuration
- `/api/routes/*` - Route optimization

### Security API

**Base URL:** `http://localhost:8090`

**Authentication Endpoints:**
- `POST /auth/token` - Obtain access token
- `POST /auth/refresh` - Refresh access token
- `POST /auth/logout` - Invalidate tokens

**Interactive Documentation:**
- `GET /docs` - Swagger UI

---

## Data Flow

### Typical Request Flow

```
Client (Web/App)
    │
    ├─ HTTP Request
    ▼
API Gateway (Port 8080)
    │
    ├─ Request validation
    ├─ Middleware processing
    ├─ Request ID generation
    ├─ Authentication check (→ Security API)
    ▼
Backend (Port 8000)
    │
    ├─ Route handling
    ├─ Business logic
    ├─ Database query
    ▼
PostgreSQL Database
    │
    ├─ Store/Retrieve data
    ▼
Response Flow (reversed)
    │
    ├─ JSON serialization
    ├─ Logging & metrics
    ▼
Client (Web/App)
```

### Authentication Flow

```
1. User Login (Web/App)
   ├─ POST /auth/token
   ├─ Credentials sent to Security API
   ▼
2. Security API Validation
   ├─ Validate user (→ User Service)
   ├─ Generate JWT tokens
   ├─ Store refresh token in Redis
   ▼
3. Token Response
   ├─ Access token (short-lived)
   ├─ Refresh token (long-lived)
   ├─ Return to client
   ▼
4. Subsequent Requests
   ├─ Include access token in header
   ├─ API Gateway validates token
   ├─ Request forwarded to Backend
   ▼
5. Token Refresh
   ├─ Access token expires
   ├─ Client sends refresh token
   ├─ Security API issues new access token
   ├─ Token rotation (optional)
```

---