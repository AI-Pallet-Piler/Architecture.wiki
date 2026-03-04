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

```mermaid
graph TB
    subgraph Frontends["🌐 Frontend Layer"]
        WEB["Front-end-Web<br/>Port 5173"]
        APP["Front-end-App<br/>Port 3000"]
    end
    
    subgraph Gateway["⚙️ API Layer"]
        GW["API Gateway<br/>Port 8080"]
    end
    
    subgraph Services["🖥️ Backend Services"]
        BE["Backend<br/>Port 8000"]
        SEC["Security API<br/>Port 8090"]
    end
    
    subgraph Data["🗄️ Data Layer"]
        REDIS["Redis<br/>Port 6379"]
        DB["PostgreSQL<br/>Port 5432"]
    end
    
    WEB --> GW
    APP --> GW
    GW --> BE
    GW --> SEC
    BE --> DB
    SEC --> REDIS
    SEC --> DB
    
    style GW fill:#95a5a6,stroke:#2c3e50,color:#fff,stroke-width:2px
    style BE fill:#3498db,stroke:#2c3e50,color:#fff
    style SEC fill:#e74c3c,stroke:#2c3e50,color:#fff
    style DB fill:#f39c12,stroke:#2c3e50,color:#fff
    style REDIS fill:#27ae60,stroke:#2c3e50,color:#fff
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