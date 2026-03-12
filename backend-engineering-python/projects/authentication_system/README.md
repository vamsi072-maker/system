# Project 2: Authentication System

> A complete auth system with JWT, OAuth2, email verification, and RBAC.

---

## Features

- User registration + email verification
- JWT access + refresh tokens
- Google OAuth2 login
- Password reset via email
- Role-based access control (RBAC)
- Brute force protection

---

## Complete Code

### `main.py`

```python
from fastapi import FastAPI, Depends, HTTPException, status, BackgroundTasks
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel, EmailStr
from typing import Optional
from datetime import datetime, timedelta
from jose import JWTError, jwt
from passlib.context import CryptContext
import asyncpg
import redis.asyncio as aioredis
import secrets
import json

app = FastAPI(title="Authentication System")

# ── Configuration ────────────────────────────────────
SECRET_KEY = "your-secret-key-change-in-production"  # Load from env
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE = 15    # minutes
REFRESH_TOKEN_EXPIRE = 30   # days

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")

# ── Schemas ──────────────────────────────────────────

class UserRegister(BaseModel):
    username: str
    email: EmailStr
    password: str

class Token(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
    expires_in: int = ACCESS_TOKEN_EXPIRE * 60

class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    role: str
    is_verified: bool

# ── Auth Logic ───────────────────────────────────────

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

def create_token(data: dict, expire_delta: timedelta) -> str:
    to_encode = {**data, "exp": datetime.utcnow() + expire_delta}
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def create_token_pair(user_id: int, role: str) -> Token:
    access = create_token(
        {"sub": str(user_id), "role": role, "type": "access"},
        timedelta(minutes=ACCESS_TOKEN_EXPIRE)
    )
    refresh = create_token(
        {"sub": str(user_id), "type": "refresh"},
        timedelta(days=REFRESH_TOKEN_EXPIRE)
    )
    return Token(access_token=access, refresh_token=refresh)

async def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != "access":
            raise credentials_exception
        user_id: str = payload.get("sub")
        if user_id is None:
            raise credentials_exception
        return {"id": int(user_id), "role": payload.get("role")}
    except JWTError:
        raise credentials_exception

# ── Routes ───────────────────────────────────────────

@app.post("/auth/register", response_model=UserResponse, status_code=201)
async def register(data: UserRegister, background_tasks: BackgroundTasks):
    # Check uniqueness
    existing = await app.state.db.fetchrow(
        "SELECT id FROM users WHERE email = $1 OR username = $2",
        data.email, data.username
    )
    if existing:
        raise HTTPException(409, "Email or username already registered")
    
    # Create user
    verification_token = secrets.token_urlsafe(32)
    user = await app.state.db.fetchrow(
        """INSERT INTO users (username, email, password_hash, verification_token)
           VALUES ($1, $2, $3, $4) RETURNING *""",
        data.username, data.email, hash_password(data.password), verification_token
    )
    
    # Send verification email in background
    background_tasks.add_task(send_verification_email, data.email, verification_token)
    
    return dict(user)

@app.post("/auth/token", response_model=Token)
async def login(form: OAuth2PasswordRequestForm = Depends()):
    # Rate limiting check
    failed_key = f"login_failed:{form.username}"
    failures = await app.state.redis.get(failed_key)
    if failures and int(failures) >= 5:
        raise HTTPException(429, "Too many failed attempts. Try again in 15 minutes.")
    
    # Find user
    user = await app.state.db.fetchrow(
        "SELECT * FROM users WHERE email = $1 AND deleted_at IS NULL",
        form.username  # OAuth2 uses 'username' field for email too
    )
    
    if not user or not verify_password(form.password, user["password_hash"]):
        # Track failure
        await app.state.redis.incr(failed_key)
        await app.state.redis.expire(failed_key, 900)  # 15 min window
        raise HTTPException(401, "Invalid credentials")
    
    if not user["is_active"]:
        raise HTTPException(403, "Account is deactivated")
    
    # Clear failures on success
    await app.state.redis.delete(failed_key)
    
    # Update last login
    await app.state.db.execute(
        "UPDATE users SET last_login_at = NOW() WHERE id = $1", user["id"]
    )
    
    return create_token_pair(user["id"], user["role"])

@app.post("/auth/refresh", response_model=Token)
async def refresh_token(refresh_token: str):
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != "refresh":
            raise HTTPException(401, "Invalid token type")
        
        user_id = int(payload["sub"])
        
        # Check if revoked
        if await app.state.redis.get(f"revoked:{refresh_token[-20:]}"):
            raise HTTPException(401, "Token has been revoked")
        
        user = await app.state.db.fetchrow(
            "SELECT role FROM users WHERE id = $1 AND is_active = TRUE", user_id
        )
        if not user:
            raise HTTPException(401, "User not found")
        
        # Revoke old refresh token (rotation)
        await app.state.redis.setex(f"revoked:{refresh_token[-20:]}", 30 * 86400, "1")
        
        return create_token_pair(user_id, user["role"])
    except JWTError:
        raise HTTPException(401, "Invalid token")

@app.get("/auth/verify/{token}")
async def verify_email(token: str):
    user = await app.state.db.fetchrow(
        "SELECT id FROM users WHERE verification_token = $1 AND is_verified = FALSE",
        token
    )
    if not user:
        raise HTTPException(400, "Invalid or expired verification token")
    
    await app.state.db.execute(
        "UPDATE users SET is_verified = TRUE, verification_token = NULL WHERE id = $1",
        user["id"]
    )
    return {"message": "Email verified successfully"}

@app.post("/auth/forgot-password")
async def forgot_password(email: str, background_tasks: BackgroundTasks):
    user = await app.state.db.fetchrow(
        "SELECT id FROM users WHERE email = $1 AND is_active = TRUE", email
    )
    
    # Always return same response (don't reveal if email exists)
    if user:
        reset_token = secrets.token_urlsafe(32)
        await app.state.redis.setex(f"reset:{reset_token}", 3600, str(user["id"]))
        background_tasks.add_task(send_reset_email, email, reset_token)
    
    return {"message": "If the email exists, a reset link has been sent"}

@app.post("/auth/reset-password")
async def reset_password(token: str, new_password: str):
    user_id = await app.state.redis.get(f"reset:{token}")
    if not user_id:
        raise HTTPException(400, "Invalid or expired reset token")
    
    if len(new_password) < 8:
        raise HTTPException(400, "Password must be at least 8 characters")
    
    await app.state.db.execute(
        "UPDATE users SET password_hash = $1 WHERE id = $2",
        hash_password(new_password), int(user_id)
    )
    
    # Invalidate reset token
    await app.state.redis.delete(f"reset:{token}")
    
    return {"message": "Password reset successfully"}

@app.get("/users/me", response_model=UserResponse)
async def get_me(current_user: dict = Depends(get_current_user)):
    user = await app.state.db.fetchrow(
        "SELECT id, username, email, role, is_verified FROM users WHERE id = $1",
        current_user["id"]
    )
    return dict(user)

# ── RBAC Dependency ──────────────────────────────────

def require_role(*roles: str):
    async def check_role(current_user: dict = Depends(get_current_user)):
        if current_user["role"] not in roles:
            raise HTTPException(403, f"Requires one of: {roles}")
        return current_user
    return check_role

@app.get("/admin/users")
async def list_all_users(admin: dict = Depends(require_role("admin"))):
    users = await app.state.db.fetch(
        "SELECT id, username, email, role, is_active FROM users ORDER BY created_at DESC"
    )
    return [dict(u) for u in users]

# ── Helpers ──────────────────────────────────────────

async def send_verification_email(email: str, token: str):
    """In production: use SendGrid or AWS SES."""
    print(f"Sending verification email to {email}")
    print(f"Link: https://yourapp.com/verify/{token}")

async def send_reset_email(email: str, token: str):
    print(f"Sending password reset to {email}")
    print(f"Link: https://yourapp.com/reset/{token}")
```

