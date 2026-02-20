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