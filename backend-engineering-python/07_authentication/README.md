# 07 — Authentication: Sessions, JWT & OAuth2

> Authentication is the front door of your application. Get it wrong and everything is compromised.

---

## 1. Sessions — The Classic Way

```python
# Sessions store state SERVER-SIDE. User gets a cookie with session ID.
# Good for: web apps, monoliths
# Bad for: microservices, mobile APIs (cookies are browser-centric)

import secrets
import time
from typing import Optional

class SessionManager:
    """
    How session-based auth works:
    1. User logs in → server creates session, stores in Redis
    2. Server sends session_id as cookie
    3. Every request: client sends cookie → server looks up session in Redis
    4. Session found → user is authenticated
    """
    
    def __init__(self, redis_client):
        self.redis = redis_client
        self.session_ttl = 3600  # 1 hour
    
    async def create_session(self, user_id: int, metadata: dict = {}) -> str:
        session_id = secrets.token_urlsafe(32)
        session_data = {
            "user_id": user_id,
            "created_at": time.time(),
            **metadata
        }
        await self.redis.setex(
            f"session:{session_id}",
            self.session_ttl,
            json.dumps(session_data)
        )
        return session_id
    
    async def get_session(self, session_id: str) -> Optional[dict]:
        data = await self.redis.get(f"session:{session_id}")
        if not data:
            return None
        # Refresh TTL on access (sliding expiration)
        await self.redis.expire(f"session:{session_id}", self.session_ttl)
        return json.loads(data)
    
    async def destroy_session(self, session_id: str):
        await self.redis.delete(f"session:{session_id}")
    
    async def destroy_all_sessions(self, user_id: int):
        """Force logout from all devices."""
        # In production: maintain a set of session IDs per user
        pass
```

---

## 2. JWT — JSON Web Tokens

### How JWT Works (The Mental Model)

```
User logs in → Server creates JWT → Server SIGNS it with secret key
Client stores JWT → Sends with every request in Authorization header
Server VERIFIES signature → Extracts user data → No DB lookup needed!

JWT = Header.Payload.Signature
   = base64({"alg":"HS256"}).base64({"user_id":1}).HMAC_SHA256(header+payload, secret)
```

```python
# pip install python-jose[cryptography] passlib[bcrypt]

from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
import secrets

# ─────────────────────────────────────────
# Password Hashing
# ─────────────────────────────────────────

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(plain: str) -> str:
    """bcrypt automatically salts — no need to manage salt manually."""
    return pwd_context.hash(plain)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# ─────────────────────────────────────────
# JWT Token Service
# ─────────────────────────────────────────

SECRET_KEY = secrets.token_hex(32)  # In prod: load from env, never hardcode
ALGORITHM = "HS256"

class TokenService:
    def __init__(self, secret: str, algorithm: str = "HS256"):
        self.secret = secret
        self.algorithm = algorithm
    
    def create_access_token(self, user_id: int, role: str, expires_in: int = 900) -> str:
        """
        Access token: short-lived (15 min), used for API calls.
        Contains user info to avoid DB lookup on every request.
        """
        payload = {
            "sub": str(user_id),     # Subject (user ID)
            "role": role,
            "type": "access",
            "iat": datetime.utcnow(),
            "exp": datetime.utcnow() + timedelta(seconds=expires_in),
            "jti": secrets.token_hex(8)  # JWT ID — for token revocation
        }
        return jwt.encode(payload, self.secret, algorithm=self.algorithm)
    
    def create_refresh_token(self, user_id: int, expires_days: int = 30) -> str:
        """
        Refresh token: long-lived (30 days), stored securely.
        Used ONLY to get new access tokens — not for API calls.
        """
        payload = {
            "sub": str(user_id),
            "type": "refresh",
            "iat": datetime.utcnow(),
            "exp": datetime.utcnow() + timedelta(days=expires_days),
            "jti": secrets.token_hex(16)
        }
        return jwt.encode(payload, self.secret, algorithm=self.algorithm)
    
    def verify_token(self, token: str, expected_type: str = "access") -> dict:
        """Verify and decode a JWT token."""
        try:
            payload = jwt.decode(token, self.secret, algorithms=[self.algorithm])
            
            if payload.get("type") != expected_type:
                raise ValueError(f"Expected {expected_type} token, got {payload.get('type')}")
            
            return {
                "user_id": int(payload["sub"]),
                "role": payload.get("role"),
                "jti": payload.get("jti")
            }
        
        except jwt.ExpiredSignatureError:
            raise ValueError("Token has expired")
        except JWTError as e:
            raise ValueError(f"Invalid token: {e}")

# ─────────────────────────────────────────
# Complete Auth Flow
# ─────────────────────────────────────────

token_service = TokenService(SECRET_KEY)

class AuthService:
    def __init__(self, user_repo, token_service: TokenService, redis):
        self.user_repo = user_repo
        self.tokens = token_service
        self.redis = redis
    
    async def login(self, email: str, password: str) -> dict:
        """Complete login flow."""
        # 1. Find user
        user = await self.user_repo.find_by_email(email)
        if not user:
            raise ValueError("Invalid credentials")
        
        # 2. Verify password
        if not verify_password(password, user["password_hash"]):
            # Rate limit failed attempts in production!
            raise ValueError("Invalid credentials")
        
        # 3. Check account status
        if not user["is_active"]:
            raise ValueError("Account deactivated")
        
        # 4. Generate tokens
        access_token = self.tokens.create_access_token(user["id"], user["role"])
        refresh_token = self.tokens.create_refresh_token(user["id"])
        
        # 5. Store refresh token in Redis (for revocation)
        await self.redis.setex(
            f"refresh:{user['id']}:{refresh_token[-10:]}",
            30 * 24 * 3600,  # 30 days
            "valid"
        )
        
        return {
            "access_token": access_token,
            "refresh_token": refresh_token,
            "token_type": "bearer",
            "expires_in": 900
        }
    
    async def refresh(self, refresh_token: str) -> dict:
        """Exchange refresh token for new access token."""
        payload = self.tokens.verify_token(refresh_token, expected_type="refresh")
        
        # Check if refresh token was revoked
        key = f"refresh:{payload['user_id']}:{refresh_token[-10:]}"
        if not await self.redis.exists(key):
            raise ValueError("Refresh token revoked or invalid")
        
        # Issue new access token
        user = await self.user_repo.find_by_id(payload["user_id"])
        access_token = self.tokens.create_access_token(user["id"], user["role"])
        
        return {
            "access_token": access_token,
            "token_type": "bearer",
            "expires_in": 900
        }
    
    async def logout(self, user_id: int, refresh_token: str):
        """Revoke refresh token."""
        key = f"refresh:{user_id}:{refresh_token[-10:]}"
        await self.redis.delete(key)
```

