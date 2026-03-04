# Authentication & Security

Comprehensive guide to authentication flows, token management, and security in the AI-Pallet-Piler system.

## Overview

The system uses **JWT (JSON Web Tokens)** for stateless authentication with the following features:

- **Badge-based login** for pickers (quick, efficient)
- **Email/password login** for managers and admins
- **Token refresh** mechanism for extended sessions
- **Token revocation** on logout
- **Redis-backed token cache** for fast validation

## JWT Token Structure

```
Header: {
  "alg": "HS256",
  "typ": "JWT"
}

Payload: {
  "sub": "user_id",
  "email": "user@example.com",
  "role": "picker",
  "iat": 1234567890,
  "exp": 1234571490
}

Signature: HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

### Token Types

| Token | Lifetime | Purpose | Storage |
|-------|----------|---------|---------|
| **access_token** | 15 minutes | API requests | localStorage |
| **refresh_token** | 7 days | Get new access token | localStorage + Redis JTI |

---

## Login Flows

### 1. Picker Badge Login

**Endpoint:** `POST /auth/v1/login-badge`  
**Request:**
```json
{
  "badge_number": "P1001"
}
```

**Flow:**

```mermaid
sequenceDiagram
    participant Picker as Picker App
    participant GW as API Gateway
    participant SEC as Security API
    participant BE as Backend
    participant DB as PostgreSQL
    participant REDIS as Redis
    
    Picker->>GW: POST /auth/v1/login-badge<br/>{badge_number: "P1001"}
    GW->>SEC: Proxy to Security API
    SEC->>BE: POST /api/v1/auth/validate<br/>Get user by badge
    BE->>DB: SELECT * FROM users<br/>WHERE badge_number = 'P1001'
    DB-->>BE: User record {id, email, role}
    BE-->>SEC: User data
    SEC->>SEC: Generate JWT tokens
    SEC->>REDIS: Store refresh token JTI<br/>(key: jwt_auth:refresh:{user_id})
    SEC-->>GW: {access_token, refresh_token}
    GW-->>Picker: {access_token, refresh_token}
    Picker->>Picker: localStorage.setItem('access_token')<br/>localStorage.setItem('refresh_token')
    Picker->>Picker: Redirect to dashboard
```

**Success Response (200):**
```json
{
  "access_token": "eyJhbGc...",
  "refresh_token": "eyJhbGc...",
  "token_type": "bearer",
  "expires_in": 900
}
```

**Error Response (401):**
```json
{
  "detail": "Badge not found",
  "status": "error",
  "code": 401
}
```

---

### 2. Manager/Admin Email Login

**Endpoint:** `POST /auth/v1/login`  
**Request:**
```json
{
  "email": "manager@warehouse.com",
  "password": "SecurePassword123"
}
```

**Flow:**

```mermaid
sequenceDiagram
    participant Manager as Web Portal
    participant GW as API Gateway
    participant SEC as Security API
    participant BE as Backend
    participant DB as PostgreSQL
    participant REDIS as Redis
    
    Manager->>GW: POST /auth/v1/login<br/>{email, password}
    GW->>SEC: Proxy to Security API
    SEC->>BE: POST /api/v1/auth/validate<br/>{email, password}
    BE->>DB: SELECT * FROM users<br/>WHERE email = 'manager@warehouse.com'
    DB-->>BE: User with hashed_password
    BE->>BE: verify_password(input, stored_hash)
    alt Password Match
        BE-->>SEC: User data {id, email, role}
    else Password Mismatch
        BE-->>SEC: 401 Unauthorized
    end
    SEC->>SEC: Generate JWT tokens
    SEC->>REDIS: Store refresh token JTI
    SEC-->>GW: {access_token, refresh_token}
    GW-->>Manager: {access_token, refresh_token}
    Manager->>Manager: localStorage.setItem('access_token')<br/>localStorage.setItem('refresh_token')
    Manager->>Manager: Decode JWT for user info
    Manager->>Manager: Redirect to dashboard
```

**Success Response (200):**
```json
{
  "access_token": "eyJhbGc...",
  "refresh_token": "eyJhbGc...",
  "token_type": "bearer",
  "expires_in": 900
}
```

**Error Response (401):**
```json
{
  "detail": "Invalid email or password",
  "status": "error",
  "code": 401
}
```

---

## Token Refresh

**Endpoint:** `POST /auth/v1/refresh`  
**Request:**
```json
{
  "refresh_token": "eyJhbGc..."
}
```

**Flow:**

```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant SEC as Security API
    participant REDIS as Redis
    participant DB as PostgreSQL
    
    Client->>GW: POST /auth/v1/refresh<br/>{refresh_token}
    GW->>SEC: Proxy request
    SEC->>SEC: Decode and verify refresh_token
    SEC->>REDIS: Check if token JTI exists (not revoked)
    alt Token Valid
        REDIS-->>SEC: JTI found
        SEC->>DB: Get user data
        DB-->>SEC: User record
        SEC->>SEC: Generate new access_token
        SEC->>REDIS: Store new refresh_token JTI (if rotation enabled)
        SEC-->>GW: {access_token, refresh_token?}
    else Token Revoked/Expired
        REDIS-->>SEC: JTI not found or expired
        SEC-->>GW: 401 Unauthorized
    end
    
    alt Success
        GW-->>Client: {access_token, refresh_token?}
    else Failure
        GW-->>Client: 401 error
        Client->>Client: Redirect to login
    end
