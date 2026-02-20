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
   │ Backend   │    │ Security API    │    │   Redis     │
   │ (FastAPI) │    │ (FastAPI)       │    │ (Cache)     │
   │ Port: 8000    │ Port: 8090      │    │ Port: 6379  │
   └────┬─────┘    └────────┬────────┘    └─────────────┘
        │                   │
        └───────────┬───────┘
                    │
            ┌───────▼────────┐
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

## Service Components

### 1. **Front-end-Web** (React/Vite)
**Purpose:** Web-based dashboard for warehouse management
**Technology:** React, TypeScript, Vite, Tailwind CSS
**Port:** 5173 (configurable via `FRONTEND_WEB_PORT`)
**Key Features:**
- Responsive web interface
- Real-time dashboard
- Report generation
- Settings management

**Volume Mounts:**
```yaml
volumes:
  - ../Front-end-Web:/app           # Source code
  - /app/node_modules               # Cached dependencies
```

**Environment Variables:**
- `VITE_API_BASE_URL` - API endpoint URL

---

### 2. **Front-end-App** (Next.js/PWA)
**Purpose:** Mobile-optimized application with PWA capabilities
**Technology:** Next.js, TypeScript, PWA, TailwindCSS
**Port:** 3000 (configurable via `FRONTEND_APP_PORT`)
**Key Features:**
- Progressive Web App functionality
- Mobile-responsive design
- Offline capabilities
- 3D warehouse visualization

**Volume Mounts:**
```yaml
volumes:
  - ../Front-end-App:/app           # Source code
  - /app/node_modules               # Cached dependencies
```

**Environment Variables:**
- `NEXT_PUBLIC_API_URL` - API endpoint URL

---

### 3. **API Gateway** (FastAPI)
**Purpose:** Central entry point for all API requests
**Technology:** FastAPI, Python 3.8+, HTTPX, Uvicorn
**Port:** 8080 (configurable via `API_GATEWAY_PORT`)

**Key Features:**
- HTTP request proxying to backend services
- Structured JSON logging
- Request metrics (Prometheus-compatible)
- Health checks (basic, liveness, readiness)
- Request ID generation for tracing
- CORS support
- Request size validation
- Graceful shutdown handling

**Core Responsibilities:**
- Route incoming requests to appropriate services
- Monitor upstream services health
- Aggregate metrics and logs
- Handle cross-cutting concerns

**Environment Variables:**
```
url_backend              - Backend service URL
check_upstream_services  - Enable upstream health checks
LOG_LEVEL               - Logging verbosity (DEBUG, INFO, WARNING, ERROR)
LOG_FILE_PATH           - Path to log file
LOG_MAX_BYTES           - Maximum log file size
LOG_BACKUP_COUNT        - Number of backup log files
```

**Endpoints:**
- `/health` - Basic health check
- `/live` - Liveness probe
- `/ready` - Readiness probe
- `/metrics` - Prometheus metrics
- `/*` - Proxy to backend services

---

### 4. **Backend** (FastAPI)
**Purpose:** Core business logic and data processing
**Technology:** FastAPI, Python 3.9+, SQLAlchemy, Pydantic
**Port:** 8000 (configurable via `BACKEND_PORT`)

**Key Features:**
- RESTful API endpoints
- Database ORM with SQLAlchemy
- Data validation with Pydantic
- JWT token integration
- Business logic algorithms
- Database migration support

**Environment Variables:**
```
DATABASE_URL                  - PostgreSQL connection string
SECRET_KEY                    - Secret for encryption/hashing
JWT_ALGORITHM                 - JWT signing algorithm (typically HS256)
ACCESS_TOKEN_EXPIRE_MINUTES   - Token expiration time
```

**Dependencies:**
- PostgreSQL database (must be healthy before starting)
- Security API for token validation

**Key Modules:**
- `/algorithms` - Pallet optimization algorithms
- `/api` - API route handlers
- `/core` - Core business logic
- `/models` - Data models
- `/services` - Business services

---

### 5. **Security API** (FastAPI)
**Purpose:** Authentication, authorization, and token management
**Technology:** FastAPI, Python, Redis, JWT
**Port:** 8090 (mapped from internal 8000, configurable via `SECURITY_API_PORT`)

