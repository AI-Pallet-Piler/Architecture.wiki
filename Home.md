# AI-Pallet-Piler Architecture Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Service Components](#service-components)
4. [Technology Stack](#technology-stack)
5. [Prerequisites](#prerequisites)
6. [Setup and Installation](#setup-and-installation)
7. [Environment Configuration](#environment-configuration)
8. [Running Services](#running-services)
9. [Service Dependencies](#service-dependencies)
10. [API Documentation](#api-documentation)
11. [Data Flow](#data-flow)
12. [Deployment](#deployment)
13. [Troubleshooting](#troubleshooting)

---

## Project Overview

AI-Pallet-Piler is a comprehensive warehouse automation system designed to optimize pallet handling and logistics operations. The project utilizes a microservices architecture with containerized services orchestrated through Docker Compose.

### Key Features
- **Distributed Architecture** - Multiple specialized services working together
- **Containerization** - All services packaged in Docker containers
- **API Gateway Pattern** - Centralized request routing and management
- **Authentication & Security** - JWT-based security API for token management
- **Multi-platform UIs** - Both web and mobile/PWA frontends
- **Real-time Data Processing** - Backend with algorithmic calculations
- **Health Monitoring** - Integrated health checks and logging

---

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     Client Layer                        │
├─────────────────────────────────────────────────────────┤
│  Front-end-Web (React/Vite)  │  Front-end-App (Next.js) │
│  Port: 5173                   │  Port: 3000             │
└──────────────┬─────────────────────────────┬────────────┘
               │                             │
               └─────────────┬───────────────┘
                             │
                    ┌────────▼────────┐
                    │  API Gateway    │
                    │  (FastAPI)      │
                    │  Port: 8080     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼─────┐    ┌────────▼────────┐    ┌─────▼───────┐
   │ Backend  │    │ Security API    │    │   Redis     │
   │ (FastAPI)│    │ (FastAPI)       │    │ (Cache)     │
   │ Port:8000|    │ Port: 8090      │    │ Port: 6379  │
   └────┬─────┘    └────────┬────────┘    └─────────────┘
        │                   │
        └───────────┬───────┘
                    │
            ┌───────▼─────────┐
            │   PostgreSQL    │
            │   (Database)    │
            │   Port: 5432    │
            └─────────────────┘
```

### Architecture Layers

**1. Presentation Layer**
- Front-end-Web: Web-based dashboard (React/Vite)
- Front-end-App: Mobile/PWA application (Next.js)

**2. API Gateway Layer**
- Request routing and load balancing
- Middleware processing
- Request/response logging
- Health checks and metrics

**3. Service Layer**
- Backend: Business logic and calculations
- Security API: Authentication and authorization
- Data persistence and caching

**4. Data Layer**
- PostgreSQL: Primary database
- Redis: Caching and session management

---