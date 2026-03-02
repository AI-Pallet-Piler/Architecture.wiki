## API Documentation

**All endpoints are routed through the API Gateway at `http://localhost:8080`**

---

### Gateway Endpoints

**Base URL:** `http://localhost:8080`

```
GET  /health       - Health check
GET  /live         - Liveness probe  
GET  /ready        - Readiness probe
GET  /metrics      - Prometheus metrics
```

---

### Backend API Endpoints

**Routed through Gateway:** `GET|POST|PUT|DELETE /api/v1/*`

#### Orders
```
GET    /api/v1/orders              - List orders (with pagination & filters)
GET    /api/v1/orders/{id}         - Get specific order
POST   /api/v1/orders              - Create new order
PUT    /api/v1/orders/{id}         - Update order
DELETE /api/v1/orders/{id}         - Delete order
PUT    /api/v1/orders/{id}/status  - Update order status
```

#### Products
```
GET    /api/v1/products            - List all products
GET    /api/v1/products/{id}       - Get specific product
POST   /api/v1/products            - Create product
PUT    /api/v1/products/{id}       - Update product
DELETE /api/v1/products/{id}       - Delete product
```

#### Inventory
```
GET    /api/v1/inventory           - List inventory
GET    /api/v1/inventory/{id}      - Get inventory by ID
PUT    /api/v1/inventory/{id}      - Update inventory quantities
```

#### Users
```
GET    /api/v1/users               - List all users
GET    /api/v1/users/{id}          - Get user by ID
GET    /api/v1/users/by-email      - Get user by email
POST   /api/v1/users               - Create user
PUT    /api/v1/users/{id}          - Update user
DELETE /api/v1/users/{id}          - Delete user
```

#### Internal Auth (Backend Only)
```
POST   /api/v1/auth/validate       - Validate credentials
                                    (Called by Security API only)
```

#### Reports
```
GET    /api/v1/reports/dashboard   - Dashboard statistics
GET    /api/v1/reports/orders      - Order analytics
GET    /api/v1/reports/inventory   - Inventory analytics
```

#### Health
```
GET    /health                     - Database connectivity check
GET    /                           - Service status
```

---

### Security API Endpoints

**Routed through Gateway:** `POST /auth/v1/*`

#### Authentication
```
POST   /auth/v1/login              - Email/password login (managers/admins)
POST   /auth/v1/login-badge        - Badge login (pickers)
POST   /auth/v1/refresh            - Refresh access token
POST   /auth/v1/logout             - Revoke tokens
POST   /auth/v1/validate           - Validate token
```

---

## Request/Response Format

### Typical Request
```bash
curl -X GET http://localhost:8080/api/v1/orders \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json"
```

### Typical Response
```json
{
  "data": [
    {
      "order_id": "550e8400-e29b-41d4-a716-446655440000",
      "customer_name": "Acme Corp",
      "total_items": 150,
      "status": "pending",
      "priority": 3,
      "created_at": "2026-03-02T10:30:00Z"
    }
  ],
  "status": "success",
  "code": 200,
  "timestamp": "2026-03-02T10:35:00Z"
}
```

### Error Response
```json
{
  "detail": "Invalid email or password",
  "status": "error",
  "code": 401,
  "timestamp": "2026-03-02T10:35:00Z"
}
```

---

## Interactive Documentation

Access Swagger UI for live API exploration:

- **Backend:** http://localhost:8000/docs
- **Security API:** http://localhost:8000/docs  
- **Gateway:** Check `/health` endpoint

---

## Authentication

All requests (except login endpoints) require JWT token in header:

```
Authorization: Bearer <access_token>
```

**Token Types:**
- `access_token` - Short-lived (15 minutes), used for API calls
- `refresh_token` - Long-lived (7 days), used to get new access tokens

**How to refresh:**
```bash
curl -X POST http://localhost:8080/auth/v1/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "..."}'
```

---

## Data Models

### User Model
```json
{
  "user_id": "550e8400-...",
  "name": "John Picker",
  "email": "john@warehouse.com",
  "badge_number": "P1001",
  "role": "picker",
  "created_at": "2026-01-15T00:00:00Z",
  "last_login": "2026-03-02T10:00:00Z"
}
```

### Product Model
```json
{
  "product_id": "550e8400-...",
  "name": "Widget A",
  "sku": "WDG-A-001",
  "width": 20,
  "depth": 15,
  "height": 10,
  "weight": 2.5,
  "created_at": "2026-01-01T00:00:00Z"
}
```

### Order Model
```json
{
  "order_id": "550e8400-...",
  "customer_name": "Acme Corp",
  "total_items": 150,
  "total_weight": 350,
  "status": "pending",
  "priority": 3,
  "pallets": 2,
  "packing_plan": {...},
  "created_at": "2026-03-02T09:00:00Z",
  "completed_at": null
}
```

---

## Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST (resource created) |
| 400 | Bad Request | Invalid request syntax or parameters |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | Valid token but lacks permission |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists (uniqueness violation) |
| 500 | Server Error | Unexpected server-side error |

---

## API Versioning

Current API version: **v1**

All endpoints use `/api/v1/` prefix (except Gateway health checks)

---

## Rate Limiting

Currently **not enforced**. May be added in future versions.

---

## For More Information

- [Backend Service Documentation](../Backend.wiki/Home.md)
- [Security API Documentation](../Security-API.wiki/Home.md)
- [API Gateway Documentation](../API-gateway.wiki/Home.md)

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