**Key Features:**
- JWT token generation and validation
- Token refresh mechanism
- User authentication
- Role-based access control (RBAC)
- Token rotation support
- Refresh token management with Redis

**Environment Variables:**
```
SECRET_KEY                      - JWT secret key
ALGORITHM                       - JWT algorithm (e.g., HS256)
ACCESS_TOKEN_EXPIRE_MINUTES     - Access token lifetime
REFRESH_TOKEN_EXPIRE_DAYS       - Refresh token lifetime
USER_SERVICE_URL                - External user service URL
USER_SERVICE_API_KEY            - API key for user service
USER_SERVICE_TIMEOUT            - Timeout for user service calls
REDIS_HOST                      - Redis server hostname
REDIS_PORT                      - Redis server port
REDIS_DB                        - Redis database number
REDIS_PASSWORD                  - Redis authentication password
REDIS_PREFIX                    - Key prefix for Redis entries
ROTATE_REFRESH_TOKEN            - Enable automatic token rotation
MAX_ACTIVE_REFRESH_PER_USER     - Maximum concurrent refresh tokens per user
LOG_LEVEL                       - Logging level
```

**Dependencies:**
- Redis (for token storage and validation)
- User service (for user validation)

---

### 6. **PostgreSQL Database**
**Purpose:** Primary data persistence
**Image:** postgres:latest
**Port:** 5432 (configurable via `POSTGRES_PORT`)

**Configuration:**
```yaml
environment:
  POSTGRES_USER: ${POSTGRES_USER}
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
  POSTGRES_DB: ${POSTGRES_DB}
```

**Health Check:**
- Type: Command shell
- Test: `pg_isready -U ${POSTGRES_USER}`
- Interval: 10 seconds
- Timeout: 5 seconds
- Retries: 5
- Start period: 10 seconds

**Data Persistence:**
- Data is stored in Docker volumes
- Automatic restart on failure

**Key Tables:**
- Users
- Orders
- Pallets
- Warehouse configurations
- Authentication logs

---

### 7. **Redis Cache**
**Purpose:** Session management and token caching
**Image:** redis:latest
**Port:** 6379 (configurable via `REDIS_PORT`)

**Usage:**
- Refresh token storage
- Session caching
- Rate limiting data
- Temporary data storage

**Configuration:**
- Optional password authentication
- Automatic restart on failure
- Default persistence settings

---

## Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Frontend (Web)** | React | Latest | Dashboard UI |
| | TypeScript | Latest | Type safety |
| | Vite | Latest | Build tool |
| **Frontend (App)** | Next.js | Latest | PWA framework |
| | TypeScript | Latest | Type safety |
| | TailwindCSS | Latest | Styling |
| **API Gateway** | FastAPI | Latest | Request routing |
| | Python | 3.8+ | Runtime |
| | Uvicorn | Latest | ASGI server |
| **Backend** | FastAPI | Latest | API framework |
| | Python | 3.9+ | Runtime |
| | SQLAlchemy | Latest | ORM |
| | Pydantic | Latest | Data validation |
| **Security** | FastAPI | Latest | Auth API |
| | Python | 3.8+ | Runtime |
| | JWT | - | Token standard |
| **Cache** | Redis | Latest | In-memory store |
| **Database** | PostgreSQL | Latest | Relational DB |
| **Orchestration** | Docker | Latest | Containerization |
| | Docker Compose | Latest | Orchestration |

---

## Prerequisites

### System Requirements
- **OS:** Windows 10+, macOS 10.15+, Linux (Ubuntu 18.04+)
- **RAM:** Minimum 4GB (8GB recommended)
- **Disk Space:** Minimum 5GB free space

### Software Requirements
1. **Docker Desktop**
   - Download: https://www.docker.com/products/docker-desktop
   - Includes Docker Engine and Docker Compose
   - Minimum version: 20.10+

2. **Git** (optional but recommended)
   - Download: https://git-scm.com/
   - For cloning repositories

3. **Node.js** (optional, if developing frontend)
   - Download: https://nodejs.org/
   - Version: 16.0+

4. **Python** (optional, if developing backend/gateway)
   - Download: https://www.python.org/
   - Version: 3.9+

