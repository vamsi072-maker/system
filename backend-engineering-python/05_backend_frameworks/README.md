# 05 — Backend Frameworks: Flask, FastAPI & Django

> Three frameworks, three philosophies. Learn all three — use the right one for each job.

---

## 🧠 Framework Comparison

| Feature | Flask | FastAPI | Django |
|---------|-------|---------|--------|
| Philosophy | Micro, flexible | Fast, type-safe | Batteries-included |
| Best for | Small APIs, prototyping | High-performance APIs | Full-stack web apps |
| Async support | Limited | Native | Django 3.1+ |
| Auto docs | No | Yes (Swagger) | No |
| ORM | None built-in | None built-in | Django ORM |
| Learning curve | Low | Low-Medium | High |
| Used by | Pinterest, LinkedIn | Uber, Microsoft | Instagram, Spotify |

---

## 1. Flask — The Minimalist

### Mental Model
Flask is like a blank canvas. You get routing and basic request handling. Everything else (auth, ORM, validation) — you add yourself.

```python
# Install: pip install flask flask-sqlalchemy

from flask import Flask, request, jsonify, g
from functools import wraps
import time

app = Flask(__name__)

# ─────────────────────────────────────────
# Middleware Pattern in Flask
# ─────────────────────────────────────────

@app.before_request
def start_timer():
    """Runs before EVERY request."""
    g.start_time = time.time()

@app.after_request
def log_request(response):
    """Runs after EVERY request."""
    elapsed = (time.time() - g.start_time) * 1000
    print(f"[{request.method}] {request.path} → {response.status_code} ({elapsed:.2f}ms)")
    return response

# ─────────────────────────────────────────
# Auth Decorator — Custom Middleware
# ─────────────────────────────────────────

def require_auth(f):
    """Protect routes with authentication."""
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get("Authorization", "").replace("Bearer ", "")
        if not token or token != "valid-token":
            return jsonify({"error": "Unauthorized"}), 401
        g.user_id = 1  # In real app: decode JWT
        return f(*args, **kwargs)
    return decorated

# ─────────────────────────────────────────
# Routes
# ─────────────────────────────────────────

@app.route("/health")
def health():
    return jsonify({"status": "healthy", "version": "1.0.0"})

@app.route("/api/users", methods=["GET"])
@require_auth
def get_users():
    page = request.args.get("page", 1, type=int)
    limit = request.args.get("limit", 10, type=int)
    
    # In real app: query database
    users = [{"id": i, "name": f"User {i}"} for i in range(1, 6)]
    
    return jsonify({
        "data": users,
        "page": page,
        "limit": limit,
        "total": len(users)
    })

@app.route("/api/users/<int:user_id>", methods=["GET"])
@require_auth
def get_user(user_id: int):
    if user_id > 100:
        return jsonify({"error": "User not found"}), 404
    return jsonify({"id": user_id, "name": f"User {user_id}"})

@app.route("/api/users", methods=["POST"])
@require_auth
def create_user():
    data = request.get_json()
    
    if not data or "username" not in data:
        return jsonify({"error": "Username is required"}), 400
    
    # In real app: validate, save to DB
    new_user = {
        "id": 999,
        "username": data["username"],
        "email": data.get("email", ""),
        "created": True
    }
    return jsonify(new_user), 201

# ─────────────────────────────────────────
# Error Handlers
# ─────────────────────────────────────────

@app.errorhandler(404)
def not_found(e):
    return jsonify({"error": "Endpoint not found"}), 404

@app.errorhandler(500)
def server_error(e):
    return jsonify({"error": "Internal server error"}), 500

if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

---

## 2. FastAPI — The Modern Standard

### Why FastAPI Dominates in 2024

- **Automatic input validation** via Pydantic
- **Auto-generated Swagger UI** at `/docs`
- **Native async/await** support
- **3x faster than Flask** in async scenarios
- **Type hints everywhere** = better IDE support

```python
# Install: pip install fastapi uvicorn pydantic[email]

