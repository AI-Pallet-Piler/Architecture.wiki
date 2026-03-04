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

## Documentation Scope

This page is intentionally concise. It is the navigation entry point for Architecture docs, while detailed content lives in focused pages.

### Canonical Pages
- **System setup and environment variables:** [Setup & Installation](Setup-and-Installation.md)
- **Service boundaries and responsibilities:** [Service Components](Service-Components.md)
- **Request lifecycle and processing paths:** [Data Flow](Data-Flow.md)
- **Authentication and token lifecycle:** [Authentication](Authentication.md)
- **Endpoints and payload contracts:** [API Documentation](API-Documentation.md)
- **Deployment and operational troubleshooting:** [Deployment](Deployment.md)

---

## Cross-Repo Deep Dives

- **[Backend Service](https://github.com/AI-Pallet-Piler/Backend/wiki)** - Business logic, models, and algorithm integration
- **[Security API](https://github.com/AI-Pallet-Piler/Security-API/wiki)** - Auth implementation and token service internals
- **[API Gateway](https://github.com/AI-Pallet-Piler/API-gateway/wiki)** - Routing, middleware, and observability
- **[Pallet Piling Algorithm](https://github.com/AI-Pallet-Piler/Backend/wiki/Piler-Algorithm)** - Packing strategy details

---

## Reading Path

1. Start with [Setup & Installation](Setup-and-Installation.md)
2. Review [Service Components](Service-Components.md)
3. Follow [Data Flow](Data-Flow.md)
4. Read [Authentication](Authentication.md)
5. Use [API Documentation](API-Documentation.md) as reference

---

## References

- Additional resources and external links: [References](References-and-Documentation.md)
