## API Documentation

This page provides a system-level overview of the AI-Pallet-Piler API. For complete endpoint documentation, see the service-specific wikis.

---

## API Architecture

```mermaid
graph LR
    Client["Client Apps<br/>(Web/Mobile)"]
    GW["API Gateway<br/>Port 8080<br/>Single Entry Point"]
    BE["Backend Service<br/>Port 8000<br/>/api/v1/*"]
    SEC["Security API<br/>Port 8090<br/>/auth/v1/*"]
    
    Client -->|All Requests| GW
    GW -->|/api/v1/*| BE
    GW -->|/auth/v1/*| SEC
    
    style GW fill:#95a5a6,stroke:#2c3e50,color:#fff,stroke-width:2px
    style BE fill:#3498db,stroke:#2c3e50,color:#fff
    style SEC fill:#e74c3c,stroke:#2c3e50,color:#fff
```

---

## Service Endpoints

### 🔐 Security API - Authentication
- **Base URL:** `http://localhost:8080/auth/v1` (via Gateway)
- **Endpoints:** Login, token refresh, logout, validation
- **Documentation:** [Security API Endpoints](https://github.com/AI-Pallet-Piler/Security-API/wiki/API-Endpoints)

### 🖥️ Backend - Business Logic
- **Base URL:** `http://localhost:8080/api/v1` (via Gateway)
- **Endpoints:** Orders, products, inventory, users, reports
- **Documentation:** [Backend API Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints)

### ⚙️ API Gateway - Management
- **Base URL:** `http://localhost:8080`
- **Endpoints:** Health checks, metrics, probes
- **Documentation:** [API Gateway Endpoints](https://github.com/AI-Pallet-Piler/API-gateway/wiki/Endpoints)

---

## Request/Response Format

### Standard Response Structure

All API responses follow this format:

```json
{
  "data": {...},           // Response payload
  "status": "success",     // success | error
  "code": 200,            // HTTP status code
  "timestamp": "2026-03-04T10:00:00Z",
  "request_id": "abc-123..."  // Tracing ID
}
```

### Authentication

All authenticated requests require JWT token:

```
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Token Types:**
- `access_token` (15 minutes) - For API calls
- `refresh_token` (7 days) - To get new access token

**See:** [Authentication Flows](Authentication.md)

### Error Response

```json
{
  "detail": "Invalid email or password",
  "status": "error",
  "code": 401,
  "timestamp": "2026-03-04T10:00:00Z"
}
```

---

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Successful GET, PUT, DELETE |
| 201 | Created - Successful POST |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Missing/invalid token |
| 404 | Not Found - Resource doesn't exist |
| 409 | Conflict - Resource already exists |
| 500 | Server Error - Unexpected error |
| 503 | Unavailable - Service down |

---

## Request Flow

### Typical Request Lifecycle

```
1. Client sends request with token
   POST /api/v1/orders
   Authorization: Bearer eyJhbGc...

2. API Gateway receives request
   - Validates content type
   - Adds request ID for tracing
   - Logs incoming request

3. Gateway validates token
   - Calls Security API /auth/v1/validate
   - Caches result in Redis (5 min)

4. Gateway routes to Backend
   - Forwards request to /api/v1/orders
   - Includes request ID header

5. Backend processes
   - Validates request payload
   - Queries database
   - Returns response with same structure

6. Gateway returns response
   - Logs response
   - Includes original request ID
   - Sends to client
```

---

## Request Validation

The Gateway validates all requests:

✅ **Content-Type** must be `application/json`  
✅ **JSON structure** must be valid  
✅ **Request size** limited to 10MB  
✅ **Token format** must be Bearer format  

Returns `400 Bad Request` for validation failures.


---

## Related Documentation

- [Authentication Flows](Authentication.md) - Detailed login/token flows
- [Data Flow](Data-Flow.md) - Complete request lifecycle through system
- [Backend API Endpoints](https://github.com/AI-Pallet-Piler/Backend/wiki/API-Endpoints) - Business logic endpoints (Orders, Products, etc.)
- [Security API Endpoints](https://github.com/AI-Pallet-Piler/Security-API/wiki/API-Endpoints) - Authentication endpoints
- [API Gateway Endpoints](https://github.com/AI-Pallet-Piler/API-gateway/wiki/Endpoints) - Gateway management and routing

---