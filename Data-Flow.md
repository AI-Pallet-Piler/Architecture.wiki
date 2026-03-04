# Data Flow & Request Processing

Detailed documentation of how requests flow through the system and how data is processed.

## Request Flow Overview

### Complete Request Lifecycle

```mermaid
sequenceDiagram
    participant Client as Client App
    participant GW as API Gateway<br/>Port 8080
    participant BE as Backend<br/>Port 8000
    participant DB as PostgreSQL
    
    Client->>Client: Read access_token<br/>from localStorage
    Client->>+GW: GET /api/v1/orders<br/>Authorization: Bearer {token}
    
    GW->>GW: Extract token
    GW->>GW: Generate request_id
    GW->>GW: Log incoming request
    
    GW->>+BE: GET /api/v1/orders<br/>X-Request-ID: {id}
    
    BE->>BE: Validate request format
    BE->>+DB: SELECT * FROM orders
    DB-->>-BE: Result set
    
    BE->>BE: Serialize to JSON
    BE-->>-GW: 200 OK {data: [...]}
    
    GW->>GW: Log response
    GW-->>-Client: 200 OK {data: [...]}
    
    Client->>Client: Update UI state
    Client->>Client: Display orders
```

### Request Routing

```
Client Request
    ↓
API Gateway (8080)
    ↓
    ├─ /auth/v1/* → Security API (8000)
    ├─ /api/v1/users → Backend Users Endpoint
    ├─ /api/v1/orders → Backend Orders Endpoint
    ├─ /api/v1/products → Backend Products Endpoint
    ├─ /api/v1/inventory → Backend Inventory Endpoint
    ├─ /api/v1/reports → Backend Reports Endpoint
    └─ /health, /live, /ready → Gateway health

→ Backend Service (8000)
→ PostgreSQL Database (5432)
→ Response back to Client
```

---

## Order Processing Workflow

**Complete lifecycle of an order from creation to completion:**

```mermaid
graph TD
    A["Step 1: Order Created<br/>POST /api/v1/orders<br/>{customer_name, items}"] 
    B["Stored in DB<br/>status: pending"] 
    C["Step 2: PalletPiler Service<br/>Queries pending orders"]
    D["Step 3: Load Order Items<br/>& Product Dimensions"]
    E["Step 4: Run Packing Algorithm<br/>Google OR-Tools<br/>Constraint Solver"]
    F["Step 5: Generate Packing Plan<br/>Pallets & Item Assignments"]
    G["Step 6: Update Order<br/>status: processing<br/>packing_plan: {...}"]
    H["Step 7: Picker Uses Plan<br/>Picks items & assigns<br/>to pallets"]
    I["Step 8: Complete Picking<br/>PUT /api/v1/orders/{id}/status"]
    J["Step 9: Order Complete<br/>status: packed<br/>Ready for shipping"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    
    style A fill:#27ae60,stroke:#2c3e50,color:#fff
    style E fill:#e74c3c,stroke:#2c3e50,color:#fff
    style J fill:#8e44ad,stroke:#2c3e50,color:#fff
```

### Database Interactions During Order Processing

```mermaid
graph LR
    subgraph "Order Creation"
        OC["POST /orders"] --> DB1["INSERT Order<br/>INSERT OrderItems"]
    end
    
    subgraph "Packing Service"
        PS1["Query Orders<br/>status=pending"] --> DB2["SELECT orders<br/>WHERE status='pending'"]
        PS1 --> PS2["For each order:<br/>SELECT items<br/>SELECT products"]
        DB2 --> PS2
        PS2 --> ALG["Run Algorithm"]
        ALG --> PS3["Generate<br/>packing_plan"]
    end
    
    subgraph "Store Results"
        PS3 --> DB3["UPDATE orders<br/>SET packing_plan,<br/>status='processing'"]
    end
    
    subgraph "Picking"
        PICK["Picker uses plan"] --> UPDATE["PUT /orders/{id}/status"]
        UPDATE --> DB4["UPDATE orders<br/>SET status='packed'"]
    end
    
    OC --> PS1
    PS3 --> PICK
    
    style ALG fill:#e74c3c,stroke:#2c3e50,color:#fff
```

---

## Authentication Request Flow

See [Authentication.md](Authentication.md) for detailed auth flows including:
- Badge login flow
- Email/password login flow
- Token refresh flow
- Token validation flow

---

## Inventory Update Flow