from fastapi import FastAPI, HTTPException, Depends, Query, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel, EmailStr, Field
from typing import Optional, List
import time

app = FastAPI(
    title="My Backend API",
    description="Production-ready FastAPI application",
    version="1.0.0",
    docs_url="/docs",       # Swagger UI
    redoc_url="/redoc"      # ReDoc UI
)

# ─────────────────────────────────────────
# CORS — Allow frontend to call the API
# ─────────────────────────────────────────
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],  # In prod: specific origins
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# ─────────────────────────────────────────
# Pydantic Models — Request/Response Schemas
# ─────────────────────────────────────────

class UserCreate(BaseModel):
    username: str = Field(..., min_length=3, max_length=50, description="Unique username")
    email: EmailStr
    password: str = Field(..., min_length=8)
    role: str = Field(default="user", pattern="^(user|admin|moderator)$")

class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    role: str
    is_active: bool
    
    class Config:
        from_attributes = True  # Enable ORM mode

class PaginatedUsers(BaseModel):
    data: List[UserResponse]
    total: int
    page: int
    limit: int

# ─────────────────────────────────────────
# Dependency Injection — The FastAPI Way
# ─────────────────────────────────────────

security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security)
) -> dict:
    """Dependency: validates JWT token, returns current user."""
    token = credentials.credentials
    if token != "valid-jwt-token":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication token",
            headers={"WWW-Authenticate": "Bearer"}
        )
    return {"id": 1, "username": "vamsi", "role": "admin"}

async def require_admin(
    current_user: dict = Depends(get_current_user)
) -> dict:
    """Dependency: ensures user is admin."""
    if current_user["role"] != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin access required"
        )
    return current_user

# ─────────────────────────────────────────
# Routes
# ─────────────────────────────────────────

@app.get("/health")
async def health_check():
    return {"status": "healthy", "timestamp": time.time()}

@app.get("/api/v1/users", response_model=PaginatedUsers)
async def list_users(
    page: int = Query(default=1, ge=1, description="Page number"),
    limit: int = Query(default=10, ge=1, le=100),
    role: Optional[str] = Query(default=None),
    current_user: dict = Depends(get_current_user)
):
    """Get paginated list of users."""
    # In real app: query DB with filters
    mock_users = [
        {"id": i, "username": f"user_{i}", "email": f"user{i}@example.com",
         "role": "user", "is_active": True}
        for i in range(1, 6)
    ]
    
    if role:
        mock_users = [u for u in mock_users if u["role"] == role]
    
    return {
        "data": mock_users,
        "total": len(mock_users),
        "page": page,
        "limit": limit
    }

@app.post("/api/v1/users", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    user_data: UserCreate,
    admin: dict = Depends(require_admin)
):
    """Create a new user. Admin only."""
    # Pydantic already validated: username length, email format, password length, role
    # In real app: check email uniqueness, hash password, insert to DB
    
    new_user = {
        "id": 999,
        "username": user_data.username,
        "email": user_data.email,
        "role": user_data.role,
        "is_active": True
    }
    return new_user

@app.get("/api/v1/users/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: int,
    current_user: dict = Depends(get_current_user)
):
    if user_id > 1000:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User {user_id} not found"
        )
    return {
        "id": user_id,
        "username": f"user_{user_id}",
        "email": f"user{user_id}@example.com",
        "role": "user",
        "is_active": True
    }

# ─────────────────────────────────────────
# Background Tasks
# ─────────────────────────────────────────

from fastapi import BackgroundTasks

async def send_welcome_email(email: str, username: str):
    """Runs after the response is already sent to the client."""
    print(f"Sending welcome email to {email}...")
    # await email_service.send(...)

@app.post("/api/v1/register")
async def register(user_data: UserCreate, background_tasks: BackgroundTasks):
    # Create user synchronously
    user = {"id": 1, "username": user_data.username}
    
    # Send email in background — doesn't delay the response
    background_tasks.add_task(
        send_welcome_email,
        email=user_data.email,
        username=user_data.username
    )
    
    return {"message": "User registered successfully", "user": user}