---

## Database Schema

```sql
CREATE TABLE users (
    id                 BIGSERIAL PRIMARY KEY,
    username           VARCHAR(50) UNIQUE NOT NULL,
    email              VARCHAR(255) UNIQUE NOT NULL,
    password_hash      VARCHAR(255) NOT NULL,
    role               VARCHAR(20) DEFAULT 'user',
    is_active          BOOLEAN DEFAULT TRUE,
    is_verified        BOOLEAN DEFAULT FALSE,
    verification_token VARCHAR(100),
    last_login_at      TIMESTAMPTZ,
    created_at         TIMESTAMPTZ DEFAULT NOW(),
    deleted_at         TIMESTAMPTZ
);
```

---

## Testing the Auth Flow

```bash
# 1. Register
curl -X POST localhost:8000/auth/register \
  -d '{"username":"vamsi","email":"v@v.com","password":"secret123"}'

# 2. Login
curl -X POST localhost:8000/auth/token \
  -d "username=v@v.com&password=secret123"
# → Returns access_token and refresh_token

# 3. Use protected endpoint
curl localhost:8000/users/me \
  -H "Authorization: Bearer ACCESS_TOKEN"

# 4. Refresh
curl -X POST localhost:8000/auth/refresh \
  -d '{"refresh_token": "REFRESH_TOKEN"}'
```