---

## 3. OAuth2 — "Login with Google/GitHub"

### How OAuth2 Works (Step by Step)

```
1. User clicks "Login with Google"
2. App redirects to Google with: client_id, redirect_uri, scope, state
3. Google shows login/consent screen
4. User approves → Google redirects back with: code, state
5. App exchanges code for tokens (server-to-server, secret stays hidden)
6. App gets access_token → calls Google API → gets user profile
7. App creates/finds user in DB, issues its own JWT
```

```python
# pip install httpx

import httpx
import secrets
from urllib.parse import urlencode

class GoogleOAuth:
    CLIENT_ID = "your-client-id"
    CLIENT_SECRET = "your-client-secret"
    REDIRECT_URI = "https://yourapp.com/auth/callback/google"
    
    AUTH_URL = "https://accounts.google.com/o/oauth2/v2/auth"
    TOKEN_URL = "https://oauth2.googleapis.com/token"
    USERINFO_URL = "https://www.googleapis.com/oauth2/v2/userinfo"
    
    def get_authorization_url(self) -> tuple[str, str]:
        """Step 2: Generate the URL to redirect user to Google."""
        state = secrets.token_urlsafe(32)  # CSRF protection
        
        params = {
            "client_id": self.CLIENT_ID,
            "redirect_uri": self.REDIRECT_URI,
            "response_type": "code",
            "scope": "openid email profile",
            "state": state,
            "access_type": "offline",   # Request refresh token
            "prompt": "consent"
        }
        
        url = f"{self.AUTH_URL}?{urlencode(params)}"
        return url, state
    
    async def exchange_code(self, code: str) -> dict:
        """Step 5: Exchange authorization code for tokens."""
        async with httpx.AsyncClient() as client:
            response = await client.post(
                self.TOKEN_URL,
                data={
                    "client_id": self.CLIENT_ID,
                    "client_secret": self.CLIENT_SECRET,
                    "code": code,
                    "redirect_uri": self.REDIRECT_URI,
                    "grant_type": "authorization_code"
                }
            )
            response.raise_for_status()
            return response.json()
    
    async def get_user_info(self, access_token: str) -> dict:
        """Step 6: Get user profile from Google."""
        async with httpx.AsyncClient() as client:
            response = await client.get(
                self.USERINFO_URL,
                headers={"Authorization": f"Bearer {access_token}"}
            )
            response.raise_for_status()
            return response.json()
    
    async def authenticate(self, code: str, state: str, stored_state: str) -> dict:
        """Complete OAuth flow."""
        # Verify state (CSRF protection)
        if state != stored_state:
            raise ValueError("Invalid state — possible CSRF attack")
        
        # Exchange code for tokens
        tokens = await self.exchange_code(code)
        
        # Get user profile
        user_info = await self.get_user_info(tokens["access_token"])
        
        return {
            "provider_id": user_info["id"],
            "email": user_info["email"],
            "name": user_info["name"],
            "avatar": user_info.get("picture"),
            "email_verified": user_info.get("verified_email", False)
        }

# FastAPI endpoint example
# @app.get("/auth/callback/google")
# async def google_callback(code: str, state: str, request: Request):
#     stored_state = request.session.get("oauth_state")
#     user_info = await google_oauth.authenticate(code, state, stored_state)
#     
#     # Find or create user in DB
#     user = await user_repo.find_or_create_oauth_user(
#         email=user_info["email"],
#         provider="google",
#         provider_id=user_info["provider_id"]
#     )
#     
#     # Issue your own JWT
#     tokens = token_service.create_access_token(user["id"], user["role"])
#     return RedirectResponse(f"/dashboard?token={tokens}")
```

---

## 🔐 Security Checklist

```
✅ Never store plain passwords (use bcrypt/argon2)
✅ Short-lived access tokens (15 min)
✅ Refresh token rotation (issue new refresh on use)
✅ Store refresh tokens in Redis (enables revocation)
✅ HTTPS only — never HTTP in production
✅ Set secure, httpOnly, sameSite cookies
✅ Validate OAuth state parameter (CSRF)
✅ Rate limit login attempts (5 failures → 15 min lockout)
✅ Log all auth events (login, logout, failed attempts)
✅ Never expose user enumeration (same error for wrong email/password)
```

**Next:** [08 - Caching →](../08_caching/README.md)