```mermaid
sequenceDiagram
    participant Picker as Picker (App)
    participant GW as API Gateway
    participant BE as Backend
    participant DB as PostgreSQL
    
    Picker->>Picker: Pick item from shelf
    Picker->>GW: PUT /api/v1/inventory/{id}<br/>{quantity_on_hand: new_qty}
    GW->>BE: Proxy request
    BE->>DB: UPDATE inventory<br/>SET quantity_on_hand = new_qty<br/>WHERE inventory_id = {id}
    DB-->>BE: Rows updated
    BE-->>GW: 200 OK {data: {...updated_inventory...}}
    GW-->>Picker: 200 OK
    Picker->>Picker: Confirm UI update
```

---

## Concurrent Request Handling

The system handles multiple concurrent requests safely using:

```mermaid
graph TB
    subgraph "Async Processing"
        RQ1["Request 1<br/>GET /orders"]
        RQ2["Request 2<br/>GET /products"]
        RQ3["Request 3<br/>PUT /inventory/{id}"]
    end
    
    subgraph "FastAPI Async"
        A1["async handler 1"]
        A2["async handler 2"]
        A3["async handler 3"]
    end
    
    subgraph "DB Connections"
        C1["Async Connection 1"]
        C2["Async Connection 2"]
        C3["Async Connection 3"]
    end
    
    subgraph "PostgreSQL"
        PG["Connection Pool<br/>Max connections configured"]
    end
    
    RQ1 --> A1
    RQ2 --> A2
    RQ3 --> A3
    
    A1 --> C1
    A2 --> C2
    A3 --> C3
    
    C1 --> PG
    C2 --> PG
    C3 --> PG
    
    PG -->|Queues additional| PG
    
    style PG fill:#f39c12,stroke:#2c3e50,color:#fff
```

---

## Error Handling Flow

```mermaid
graph TD
    A["Request reaches Backend"]
    B{"Validation<br/>Check"}
    B -->|✓ Valid| C["Process Request"]
    B -->|✗ Invalid| D["Return 400<br/>Bad Request"]
    
    C --> E{"Database<br/>Query"}
    E -->|✓ Success| F["200 OK"]
    E -->|✗ Not Found| G["404 Not Found"]
    E -->|✗ DB Error| H["500 Server Error"]
    
    D --> X["Log Error<br/>Return to Client"]
    G --> X
    H --> X
    F --> X
    
    style A fill:#3498db,stroke:#2c3e50,color:#fff
    style B fill:#f39c12,stroke:#2c3e50,color:#fff
    style E fill:#f39c12,stroke:#2c3e50,color:#fff
    style X fill:#95a5a6,stroke:#2c3e50,color:#fff
```

---

## Caching Strategy

### Redis Usage (Security API)
```
Token JTI Storage:
Key: jwt_auth:refresh:{user_id}
Value: {refresh_token_jti, issued_at, expires_at}
TTL: 7 days (matches refresh token lifecycle)

Token Blacklist (Logout):
Key: jwt_auth:blacklist:{token_jti}
Value: {user_id, revoked_at}
TTL: token expiration time
```

### In-Memory Caching (Application Level)
- Order list caching (frontend state management)
- Product catalog (usually static)
- User preferences (minimal)

---

## Data Consistency

### Transaction Safety
- All order modifications use database transactions
- Inventory updates are atomic
- No partial data states stored

### Synchronization
- PalletPiler service polls for pending orders every N seconds
- No conflict: Only `pending` status orders are picked up
- Status transitions are sequential: pending → processing → packed

---

## Performance Considerations

### Query Optimization
```sql
-- Indexes created on frequently queried fields:
CREATE INDEX idx_order_status ON orders(status);
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_user_badge ON users(badge_number);
CREATE INDEX idx_inventory_product ON inventory(product_id);
```

### Connection Pooling
- Database: Configured via SQLAlchemy connection pool
- Redis: Single connection with async support

### Request Throughput
- API Gateway can handle multiple concurrent requests
- Backend uses async/await for I/O efficiency
- Typical response time: 50-200ms per request

---

## Related Documentation

- [Service Components](Service-Components.md) - Service architecture
- [API Documentation](API-Documentation.md) - API endpoints and formats
- [Authentication](Authentication.md) - Auth flow details
- [Backend Documentation](https://github.com/AI-Pallet-Piler/Backend/wiki) - Business logic details
