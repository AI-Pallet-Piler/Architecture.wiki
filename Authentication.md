# Authentication Architecture

System-level overview of authentication strategy and security architecture in the AI-Pallet-Piler system.

> **📖 For Implementation Details:** See the [Security API Authentication Guide](https://github.com/AI-Pallet-Piler/Security-API/wiki/Authentication) for complete flows, JWT structure, and configuration.

---

## Overview

The AI-Pallet-Piler system uses a **distributed authentication architecture** with:

- **Centralized authentication service** (Security API)
- **Stateless JWT tokens** for scalability
- **Token-based authorization** across all services
- **Role-based access control** (picker, manager, admin)

This design enables horizontal scaling and service independence while maintaining secure, centralized identity management.

---

## Authentication Strategy

### Why JWT?

**Stateless Authentication Benefits:**
- ✅ **No session storage** - Scales horizontally without sticky sessions
- ✅ **Service independence** - Backend doesn't need to call Security API for every request
- ✅ **Fast validation** - Gateway validates tokens locally with signature check
- ✅ **Cross-platform** - Same token works for Web, Mobile, API clients
- ✅ **Payload includes claims** - User ID and role embedded in token

**Trade-offs:**
- ⚠️ **Can't revoke immediately** - Must use blacklist for early revocation
- ⚠️ **Token size** - Larger than session IDs (~200 bytes vs 16 bytes)
- ⚠️ **Secret key security critical** - Compromise = all tokens compromised

---

## System Architecture

```mermaid
graph TB
    subgraph Clients
        Mobile["Mobile App<br/>(Pickers)"]
        Web["Web Portal<br/>(Managers/Admins)"]
    end
    
    subgraph Security Layer
        GW["API Gateway<br/>Token Validation"]
        SEC["Security API<br/>Token Generation"]
        REDIS["Redis<br/>Token Cache & Blacklist"]
    end
    
    subgraph Data Layer
        BE["Backend<br/>User Data & Password Hashing"]
        DB["PostgreSQL<br/>User Records"]
    end
    
    Mobile -->|Badge Login| GW
    Web -->|Email/Password Login| GW
    GW -->|Auth Requests| SEC
    GW -->|API Requests<br/>(with validated token)| BE
    SEC <-->|Token Storage| REDIS
    SEC -->|User Validation| BE
    BE <-->|User Data| DB
    
    style SEC fill:#e74c3c,stroke:#c0392b,color:#fff
    style GW fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style BE fill:#3498db,stroke:#2980b9,color:#fff
    style REDIS fill:#e67e22,stroke:#d35400,color:#fff
```

### Component Responsibilities

| Component | Responsibility | Authentication Role |
|-----------|---------------|---------------------|
| **Security API** | JWT generation, validation, refresh, revocation | Issues and validates tokens |
| **API Gateway** | Token validation, request routing | Validates tokens before routing |
| **Backend** | User data, password hashing, credential validation | Validates credentials, stores user data |
| **Redis** | Token cache, blacklist, JTI tracking | Fast token lookup and revocation |
| **PostgreSQL** | User records, hashed passwords | Persistent user storage |

---

## Login Methods

### Badge-Based Login (Pickers)

**Use Case:** Fast warehouse floor access without typing passwords

**Flow:**
1. Picker scans badge or enters badge number (e.g., "P1001")
2. Security API asks Backend: "Is this badge valid?"
3. Backend checks database for user with that badge
4. Security API generates JWT tokens
5. Picker app stores tokens and navigates to dashboard

**Advantages:**
- ⚡ Fast login (2-3 seconds)
- 📱 Mobile-optimized (can use barcode scanner)
- 🔒 Secure (badge tied to specific user)

**Security Consideration:** Physical badge security is critical. Lost/stolen badges must be deactivated immediately.

---

### Email/Password Login (Managers/Admins)

**Use Case:** Secure access for management and administrative roles

**Flow:**
1. User enters email and password
2. Security API asks Backend: "Are these credentials valid?"
3. Backend retrieves user record and verifies password hash (bcrypt)
4. Security API generates JWT tokens
5. Web portal stores tokens and navigates to dashboard

**Advantages:**
- 🔐 Strong authentication (password complexity enforced)
- 👤 Personal accountability (tied to specific email)
- 🔄 Password reset capability

---

## Token Lifecycle

### Token Types

| Token | Lifetime | Purpose | Validation Frequency |
|-------|----------|---------|---------------------|
| **Access Token** | 15 minutes | Authorize API requests | Every request (at Gateway) |
| **Refresh Token** | 7 days | Obtain new access token | Only on token refresh |

### Why Two Tokens?

**Access Token (Short-lived):**
- Embedded in every API request
- If stolen, attacker has limited window (15 min)
- Validated on every request = performance critical

**Refresh Token (Long-lived):**
- Used infrequently (every 15 minutes max)
- Stored in Redis for revocation capability
- Enables long sessions without repeated logins

### Request Validation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Security
    participant Backend
    
    Client->>Gateway: GET /api/v1/orders<br/>Authorization: Bearer <token>
    Gateway->>Security: Is this token valid?
    alt Token Valid
        Security-->>Gateway: Valid (user_id, role)
        Gateway->>Backend: Forward request with user context
        Backend-->>Gateway: Order data
        Gateway-->>Client: 200 OK
    else Token Invalid/Expired
        Security-->>Gateway: Invalid
        Gateway-->>Client: 401 Unauthorized
        Client->>Client: Redirect to login
    end
```

---

## Security Considerations

### ✅ Current Implementation

**Authentication:**
- JWT with HMAC-SHA256 signature
- Short-lived access tokens (15 min)
- Refresh token rotation
- Token blacklist on logout

**Credential Security:**
- Passwords hashed with bcrypt (cost factor: 12)
- Never store plaintext passwords
- Backend validates credentials, Security API never sees passwords

**Data Protection:**
- CORS configured for allowed origins only
- Token signature prevents tampering
- Redis TTL ensures expired tokens are purged

### ⚠️ Production Hardening Needed

**Critical:**
- 🔐 **HTTPS/TLS required** - Tokens sent in plaintext over HTTP
- 🗝️ **Secret key in vault** - Currently in .env file
- 🍪 **httpOnly cookies** - localStorage vulnerable to XSS

**Strongly Recommended:**
- ⏱️ **Rate limiting** - Prevent brute force attacks
- 📍 **IP whitelisting** - Restrict admin access
- 🔐 **MFA for admins** - Extra security layer
- 📊 **Auth event logging** - Audit trail for compliance

---

## Authorization (Future)

### Current State

Authentication ✅ (is user logged in?)  
Authorization ⏳ (what can user do?) - **Frontend only**

### Planned Implementation

**Gateway-Level Authorization:**
```
GET /api/v1/orders → Allowed: picker, manager, admin
POST /api/v1/orders → Allowed: manager, admin
DELETE /api/v1/orders → Allowed: admin only
```

**Backend-Level Authorization:**
- Pickers can only see their assigned orders
- Managers can see all orders for their warehouse
- Admins can see everything

---

## Related Documentation

### Security API (Implementation)
- [Security API Authentication Guide](https://github.com/AI-Pallet-Piler/Security-API/wiki/Authentication) - Complete JWT flows, token structure, configuration
- [Security API Endpoints](https://github.com/AI-Pallet-Piler/Security-API/wiki/API-Endpoints) - Auth endpoint reference

### Architecture (System-Level)
- [Service Components](Service-Components.md) - Security API component details
- [API Documentation](API-Documentation.md) - System-level API patterns
- [Data Flow](Data-Flow.md) - Request lifecycle through system

### Backend (User Data)
- [Backend User Models](https://github.com/AI-Pallet-Piler/Backend/wiki/Database-Models) - User schema and relationships