### Network Requirements
- Ports 3000, 5173, 8000, 8080, 8090, 5432, 6379 must be available
- Outbound internet access for pulling Docker images

---

## Setup and Installation

### Step 1: Clone the Repository

```bash
# Create project directory
mkdir AI-Pallet-Piler
cd AI-Pallet-Piler

# Clone the Architecture repository
git clone https://github.com/AI-Pallet-Piler/Architecture.git
cd Architecture
```

### Step 2: Automatic Repository Setup (Optional)

Run the setup script to automatically clone all required repositories:

```bash
python setup.py
```

This script will:
- Clone the Backend repository
- Clone the API Gateway repository
- Clone the Security API repository
- Clone both Frontend repositories
- Place them all in the parent directory alongside the Architecture folder

**Manual Alternative:**
If you prefer to clone manually, run:

```bash
cd ..
git clone https://github.com/AI-Pallet-Piler/Backend.git
git clone https://github.com/AI-Pallet-Piler/API-gateway.git
git clone https://github.com/AI-Pallet-Piler/Security-API.git
git clone https://github.com/AI-Pallet-Piler/Front-end-Web.git
git clone https://github.com/AI-Pallet-Piler/Front-end-App.git
cd Architecture
```

### Step 3: Verify Directory Structure

Ensure your directory structure matches:

```
AI-Pallet-Piler/
├── Architecture/               ← You are here
│   ├── compose.yaml
│   ├── setup.py
│   ├── .env
│   └── README.md
├── Backend/
├── api-gateway/
├── security-api/
├── Front-end-Web/
└── Front-end-App/
```

### Step 4: Configure Environment Variables