```

**Response (200):**
```json
{
  "access_token": "eyJhbGc...",
  "token_type": "bearer",
  "expires_in": 900
}
```

---

## Token Validation

**Called on Every API Request**

```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant SEC as Security API
    participant BE as Backend
    participant REDIS as Redis
    
    Client->>GW: GET /api/v1/orders<br/>Authorization: Bearer {token}
    GW->>GW: Extract token from header
    GW->>SEC: POST /auth/v1/validate<br/>{token}
    SEC->>SEC: Decode JWT signature
    alt Signature Valid
        SEC->>REDIS: Check token blacklist
        REDIS-->>SEC: Token OK / blacklisted
        SEC->>SEC: Check token expiration
        alt Token Not Expired & Not Blacklisted
            SEC-->>GW: {valid: true, user_id, role}
        else Token Invalid
            SEC-->>GW: 401 Unauthorized
        end
    else Signature Invalid
        SEC-->>GW: 401 Unauthorized
    end
    
    alt Valid
        GW->>BE: Forward request with user context
        BE-->>GW: Response
        GW-->>Client: Response
    else Invalid
        GW-->>Client: 401 Unauthorized error
    end
```

---

## Logout

**Endpoint:** `POST /auth/v1/logout`  
**Request:**
```json
{
  "refresh_token": "eyJhbGc..."
}
```

**Flow:**
1. Client sends refresh_token to logout endpoint
2. Security API extracts JTI from refresh_token
3. Adds JTI to Redis blacklist with expiration = token's exp time
4. Client removes tokens from localStorage
5. Client redirects to login page

**Response (200):**
```json
{
  "message": "Successfully logged out",
  "status": "success"
}
```

---

## User Roles & Permissions

### Current Implementation
Currently, the system validates **authentication only** (is user logged in?). Authorization (what can user do?) is handled at the frontend level.

### User Roles

| Role | Description | Login Method | Features |
|------|-------------|--------------|----------|
| **picker** | Warehouse staff picking items | Badge number | Access picker dashboard, view orders |
| **manager** | Warehouse operations management | Email/password | Manage orders, view reports, manage inventory |
| **admin** | System administration | Email/password | Full system access, user management, settings |

### Future Authorization
Once authorization is implemented, role checks will be enforced at the API Gateway or Backend level.

---

## Security Best Practices

### ✅ Currently Implemented
- JWT tokens with HS256 signature
- Password hashing with bcrypt
- Token expiration (15 min access, 7 day refresh)
- Refresh token JTI tracking in Redis
- Token validation on every request
- CORS restricted to localhost in dev

### ⚡ Recommendations for Production
- Use HTTPS/TLS for all connections
- Move JWT secret to secure vault (not in .env)
- Implement IP whitelisting
- Add rate limiting on auth endpoints
- Use httpOnly cookies instead of localStorage for tokens
- Implement CSRF protection
- Add MFA (Multi-Factor Authentication)
- Regular security audits

---

## Test Credentials

**Default test users created on startup:**

| User | Email | Badge | Password | Role |
|------|-------|-------|----------|------|
| Admin | admin@example.com | A1001 | admin123 | admin |
| Manager | manager@example.com | M2002 | manager123 | manager |
| Picker | picker@example.com | P3003 | picker123 | picker |

---

## Environment Variables

**Security API configuration:**
```bash
ALGORITHM=HS256                        # JWT algorithm
ACCESS_TOKEN_EXPIRE_MINUTES=15         # Access token lifetime
REFRESH_TOKEN_EXPIRE_DAYS=7            # Refresh token lifetime
ROTATE_REFRESH_TOKEN=true              # Auto-rotate refresh tokens
MAX_ACTIVE_REFRESH_PER_USER=5          # Max concurrent refresh tokens

REDIS_HOST=redis                       # Redis server
REDIS_PORT=6379                        # Redis port
REDIS_DB=0                             # Redis database
REDIS_PREFIX=jwt_auth:                 # Key prefix for tokens

USER_SERVICE_URL=http://backend:8000   # Backend URL for user validation
USER_SERVICE_TIMEOUT=10                # Timeout for backend calls
```

---

## Related Documentation

- [Service Components](Service-Components.md) - Security API details
- [API Documentation](API-Documentation.md) - Auth endpoints
- [Setup and Installation](Setup-and-Installation.md) - Initial setup
