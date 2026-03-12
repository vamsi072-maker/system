# 13 — Docker & Containerization

> "It works on my machine" → Docker makes it work everywhere.

---

## 🧠 What is a Container?

```
Without Docker:
  Dev machine: Python 3.9, Ubuntu 22.04
  Staging:     Python 3.11, CentOS 7
  Production:  Python 3.8, Amazon Linux
  → Different behavior everywhere. Bugs only in prod.

With Docker:
  Container packages: code + runtime + dependencies + OS libraries
  Same container runs IDENTICALLY on dev, staging, and production.
```

---

## 1. Dockerfile — Production-Grade

```dockerfile
# Dockerfile for FastAPI application

# ── Stage 1: Builder ──────────────────────────────
FROM python:3.11-slim AS builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ── Stage 2: Production ───────────────────────────
FROM python:3.11-slim AS production

# Security: don't run as root
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Install only runtime dependencies (no build tools)
RUN apt-get update && apt-get install -y \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy Python packages from builder
COPY --from=builder /root/.local /root/.local

# Copy application code
COPY --chown=appuser:appuser . .

# Switch to non-root user
USER appuser

# Make PATH include local packages
ENV PATH=/root/.local/bin:$PATH

# Health check (Docker monitors this)
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

# Run with gunicorn in production
CMD ["gunicorn", "main:app", \
     "--workers", "4", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--bind", "0.0.0.0:8000", \
     "--access-logfile", "-", \
     "--error-logfile", "-", \
     "--timeout", "60"]
```

```
# requirements.txt
fastapi==0.109.0
uvicorn[standard]==0.27.0
gunicorn==21.2.0
asyncpg==0.29.0
redis[asyncio]==5.0.1
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
httpx==0.26.0
pydantic[email]==2.5.3
```

---

## 2. Docker Commands — The Daily Workflow

```bash
# Build image
docker build -t myapp:latest .
docker build -t myapp:v1.2.0 --target production .

# Run container
docker run -d \
  --name myapp \
  -p 8000:8000 \
  -e DATABASE_URL=postgresql://... \
  -e REDIS_URL=redis://... \
  --restart unless-stopped \
  myapp:latest

# Inspect & debug
docker logs myapp --tail 100 -f      # Follow logs
docker exec -it myapp bash           # Shell inside container
docker stats myapp                   # CPU/memory usage
docker inspect myapp                 # Full container config

# Cleanup
docker stop myapp && docker rm myapp
docker image prune -f                # Remove unused images
```

---

## 3. Docker Compose — Full Stack Locally

```yaml
# docker-compose.yml

version: '3.9'

services:
  api:
    build:
      context: .
      target: production
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/myapp
      REDIS_URL: redis://redis:6379
      SECRET_KEY: dev-secret-key-change-in-production
      DEBUG: "false"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - backend

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - api
    networks:
      - backend

  # Development only: database admin UI
  pgadmin:
    image: dpage/pgadmin4
    profiles: ["dev"]  # Only starts with: docker-compose --profile dev up
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "5050:80"
    networks:
      - backend

volumes:
  postgres_data:
  redis_data:

networks:
  backend:
    driver: bridge
```

```bash
# Common commands
docker-compose up -d                    # Start all services
docker-compose up -d --build            # Rebuild and start
docker-compose logs api -f              # Follow API logs
docker-compose exec api bash            # Shell into API container
docker-compose down                     # Stop all
docker-compose down -v                  # Stop and delete volumes
docker-compose --profile dev up -d      # Include dev-only services
```

---

## 4. Nginx Configuration

```nginx
# nginx/nginx.conf

worker_processes auto;

events {
    worker_connections 1024;
}

http {
    # Rate limiting zone
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    
    upstream api_servers {
        least_conn;
        server api:8000;
        # Add more for horizontal scaling:
        # server api2:8000;
        # server api3:8000;
        keepalive 32;
    }
    
    server {
        listen 80;
        server_name api.example.com;
        return 301 https://$host$request_uri;
    }
    
    server {
        listen 443 ssl http2;
        server_name api.example.com;
        
        ssl_certificate /etc/nginx/certs/fullchain.pem;
        ssl_certificate_key /etc/nginx/certs/privkey.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        
        # Security headers
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Strict-Transport-Security "max-age=31536000";
        
        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;
            
            proxy_pass http://api_servers;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header Connection "";
            
            # Timeouts
            proxy_connect_timeout 10s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }
        
        location /health {
            proxy_pass http://api_servers/health;
            access_log off;
        }
    }
}
```

---

## 📝 Docker Best Practices

```
✅ Use multi-stage builds (smaller images)
✅ Don't run as root (create appuser)
✅ Use .dockerignore (exclude .git, __pycache__, .env)
✅ Pin exact versions (python:3.11.7-slim not python:latest)
✅ HEALTHCHECK on every service
✅ One process per container
✅ Use volumes for persistent data
✅ Environment variables for configuration (never hardcode)
✅ Use --restart unless-stopped in production
```

```bash
# .dockerignore
.git
.gitignore
__pycache__
*.pyc
*.pyo
.env
*.env
.venv
venv/
tests/
docs/
*.md
.pytest_cache
```

**Next:** [14 - Cloud Deployment →](../14_cloud_deployment/README.md)