# Run: uvicorn main:app --reload --port 8000
```

---

## 3. Django — The Full Stack Framework

### Mental Model
Django follows **"convention over configuration"**. It gives you everything: ORM, admin panel, auth system, templating engine — ready to go.

```python
# File structure:
# myproject/
#   manage.py
#   myproject/settings.py
#   users/
#     models.py
#     views.py
#     serializers.py
#     urls.py

# ─── users/models.py ───────────────────────
from django.db import models
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    """Custom user model — always extend AbstractUser, never use default."""
    
    class Role(models.TextChoices):
        USER = "user", "User"
        ADMIN = "admin", "Admin"
        MODERATOR = "mod", "Moderator"
    
    role = models.CharField(max_length=20, choices=Role.choices, default=Role.USER)
    bio = models.TextField(blank=True)
    avatar_url = models.URLField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        db_table = "users"
        ordering = ["-created_at"]
    
    def __str__(self):
        return f"{self.username} ({self.role})"


# ─── users/serializers.py ──────────────────
# pip install djangorestframework
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, min_length=8)
    
    class Meta:
        model = User
        fields = ["id", "username", "email", "role", "bio", "created_at", "password"]
        read_only_fields = ["id", "created_at"]
    
    def create(self, validated_data):
        password = validated_data.pop("password")
        user = User(**validated_data)
        user.set_password(password)  # Hashes the password
        user.save()
        return user


# ─── users/views.py ────────────────────────
from rest_framework import viewsets, permissions, filters, status
from rest_framework.decorators import action
from rest_framework.response import Response
from django_filters.rest_framework import DjangoFilterBackend

class UserViewSet(viewsets.ModelViewSet):
    """
    ViewSet provides: list, create, retrieve, update, destroy
    All in one class — no need to write 5 separate views.
    """
    serializer_class = UserSerializer
    permission_classes = [permissions.IsAuthenticated]
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ["role", "is_active"]
    search_fields = ["username", "email"]
    ordering_fields = ["created_at", "username"]
    ordering = ["-created_at"]
    
    def get_queryset(self):
        if self.request.user.role == "admin":
            return User.objects.all()
        return User.objects.filter(is_active=True)
    
    def get_permissions(self):
        if self.action == "create":
            return [permissions.AllowAny()]
        if self.action in ["destroy", "update"]:
            return [permissions.IsAdminUser()]
        return [permissions.IsAuthenticated()]
    
    @action(detail=False, methods=["GET"])
    def me(self, request):
        """GET /api/users/me/ — get current user's profile."""
        serializer = self.get_serializer(request.user)
        return Response(serializer.data)
    
    @action(detail=True, methods=["POST"])
    def deactivate(self, request, pk=None):
        """POST /api/users/{id}/deactivate/"""
        user = self.get_object()
        user.is_active = False
        user.save()
        return Response({"status": "deactivated"})


# ─── users/urls.py ─────────────────────────
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register("users", UserViewSet, basename="user")
urlpatterns = router.urls
# This auto-generates:
# GET    /api/users/
# POST   /api/users/
# GET    /api/users/{id}/
# PUT    /api/users/{id}/
# PATCH  /api/users/{id}/
# DELETE /api/users/{id}/
# GET    /api/users/me/
# POST   /api/users/{id}/deactivate/
```

---

## 🏗️ Architecture: When to Use What

```
Small REST API / Prototype
    → Flask (simple, fast to build)

High-Performance Async API
    → FastAPI (auto-validation, async, auto-docs)

Full Web Application (auth + admin + ORM needed)
    → Django (everything built-in)

Microservice with heavy data processing
    → FastAPI (lightweight, fast)

Enterprise application with complex data models
    → Django (powerful ORM, migrations)
```

**Next:** [06 - Databases →](../06_databases/README.md)
