# AI-Pallet-Piler System Architecture

**Welcome!** This documentation covers the complete system architecture of the AI-Pallet-Piler warehouse automation platform.

## Quick Links

📋 **Getting Started**
- [Setup & Installation](Setup-and-Installation.md) - How to set up the system
- [Service Components](Service-Components.md) - Overview of each service

🏗️ **Architecture Deep Dives**
- [Data Flow](Data-Flow.md) - How requests flow through the system
- [Authentication](Authentication.md) - Login, tokens, and security flows
- [API Documentation](API-Documentation.md) - Complete endpoint reference

🚀 **Operations**
- [Deployment](Deployment.md) - Production deployment guide
- [References](References-and-Documentation.md) - Additional resources

---

## System Overview

AI-Pallet-Piler is a **microservices-based warehouse automation system** with:

- **🌐 Dual Frontends** - Web portal (React) + Mobile app (Next.js)
- **⚙️ API Gateway** - Centralized request routing & middleware
- **🖥️ Backend Service** - Business logic with AI optimization
- **🔐 Security API** - Authentication & token management
- **🗄️ PostgreSQL** - Data persistence
- **⚡ Redis** - Token caching

### Key Capabilities

| Feature | Purpose |
|---------|---------|
| **Badge Login** | Quick picker identification |
| **Email/Password** | Manager and admin access |
| **AI Packing** | Optimize item-to-pallet assignments |
| **Real-time Inventory** | Live stock level tracking |
| **Order Workflow** | Complete order lifecycle management |

---

## Architecture at a Glance

```mermaid
graph TB
    subgraph UI["🌐 Frontends"]
        WEB["Web Portal<br/>Port 5173"]
        APP["Mobile App<br/>Port 3000"]
    end
    
    subgraph Gateway["⚙️ API Layer"]
        GW["API Gateway<br/>Port 8080"]
    end
    
    subgraph Services["🖥️ Services"]
        BE["Backend<br/>Port 8000"]
        SEC["Security API<br/>Port 8000"]
    end
    
    subgraph Data["🗄️ Data Layer"]
        DB["PostgreSQL"]
        CACHE["Redis"]
    end
    
    WEB --> GW
    APP --> GW
    GW --> BE
    GW --> SEC
    BE --> DB
    SEC --> DB
    SEC --> CACHE
    
    style GW fill:#95a5a6,stroke:#2c3e50,color:#fff,stroke-width:3px
    style BE fill:#3498db,stroke:#2c3e50,color:#fff
    style SEC fill:#e74c3c,stroke:#2c3e50,color:#fff
    style DB fill:#f39c12,stroke:#2c3e50,color:#fff
    style CACHE fill:#27ae60,stroke:#2c3e50,color:#fff
```

---

## Core Concepts

### Microservices
Each service runs independently in Docker containers and communicates via HTTP/REST APIs.

**Services:**
- **Frontend Web** - Manager/admin dashboard (React/Vite)
- **Frontend App** - Picker mobile app (Next.js/PWA)
- **API Gateway** - Request routing and middleware (FastAPI)
- **Backend** - Business logic and algorithm (FastAPI)
- **Security API** - Authentication (FastAPI)

### Request Flow
All client requests go through the **API Gateway** which:
1. Validates the request
2. Authenticates the user (via Security API)
3. Routes to the appropriate service
4. Returns the response

### Authentication
- **Pickers** login with badge number → quick access
- **Managers/Admins** login with email/password → full access
- All requests use **JWT tokens** for stateless auth
- **Redis** caches token status for fast validation

---

## What This Documentation Covers

### 📘 Setup & Deployment
- System requirements and prerequisites
- Docker Compose configuration
- Environment variables
- Production deployment

### 📊 Architecture Details
- Service components and responsibilities
- Technology stack
- Request and data flows
- Error handling

### 🔐 Security & Authentication
- Login flows (badge and email/password)
- Token management (generation, refresh, validation)
- User roles and permissions
- Security best practices

### 📚 API Reference
- Complete endpoint listing
- Request/response formats
- Data models
- Status codes

### 🎯 Business Logic
- [Pallet Piling Algorithm](../Backend.wiki/Piler-Algorithm.md)
- Order processing workflow
- Inventory management
- Reporting capabilities

---

## Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| **Frontend (Web)** | React 18, TypeScript, Tailwind CSS |
| **Frontend (Mobile)** | Next.js, TypeScript, PWA |
| **API Gateway** | FastAPI, Python 3.10 |
| **Backend** | FastAPI, Python 3.11, SQLModel |
| **Security** | FastAPI, Python 3.12, JWT, Redis |
| **Database** | PostgreSQL 13+ |
| **Cache** | Redis 6+ |
| **Orchestration** | Docker Compose |

---

## Service Responsibilities

### API Gateway (Port 8080)
- Route all incoming requests to appropriate services
- Validate authentication tokens
- Add tracing information (request IDs)
- Log all activity
- Serve health check endpoints

### Backend (Port 8000)
- Handle business operations (orders, inventory, products)
- Run pallet optimization algorithm
- Validate user credentials (for Security API)
- Manage data persistence
- Generate reports

### Security API (Port 8000)
- Handle user login (badge and email/password)
- Generate and validate JWT tokens
- Manage token refresh and revocation
- Store token metadata in Redis
- Validate credentials against backend

---

## Environment & Configuration

All services are configured via `.env` file with variables for:
- Database connection
- Service ports and URLs
- JWT settings (algorithm, expiration)
- Logging levels
- Frontend API URLs

See [Setup & Installation](Setup-and-Installation.md) for details.

---

## For More Information

**New to the system?**  
Start with [Setup & Installation](Setup-and-Installation.md)

**Want to understand the components?**  
See [Service Components](Service-Components.md)

**How does authentication work?**  
Check [Authentication](Authentication.md)

**Need to understand data flow?**  
Read [Data Flow](Data-Flow.md)

**Looking for API endpoints?**  
See [API Documentation](API-Documentation.md)

**Ready to deploy?**  
Go to [Deployment](Deployment.md)

---

## Service-Specific Documentation

For detailed documentation about each service:
- **[Backend Service](../Backend.wiki/Home.md)** - Business logic and data models
- **[Security API](../Security-API.wiki/Home.md)** - Authentication implementation
- **[API Gateway](../API-gateway.wiki/Home.md)** - Request routing and middleware

---

## Quick Facts

- **Architecture**: Microservices with API Gateway pattern
- **Deployment**: Docker Compose (development) / Kubernetes (future)
- **Communication**: HTTP/REST with JSON
- **Authentication**: JWT tokens with Redis-backed validation
- **Database**: PostgreSQL with async driver (asyncpg)
- **Async Processing**: FastAPI with asyncio throughout

---

## Questions?

- 🐞 Found a bug? Contact the development team
- 📚 Need clarification? Check the specific service documentation
- 🚀 Want to contribute? See [References](References-and-Documentation.md)