See [Environment Configuration](#environment-configuration) section below.

---

## Environment Configuration

### Create `.env` File

Copy `example.env` to `.env` in the Architecture directory and modify as needed:

```bash
cp example.env .env
```

### Environment Variables Reference

#### Database Configuration
```
POSTGRES_USER=admin
POSTGRES_PASSWORD=secure_password_here
POSTGRES_DB=ai_pallet_piler
POSTGRES_PORT=5432
DATABASE_URL=postgresql://admin:secure_password_here@postgres-database:5432/ai_pallet_piler
```

#### Frontend Configuration
```
FRONTEND_WEB_PORT=5173
FRONTEND_APP_PORT=3000
VITE_API_BASE_URL=http://localhost:8080
NEXT_PUBLIC_API_URL=http://localhost:8080
```

#### Backend Configuration
```
BACKEND_PORT=8000
SECRET_KEY=your-secret-key-min-32-chars-long
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

#### API Gateway Configuration
```
API_GATEWAY_PORT=8080
url_backend=http://backend:8000
check_upstream_services=true
LOG_LEVEL=INFO
LOG_FILE_PATH=/app/logs
LOG_MAX_BYTES=10485760
LOG_BACKUP_COUNT=5
```

#### Security API Configuration
```
SECURITY_API_PORT=8090
ALGORITHM=HS256
REFRESH_TOKEN_EXPIRE_DAYS=7
USER_SERVICE_URL=http://user-service:8080
USER_SERVICE_API_KEY=your-api-key
USER_SERVICE_TIMEOUT=10
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0
REDIS_PASSWORD=
REDIS_PREFIX=auth:
ROTATE_REFRESH_TOKEN=true
MAX_ACTIVE_REFRESH_PER_USER=5
LOG_LEVEL=INFO
```

#### Redis Configuration
```
REDIS_PORT=6379
REDIS_PASSWORD=
```

### Security Best Practices

⚠️ **Important:** Never commit `.env` to version control. The `.gitignore` file should include `.env`.

**Recommendations:**
- Use strong, unique passwords for PostgreSQL
- Generate secure `SECRET_KEY` using: `python -c "import secrets; print(secrets.token_urlsafe(32))"`
- Rotate secrets regularly in production
- Use environment-specific `.env` files for development/production
- Store production secrets in secure vaults (AWS Secrets Manager, HashiCorp Vault, etc.)

---

## Running Services

### Start All Services

```bash
# From the Architecture directory
docker compose up -d

# With build (to rebuild images if needed)
docker compose up -d --build

# With verbose output (without -d flag)
docker compose up

# Follow logs
docker compose logs -f
```

### Start Specific Services

```bash
# Start only the database
docker compose up -d database

# Start backend and database
docker compose up -d backend database

# Start frontend only
docker compose up -d front-end-web front-end-app

# Start security services
docker compose up -d security-api redis
```

### View Running Services

```bash
# List all containers
docker compose ps

# Show detailed status
docker compose ps --all
```

### View Service Logs

```bash
# All services
docker compose logs

# Specific service
docker compose logs backend

# Follow logs in real-time
docker compose logs -f api-gateway

# Last 100 lines
docker compose logs --tail=100 security-api

# Show logs with timestamps
docker compose logs --timestamps database
```

### Stop Services

```bash
# Stop all services (keeps containers)
docker compose stop

# Stop specific service
docker compose stop backend

# Stop and remove containers
docker compose down

# Remove volumes as well (deletes data!)
docker compose down -v
```

### Restart Services

```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart backend

# Restart with rebuild
docker compose up -d --build
```

### Scale Services

Some services can be scaled (though stateful services like database cannot):

```bash
# Scale backend to 2 instances
docker compose up -d --scale backend=2

# Reset to 1 instance
docker compose up -d --scale backend=1
```

---

## Service Dependencies

### Dependency Graph

```
front-end-web        front-end-app
        │                  │
        └──────────┬───────┘
                   │
            api-gateway
            /      │      \
           /       │       \
      backend   security-api  redis
           │          │       │
           └─────┬────┴───────┘
                 │
            database
```

### Startup Order

Docker Compose automatically manages dependencies:

1. **Redis** - No dependencies (starts first)
2. **PostgreSQL** - No dependencies, health check enabled
3. **Backend** - Waits for database to be healthy
4. **Security API** - Waits for Redis
5. **API Gateway** - Starts after above services
6. **Frontend Services** - No strict dependencies

### Health Checks

Only **PostgreSQL** has an explicit health check. Others depend on readiness probes or manual verification.

**Verify service health:**
```bash
# Check API Gateway
curl http://localhost:8080/health

# Check Backend
curl http://localhost:8000/docs

# Check Security API
curl http://localhost:8090/docs

# Check PostgreSQL
docker compose exec database pg_isready -U $POSTGRES_USER

# Check Redis
docker compose exec redis redis-cli ping
```

---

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

## Deployment

### Docker Image Building

Services are automatically built from Dockerfiles when running:

```bash
docker compose up -d --build
```

**Dockerfiles location:**
- API Gateway: `../api-gateway/Dockerfile`
- Backend: `../backend/Dockerfile`
- Security API: `../security-api/Dockerfile`
- Front-end-Web: `../Front-end-Web/Dockerfile`
- Front-end-App: `../Front-end-App/Dockerfile`

### Production Deployment Checklist

- [ ] Use strong, unique secrets in `.env`
- [ ] Enable HTTPS/TLS for all communications
- [ ] Configure proper CORS policies
- [ ] Set up log aggregation (ELK, Splunk, etc.)
- [ ] Enable monitoring and alerting
- [ ] Configure backup strategy for PostgreSQL
- [ ] Set up Redis persistence
- [ ] Use environment-specific configurations
- [ ] Enable rate limiting and DDoS protection
- [ ] Regular security audits and patches
- [ ] Database optimization and indexing
- [ ] Load balancing for multiple instances
- [ ] Health check monitoring
- [ ] Automated deployments (CI/CD)

### Kubernetes Deployment

For Kubernetes deployment, use the health check endpoints:
- `/health` - Basic readiness
- `/live` - Liveness probe
- `/ready` - Readiness probe

Example Kubernetes probes:

```yaml
livenessProbe:
  httpGet:
    path: /live
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

---

## Troubleshooting

### Common Issues and Solutions

#### 1. Port Already in Use

**Error:** `Bind for 0.0.0.0:8080 failed: port is already allocated`

**Solutions:**
```bash
# Find what's using the port
lsof -i :8080                  # Linux/macOS
netstat -ano | findstr :8080   # Windows

# Change port in .env file
API_GATEWAY_PORT=8081

# Or stop the conflicting service
docker compose down
```

#### 2. Database Connection Failed

**Error:** `FATAL: remaining connection slots are reserved for non-replication superuser connections`

**Solutions:**
```bash
# Wait for database health check
docker compose logs database

# Restart database
docker compose restart database

# Check database connection string in .env
DATABASE_URL=postgresql://user:pass@database:5432/dbname
```

#### 3. Docker Daemon Not Running

**Error:** `Cannot connect to Docker daemon`

**Solutions:**
```bash
# Windows/macOS: Start Docker Desktop

# Linux: Start Docker service
sudo systemctl start docker

# Verify Docker is running
docker ps
```

#### 4. Out of Disk Space

**Error:** `no space left on device`

**Solutions:**
```bash
# Remove unused Docker resources
docker system prune

# Remove all containers and volumes
docker compose down -v

# Check disk usage
docker system df
```

#### 5. Memory Issues

**Error:** `OOMKilled` or service crashes with no error

**Solutions:**
```bash
# Limit memory for a service in docker-compose.yml:
services:
  backend:
    mem_limit: 1g
    memswap_limit: 1g

# Increase Docker Desktop memory in settings
```

#### 6. Network Connection Issues

**Error:** `Cannot reach api-gateway from frontend`

**Solutions:**
```bash
# Check if service is running
docker compose ps

# Verify network connectivity
docker compose exec frontend-web ping api-gateway

# Check service DNS
docker compose exec backend getent hosts security-api
```

#### 7. Permission Denied

**Error:** `permission denied while trying to connect to Docker daemon`

**Solutions (Linux):**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply new group membership
newgrp docker

# Restart Docker
sudo systemctl restart docker
```

### Debugging Commands

```bash
# Inspect service configuration
docker compose config

# Validate compose file
docker compose config --quiet

# Check resource usage
docker stats

# View container details
docker inspect container-name

# Execute command in container
docker compose exec service-name bash

# Check environment variables
docker compose exec backend env | grep DATABASE

# Database debugging
docker compose exec database psql -U $POSTGRES_USER -d $POSTGRES_DB

# Redis debugging
docker compose exec redis redis-cli

# View raw logs
docker logs container-name
docker logs -f container-name    # Follow logs

# Network diagnostics
docker network ls
docker network inspect compose-network
```

### Performance Optimization

```bash
# Rebuild without cache for clean build
docker compose build --no-cache

# Prune unused images
docker image prune -a

# Optimize layers with BuildKit
DOCKER_BUILDKIT=1 docker compose build

# Monitor real-time performance
docker stats --no-stream=false
```

### Log Collection

```bash
# Export all logs to file
docker compose logs > combined-logs.txt

# Service-specific logs
docker compose logs backend > backend-logs.txt

# With timestamps and follow mode
docker compose logs -f --timestamps

# Colored output
docker compose logs --timestamps --follow
```

---

## References and Documentation

### Official Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/documentation)
- [React Documentation](https://react.dev/)
- [Next.js Documentation](https://nextjs.org/docs)

### Project Repositories
- [Architecture](https://github.com/AI-Pallet-Piler/Architecture)
- [Backend](https://github.com/AI-Pallet-Piler/Backend)
- [API Gateway](https://github.com/AI-Pallet-Piler/API-gateway)
- [Security API](https://github.com/AI-Pallet-Piler/Security-API)
- [Front-end-Web](https://github.com/AI-Pallet-Piler/Front-end-Web)
- [Front-end-App](https://github.com/AI-Pallet-Piler/Front-end-App)

### Python Modules Reference
- [Python OS Module](https://docs.python.org/3/library/os.html)
- [SQLAlchemy](https://docs.sqlalchemy.org/)
- [Pydantic](https://docs.pydantic.dev/)

### Standards and Protocols
- [JWT (JSON Web Tokens)](https://jwt.io/)
- [OpenAPI Specification](https://spec.openapis.org/)
- [REST API Best Practices](https://restfulapi.net/)
- [Prometheus Metrics](https://prometheus.io/docs/concepts/data_model/)

---

## Support and Contributing

For issues, questions, or contributions:
1. Check existing [GitHub Issues](https://github.com/AI-Pallet-Piler/)
2. Review service-specific documentation in each repository
3. Submit issues with detailed error logs and reproduction steps
4. Follow project contribution guidelines

---

**Last Updated:** February 20, 2026  
**Version:** 1.0
