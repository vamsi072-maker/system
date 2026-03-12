# Project 5: Production-Grade Scalable REST API

> A fully featured backend API with auth, caching, rate limiting, pagination, and deployment configuration.

---

## Architecture

```
[Client] → [Nginx + Rate Limit] → [FastAPI] → [PostgreSQL Primary]
                                       ↓                ↓
                                   [Redis]     [PostgreSQL Replica]
                                       ↓
                                [Background Workers]
```

---

## Complete Application Code

### `app/main.py`

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager
from app.database import database
from app.cache import cache
from app.routers import users, posts, auth

@asynccontextmanager
async def lifespan(app: FastAPI):
    await database.connect()
    await cache.connect()
    yield
    await database.disconnect()
    await cache.disconnect()

app = FastAPI(
    title="Scalable Backend API",
    version="1.0.0",
    lifespan=lifespan
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth.router, prefix="/api/v1/auth", tags=["auth"])
app.include_router(users.router, prefix="/api/v1/users", tags=["users"])
app.include_router(posts.router, prefix="/api/v1/posts", tags=["posts"])

@app.get("/health")
async def health():
    return {"status": "healthy", "version": "1.0.0"}
```

### `app/models.py`

```python
# Database schema
SCHEMA = """
CREATE TABLE IF NOT EXISTS users (
    id            BIGSERIAL PRIMARY KEY,
    username      VARCHAR(50) UNIQUE NOT NULL,
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role          VARCHAR(20) DEFAULT 'user',
    is_active     BOOLEAN DEFAULT TRUE,
    bio           TEXT,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    deleted_at    TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS posts (
    id           BIGSERIAL PRIMARY KEY,
    author_id    BIGINT NOT NULL REFERENCES users(id),
    title        VARCHAR(255) NOT NULL,
    slug         VARCHAR(300) UNIQUE NOT NULL,
    content      TEXT,
    status       VARCHAR(20) DEFAULT 'draft',
    tags         TEXT[],
    view_count   INTEGER DEFAULT 0,
    like_count   INTEGER DEFAULT 0,
    published_at TIMESTAMPTZ,
    created_at   TIMESTAMPTZ DEFAULT NOW(),
    updated_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS post_likes (
    user_id  BIGINT REFERENCES users(id),
    post_id  BIGINT REFERENCES posts(id),
    liked_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id, post_id)
);

CREATE INDEX IF NOT EXISTS idx_users_email    ON users(email) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_posts_author   ON posts(author_id);
CREATE INDEX IF NOT EXISTS idx_posts_status   ON posts(status, published_at DESC);
CREATE INDEX IF NOT EXISTS idx_posts_slug     ON posts(slug);
CREATE INDEX IF NOT EXISTS idx_posts_tags     ON posts USING GIN(tags);
"""
```

### `app/routers/auth.py`

```python
from fastapi import APIRouter, HTTPException, Depends
from pydantic import BaseModel, EmailStr
from app.services.auth_service import AuthService
from app.dependencies import get_auth_service

router = APIRouter()

class LoginRequest(BaseModel):
    email: EmailStr
    password: str

class RegisterRequest(BaseModel):
    username: str
    email: EmailStr
    password: str

@router.post("/register", status_code=201)
async def register(
    data: RegisterRequest,
    auth_service: AuthService = Depends(get_auth_service)
):
    return await auth_service.register(data.username, data.email, data.password)

@router.post("/login")
async def login(
    data: LoginRequest,
    auth_service: AuthService = Depends(get_auth_service)
):
    return await auth_service.login(data.email, data.password)

@router.post("/refresh")
async def refresh(
    refresh_token: str,
    auth_service: AuthService = Depends(get_auth_service)
):
    return await auth_service.refresh(refresh_token)

@router.post("/logout")
async def logout(
    refresh_token: str,
    auth_service: AuthService = Depends(get_auth_service)
):
    await auth_service.logout(refresh_token)
    return {"message": "Logged out"}
```

### `app/routers/posts.py`

```python
from fastapi import APIRouter, Depends, Query, HTTPException
from pydantic import BaseModel
from typing import Optional, List
from app.dependencies import get_current_user, get_posts_service
from app.services.posts_service import PostsService

router = APIRouter()

class CreatePostRequest(BaseModel):
    title: str
    content: str
    tags: List[str] = []
    status: str = "draft"

class UpdatePostRequest(BaseModel):
    title: Optional[str] = None
    content: Optional[str] = None
    tags: Optional[List[str]] = None
    status: Optional[str] = None

@router.get("/")
async def list_posts(
    page: int = Query(1, ge=1),
    limit: int = Query(10, ge=1, le=100),
    tag: Optional[str] = None,
    author_id: Optional[int] = None,
    posts_service: PostsService = Depends(get_posts_service)
):
    return await posts_service.list_posts(page, limit, tag, author_id)

@router.post("/", status_code=201)
async def create_post(
    data: CreatePostRequest,
    current_user: dict = Depends(get_current_user),
    posts_service: PostsService = Depends(get_posts_service)
):
    return await posts_service.create(
        author_id=current_user["id"],
        title=data.title,
        content=data.content,
        tags=data.tags,
        status=data.status
    )

@router.get("/{slug}")
async def get_post(
    slug: str,
    posts_service: PostsService = Depends(get_posts_service)
):
    post = await posts_service.get_by_slug(slug)
    if not post:
        raise HTTPException(404, "Post not found")
    return post

@router.put("/{post_id}")
async def update_post(
    post_id: int,
    data: UpdatePostRequest,
    current_user: dict = Depends(get_current_user),
    posts_service: PostsService = Depends(get_posts_service)
):
    return await posts_service.update(post_id, current_user["id"], data.dict(exclude_none=True))

@router.delete("/{post_id}", status_code=204)
async def delete_post(
    post_id: int,
    current_user: dict = Depends(get_current_user),
    posts_service: PostsService = Depends(get_posts_service)
):
    await posts_service.delete(post_id, current_user["id"])

@router.post("/{post_id}/like")
async def like_post(
    post_id: int,
    current_user: dict = Depends(get_current_user),
    posts_service: PostsService = Depends(get_posts_service)
):
    return await posts_service.toggle_like(post_id, current_user["id"])
```

---

## Running the Full Application

```bash
# Clone and setup
git clone https://github.com/vamsi072-maker/backend-engineering-python
cd projects/scalable_api

# Start all services
docker-compose up -d

# Apply DB schema
docker-compose exec api python -m app.scripts.migrate

# Test
curl http://localhost:8000/health

# Register user
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "vamsi", "email": "vamsi@example.com", "password": "secret123"}'

# Login
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "vamsi@example.com", "password": "secret123"}'

# Create post (use token from login)
curl -X POST http://localhost:8000/api/v1/posts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "My First Post", "content": "Hello World!", "tags": ["python", "backend"]}'
```
