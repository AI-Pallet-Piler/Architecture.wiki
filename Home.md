# AI-Pallet-Piler Architecture Documentation

Complete system architecture documentation for the AI-Pallet-Piler warehouse automation platform.

## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Service Components](#service-components)
4. [Technology Stack](#technology-stack)
5. [Authentication Flow](#authentication-flow)
6. [Data Flow](#data-flow)
7. [Environment Configuration](#environment-configuration)
8. [Setup and Installation](#setup-and-installation)
9. [Deployment](#deployment)
10. [Troubleshooting](#troubleshooting)

---

## Overview

**AI-Pallet-Piler** is a comprehensive warehouse automation system designed to optimize pallet handling and logistics operations. It uses a microservices architecture with:

- 🌐 **Multi-platform UIs** - Web portal (React) + Mobile/PWA app (Next.js)
- ⚙️ **API Gateway** - Centralized request routing and middleware
- 🖥️ **Backend Service** - Business logic with AI optimization
- 🔐 **Security API** - Authentication and token management
- 🗄️ **PostgreSQL** - Data persistence
- ⚡ **Redis** - Token caching and session management

### Key Features
- **JWT-based Authentication** - Secure token-based access control
- **Badge & Email Login** - Pickers use badge numbers, managers use email/password
- **Automatic Order Packing** - AI optimizes item-to-pallet assignments
- **Real-time Inventory** - Live stock level tracking
- **Multi-user Roles** - Admin, manager, and picker access levels

---

## System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB["🌐 Web Portal<br/>(React/Vite)<br/>Port 5173"]
        APP["📱 Mobile App<br/>(Next.js/PWA)<br/>Port 3000"]
    end
    
    subgraph "Gateway Layer"
        GW["⚙️ API Gateway<br/>(FastAPI)<br/>Port 8080<br/>Request Routing<br/>Auth Proxy"]
    end
    
    subgraph "Service Layer"
        BACKEND["🖥️ Backend<br/>(FastAPI)<br/>Port 8000<br/>Business Logic<br/>Packing Algorithm"]
        SECURITY["🔐 Security API<br/>(FastAPI)<br/>Port 8000<br/>Token Management<br/>Credential Validation"]
    end
    
    subgraph "Data Layer"
        DB["🗄️ PostgreSQL<br/>Port 5432<br/>Primary Datastore"]
        REDIS["⚡ Redis<br/>Port 6379<br/>Token Cache"]
    end
    
    WEB -->|HTTP/HTTPS| GW
    APP -->|HTTP/HTTPS| GW
    
    GW -->|/api/v1/*| BACKEND
    GW -->|/auth/v1/*| SECURITY
    
    BACKEND --> DB
    SECURITY --> DB
    SECURITY --> REDIS
    
    style GW fill:#95a5a6,stroke:#2c3e50,color:#fff
    style BACKEND fill:#3498db,stroke:#2c3e50,color:#fff
    style SECURITY fill:#e74c3c,stroke:#2c3e50,color:#fff
    style DB fill:#f39c12,stroke:#2c3e50,color:#fff
    style REDIS fill:#27ae60,stroke:#2c3e50,color:#fff
```

### Service Communication Pattern

```mermaid
graph LR
    subgraph "Frontend"
        CLIENT["Client Apps"]
    end
    
    subgraph "API Layer"
        GW["API Gateway<br/>Port 8080"]
    end
    
    subgraph "Internal Services"
        BE["Backend<br/>Port 8000"]
        AUTH["Security API<br/>Port 8000"]
    end
    
    subgraph "Infrastructure"
        DB["PostgreSQL<br/>Port 5432"]
        CACHE["Redis<br/>Port 6379"]
    end
    
    CLIENT -->|All Requests| GW
    GW -->|Proxy + Validate| BE
    GW -->|Proxy Auth| AUTH
    BE -->|SQL Queries| DB
    AUTH -->|SQL Queries| DB
    AUTH -->|Token Storage| CACHE
    
    style GW fill:#95a5a6,stroke:#2c3e50,color:#fff,stroke-width:3px
    style AUTH fill:#e74c3c,stroke:#2c3e50,color:#fff
    style BE fill:#3498db,stroke:#2c3e50,color:#fff
```

---

## Service Components

### 1. Front-end-Web (React/Vite)
**Purpose:** Manager and admin web dashboard  
**Technology:** React, TypeScript, Vite, TailwindCSS  
**Port:** 5173  
**Key Features:**
- Order management interface
- Inventory dashboard
- Real-time reports
- User settings

**Environment Variables:**
```
VITE_API_BASE_URL=http://localhost:8080/api
```

---

### 2. Front-end-App (Next.js/PWA)
**Purpose:** Mobile-optimized picker application  
**Technology:** Next.js, TypeScript, PWA, TailwindCSS  
**Port:** 3000  
**Key Features:**
- Badge-based login
- Order picking interface
- PWA offline support
- Mobile-responsive design

**Environment Variables:**
```
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

---

### 3. API Gateway (FastAPI)
**Purpose:** Central request routing and middleware  
**Technology:** FastAPI, Python 3.10+, HTTPX  
**Port:** 8080  
**Key Functions:**
- Request routing to services
- Authentication proxy to Security API
- Request ID generation (tracing)
- Logging and metrics
- CORS handling
- Health checks

**Services Proxied:**
- `/api/v1/*` → Backend (port 8000)
- `/auth/v1/*` → Security API (port 8000)

**Environment Variables:**
```
SECURITY_API_URL=http://security-api:8000
url_backend=http://backend:8000/api/v1
API_GATEWAY_PORT=8080
LOG_LEVEL=INFO
```

---

### 4. Backend (FastAPI)
**Purpose:** Business logic and core operations  
**Technology:** FastAPI, Python 3.11+, SQLModel, Google OR-Tools  
**Port:** 8000  
**Key Functions:**
- Order management (CRUD, status tracking)
- Inventory management
- Product management
- User management
- Credential validation (for Security API)
- Pallet packing optimization (AI)
- Background order processing

**Database:** PostgreSQL (shared)

**Environment Variables:**
```
BACKEND_HOST=backend
BACKEND_PORT=8000
DATABASE_URL=postgresql+asyncpg://...
```

**See:** [Backend Documentation](../Backend.wiki/Home.md)

---

### 5. Security API (FastAPI)
**Purpose:** Authentication and token management  
**Technology:** FastAPI, Python 3.12+, Redis, JWT  
**Port:** 8000  
**Key Functions:**
- User login (badge and email/password)
- JWT token generation and refresh
- Token validation via Redis cache
- User credential verification
- Token revocation/logout

**Database:** PostgreSQL (shared data), Redis (token cache)

**Environment Variables:**
```
SECURITY_API_HOST=security-api
SECURITY_API_PORT=8090
USER_SERVICE_URL=http://backend:8000
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
REDIS_HOST=redis
REDIS_PORT=6379
```

**See:** [Security API Documentation](../Security-API.wiki/Home.md)

---

### 6. PostgreSQL Database
**Port:** 5432  
**Purpose:** Primary data store  
**Features:**
- Async driver (asyncpg)
- Tables auto-created on startup
- Shared between Backend and Security API

**Credentials (from .env):**
```
POSTGRES_USER=admin
POSTGRES_PASSWORD=adm1n
POSTGRES_DB=wms_database
POSTGRES_HOST=database
```

---

### 7. Redis Cache
**Port:** 6379  
**Purpose:** JWT token caching  
**Used by:** Security API for token blacklisting and storage

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend Web** | React 18, TypeScript, Vite, TailwindCSS | Web dashboard |
| **Frontend App** | Next.js 14, TypeScript, PWA, TailwindCSS | Mobile app |
| **API Gateway** | FastAPI, Python 3.10, HTTPX, Uvicorn | Request routing |
| **Backend** | FastAPI, Python 3.11, SQLModel, Google OR-Tools | Business logic |
| **Security** | FastAPI, Python 3.12, JWT, Redis | Authentication |
| **Database** | PostgreSQL 13+, asyncpg driver | Data persistence |
| **Cache** | Redis 6+ | Session/token cache |
| **Orchestration** | Docker Compose | Service management |

---

## Authentication Flow

### Login Flow (Badge - Pickers)

```mermaid
sequenceDiagram
    participant Picker as Picker App
    participant GW as API Gateway
    participant SEC as Security API
    participant BE as Backend
    participant DB as PostgreSQL
    
    Picker->>GW: POST /auth/v1/login-badge<br/>{badge_number}
    GW->>SEC: Proxy to Security API
    SEC->>BE: POST /api/v1/auth/validate<br/>Get user by badge
    BE->>DB: Query user by badge_number
    DB-->>BE: User record
    BE-->>SEC: User data {id, role, email}
    SEC->>DB: Store refresh token JTI
    SEC-->>GW: {access_token, refresh_token}
    GW-->>Picker: {access_token, refresh_token}
    Picker->>Picker: Store in localStorage
    Picker->>Picker: Redirect to dashboard
```

### Login Flow (Email/Password - Managers/Admins)

```mermaid
sequenceDiagram
    participant Manager as Web Portal
    participant GW as API Gateway
    participant SEC as Security API
    participant BE as Backend
    participant DB as PostgreSQL
    
    Manager->>GW: POST /auth/v1/login<br/>{email, password}
    GW->>SEC: Proxy to Security API
    SEC->>BE: POST /api/v1/auth/validate<br/>Verify email + password
    BE->>DB: Query user by email
    DB-->>BE: User record
    BE->>BE: Verify password hash
    BE-->>SEC: User data {id, role, email}
    SEC->>DB: Store refresh token JTI
    SEC-->>GW: {access_token, refresh_token}
    GW-->>Manager: {access_token, refresh_token}
    Manager->>Manager: Store in localStorage
    Manager->>Manager: Decode JWT for user info
```

### Token Validation Flow

```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant BE as Backend
    participant SEC as Security API
    participant REDIS as Redis
    
    Client->>GW: GET /api/v1/orders<br/>Authorization: Bearer token
    GW->>SEC: POST /auth/v1/validate<br/>token
    SEC->>REDIS: Check token blacklist
    REDIS-->>SEC: Token OK / blacklisted
    SEC-->>GW: Valid / Invalid
    GW->>BE: Forward request (if valid)
    BE-->>GW: Response
    GW-->>Client: Response
```

---

## Data Flow

### Typical Request Flow (Authenticated)

```
1. Client Request
   └─ Includes Authorization header (JWT token)

2. API Gateway (8080)
   └─ Validates token format
   └─ Proxies to appropriate service
   └─ Adds Request ID header (for tracing)

3. Backend Service (8000)
   └─ Receives authenticated request
   └─ Processes business logic
   └─ Queries database
   └─ Returns JSON response

4. API Gateway (return)
   └─ Logs response
   └─ Returns to client

5. Client
   └─ Processes response
   └─ Updates UI state
```

### Order Processing Flow

```mermaid
graph TD
    A["New Order Created<br/>(POST /api/v1/orders)"] --> B["Order stored in DB<br/>(status: pending)"]
    B --> C["PalletPiler Service<br/>(Background Worker)"]
    C --> D["Query pending orders"]
    D --> E["Get order items &<br/>product dimensions"]
    E --> F["Run Packing Algorithm<br/>(Google OR-Tools)"]
    F --> G["Generate Packing Plan<br/>(JSON)"]
    G --> H["Update Order<br/>(status: processing,<br/>packing_plan: {...})"]
    H --> I["Picker uses packing plan<br/>to pick items"]
    I --> J["Update status to packed<br/>on completion"]
    
    style A fill:#27ae60,stroke:#2c3e50,color:#fff
    style C fill:#2980b9,stroke:#2c3e50,color:#fff
    style F fill:#e74c3c,stroke:#2c3e50,color:#fff
    style J fill:#8e44ad,stroke:#2c3e50,color:#fff
```

---

## Environment Configuration

### Docker Compose Environment File (.env)

```bash
# Shared
ENVIRONMENT=development

# PostgreSQL
POSTGRES_USER=admin
POSTGRES_PASSWORD=adm1n
POSTGRES_DB=wms_database
POSTGRES_HOST=database
POSTGRES_PORT=5432

# Backend
BACKEND_HOST=backend
BACKEND_PORT=8000
SECRET_KEY=your-secret-key

# API Gateway
SECURITY_API_URL=http://security-api:8000
API_GATEWAY_HOST=api-gateway
API_GATEWAY_PORT=8080
url_backend=http://backend:8000/api/v1
LOG_LEVEL=INFO

# Security API
SECURITY_API_HOST=security-api
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
USER_SERVICE_URL=http://backend:8000
REDIS_HOST=redis
REDIS_PORT=6379

# Frontend URLs
VITE_API_BASE_URL=http://localhost:8080/api
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

---

## Setup and Installation

See detailed guides:
- [Setup & Installation Guide](Setup-and-Installation.md)
- [Docker Compose Setup](../../Architecture/README.md)

Quick start:
```bash
cd Architecture
docker compose up --build -d
```

---

## Deployment

See [Deployment Guide](Deployment.md) for production setup

---

## Troubleshooting

Common issues and solutions - see [Troubleshooting Guide](Service-Components.md#troubleshooting)

---

## Service Documentation Links

- 📄 [Backend Service Details](../Backend.wiki/Home.md)
- 🔐 [Security API Details](../Security-API.wiki/Home.md)
- ⚙️ [API Gateway Details](../API-gateway.wiki/Home.md)
- 🧮 [Pallet Piling Algorithm](../Backend.wiki/Piler-Algorithm.md)