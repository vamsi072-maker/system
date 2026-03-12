# 12 — Microservices Architecture

> Microservices are not the answer to every problem. But when you need them, knowing how to build them is priceless.

---

## 🧠 Monolith vs Microservices

```
Monolith:
  + Simple to develop and deploy
  + Easy to test
  + No network overhead between components
  - Hard to scale individual parts
  - One bug can crash everything
  - Teams block each other

Microservices:
  + Each service scales independently
  + Teams are autonomous
  + Tech stack freedom per service
  - Network complexity (latency, failures)
  - Distributed tracing needed
  - Operational overhead (many services to deploy)
  
Rule of thumb: Start monolith. Extract services when:
  1. A specific component has different scaling needs
  2. Teams are blocking each other
  3. Different deployment frequencies are needed
```

---

## 1. Service Design Principles

```python
"""
GOOD microservice design:

1. Single Responsibility: UserService manages users only
2. Own its data: Each service has its own database
3. Communicate via APIs or events (NOT shared DB!)
4. Be independently deployable
5. Be small enough for one team to own

Services for a social platform:
  - user-service       → Users, profiles, auth
  - post-service       → Posts, comments, likes
  - feed-service       → User timelines
  - notification-svc   → Emails, push notifications
  - media-service      → Image/video upload and processing
  - search-service     → Full-text search (Elasticsearch)
"""
```

---

## 2. API Gateway Pattern

```python
# The gateway is the single entry point. Routes requests to services.

from fastapi import FastAPI, HTTPException, Request
import httpx

class APIGateway:
    """
    The API Gateway:
    - Single entry point for all clients
    - Handles auth, rate limiting, SSL termination
    - Routes requests to appropriate microservices
    - Aggregates responses from multiple services
    """
    
    SERVICES = {
        "users": "http://user-service:8001",
        "posts": "http://post-service:8002",
        "feed": "http://feed-service:8003",
        "notifications": "http://notification-service:8004",
    }
    
    def __init__(self):
        self.client = httpx.AsyncClient(timeout=10.0)
    
    async def proxy_request(
        self,
        service: str,
        path: str,
        method: str,
        headers: dict,
        body: bytes = None
    ) -> dict:
        """Forward request to the appropriate service."""
        if service not in self.SERVICES:
            raise HTTPException(404, f"Service '{service}' not found")
        
        url = f"{self.SERVICES[service]}{path}"
        
        response = await self.client.request(
            method=method,
            url=url,
            headers=headers,
            content=body
        )
        
        return {
            "status_code": response.status_code,
            "body": response.json()
        }
    
    async def get_user_profile_page(self, user_id: int, token: str) -> dict:
        """
        API Aggregation — one client call, multiple service calls.
        Reduces client round trips.
        """
        import asyncio
        
        auth_headers = {"Authorization": f"Bearer {token}"}
        
        # Call multiple services in PARALLEL
        user_task = self.proxy_request("users", f"/users/{user_id}", "GET", auth_headers)
        posts_task = self.proxy_request("posts", f"/users/{user_id}/posts?limit=5", "GET", auth_headers)
        
        user_data, posts_data = await asyncio.gather(user_task, posts_task)
        
        # Aggregate into single response
        return {
            "user": user_data["body"],
            "recent_posts": posts_data["body"],
        }
```

---

## 3. Service-to-Service Communication

```python
# Inter-service calls: use a client with circuit breakers and retries

class ServiceClient:
    """Base client for calling other microservices."""
    
    def __init__(self, base_url: str, service_name: str):
        self.base_url = base_url
        self.service_name = service_name
        self.circuit = CircuitBreaker(service_name)
        self.client = httpx.AsyncClient(
            base_url=base_url,
            timeout=5.0,
            headers={"X-Service-Name": "my-service"}
        )
    
    async def get(self, path: str, **kwargs) -> dict:
        return await self.circuit.call(
            self._request, "GET", path, **kwargs
        )
    
    async def post(self, path: str, json: dict) -> dict:
        return await self.circuit.call(
            self._request, "POST", path, json=json
        )
    
    async def _request(self, method: str, path: str, **kwargs) -> dict:
        response = await self.client.request(method, path, **kwargs)
        response.raise_for_status()
        return response.json()

class UserServiceClient(ServiceClient):
    def __init__(self):
        super().__init__("http://user-service:8001", "user-service")
    
    async def get_user(self, user_id: int) -> dict:
        return await self.get(f"/internal/users/{user_id}")
    
    async def verify_token(self, token: str) -> dict:
        return await self.post("/internal/auth/verify", {"token": token})
```

---

## 4. Service Discovery

```python
"""
Service Discovery: How do services find each other?

Static: Hardcode URLs (env vars) — simple but manual
  USER_SERVICE_URL=http://user-service:8001

DNS-based: Kubernetes creates DNS for each service automatically
  http://user-service.default.svc.cluster.local

Dynamic (Consul): Services register on startup, deregister on shutdown
  → Load balancer queries Consul for healthy instances
"""

class ServiceRegistry:
    """Simplified version of Consul/etcd service registry."""
    
    def __init__(self):
        self._services: dict = {}  # name → [{"host": ..., "port": ..., "health": ...}]
    
    def register(self, name: str, host: str, port: int):
        if name not in self._services:
            self._services[name] = []
        self._services[name].append({
            "host": host,
            "port": port,
            "healthy": True,
            "registered_at": time.time()
        })
        print(f"Registered {name} at {host}:{port}")
    
    def deregister(self, name: str, host: str, port: int):
        if name in self._services:
            self._services[name] = [
                s for s in self._services[name]
                if not (s["host"] == host and s["port"] == port)
            ]
    
    def get_healthy_instances(self, name: str) -> list:
        return [s for s in self._services.get(name, []) if s["healthy"]]
    
    def get_instance(self, name: str) -> dict | None:
        """Round-robin selection."""
        instances = self.get_healthy_instances(name)
        if not instances:
            return None
        return random.choice(instances)
```

---

## 5. Docker Compose for Local Microservices

```yaml
# docker-compose.yml — run all services locally

version: '3.9'
services:
  api-gateway:
    build: ./api-gateway
    ports:
      - "8000:8000"
    depends_on: [user-service, post-service]
    environment:
      USER_SERVICE_URL: http://user-service:8001
      POST_SERVICE_URL: http://post-service:8002

  user-service:
    build: ./user-service
    ports:
      - "8001:8001"
    environment:
      DATABASE_URL: postgresql://postgres:password@user-db:5432/users
      REDIS_URL: redis://redis:6379
    depends_on: [user-db, redis]

  post-service:
    build: ./post-service
    ports:
      - "8002:8002"
    environment:
      DATABASE_URL: postgresql://postgres:password@post-db:5432/posts
    depends_on: [post-db]

  user-db:
    image: postgres:15
    environment:
      POSTGRES_DB: users
      POSTGRES_PASSWORD: password
    volumes:
      - user-db-data:/var/lib/postgresql/data

  post-db:
    image: postgres:15
    environment:
      POSTGRES_DB: posts
      POSTGRES_PASSWORD: password

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes

  kafka:
    image: confluentinc/cp-kafka:latest
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    depends_on: [zookeeper]

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

volumes:
  user-db-data:
  post-db-data:
```

**Next:** [13 - Docker →](../13_docker/README.md)
