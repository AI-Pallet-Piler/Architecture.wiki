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