# Project 1: URL Shortener

> Build a production URL shortener like bit.ly using FastAPI + Redis + PostgreSQL.

---

## Architecture

```
Client → POST /shorten → API → Generate short code → Store in PostgreSQL
                                                    → Cache in Redis

Client → GET /{code} → Check Redis (fast) → Found? Redirect
                    → Check PostgreSQL → Found? Cache + Redirect
                                       → Not found? 404
```

---

## Folder Structure

```
url_shortener/
├── main.py          ← FastAPI app
├── models.py        ← Database models
├── schemas.py       ← Pydantic schemas
├── shortener.py     ← Core shortening logic
├── cache.py         ← Redis cache layer
├── database.py      ← DB connection
├── Dockerfile
└── requirements.txt
```

---

## Code

### `shortener.py` — Core Logic

```python
import hashlib
import string
import random
from typing import Optional
import time

BASE62_CHARS = string.ascii_letters + string.digits  # 62 characters

class URLShortener:
    """
    URL shortening algorithm:
    1. Generate a unique ID (timestamp + random)
    2. Base62 encode it → short alphanumeric code
    3. 7 characters = 62^7 = 3.5 trillion combinations
    """
    
    CODE_LENGTH = 7
    
    def generate_code(self) -> str:
        """Generate a random 7-character Base62 code."""
        return ''.join(random.choices(BASE62_CHARS, k=self.CODE_LENGTH))
    
    def hash_url(self, url: str) -> str:
        """Deterministic shortening — same URL always produces same code."""
        hash_int = int(hashlib.md5(url.encode()).hexdigest(), 16)
        code = []
        while hash_int:
            code.append(BASE62_CHARS[hash_int % 62])
            hash_int //= 62
        return ''.join(reversed(code))[:self.CODE_LENGTH]
    
    def is_valid_url(self, url: str) -> bool:
        from urllib.parse import urlparse
        try:
            result = urlparse(url)
            return all([result.scheme in ('http', 'https'), result.netloc])
        except:
            return False

shortener = URLShortener()
```

### `main.py` — Full Application

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import RedirectResponse
from pydantic import BaseModel, HttpUrl
from typing import Optional
import asyncpg
import redis.asyncio as aioredis
import time
import json
from shortener import URLShortener

app = FastAPI(title="URL Shortener", description="bit.ly clone")
shortener = URLShortener()
BASE_URL = "https://sho.rt"

# ─── Schemas ───────────────────────────────────────────

class ShortenRequest(BaseModel):
    url: str
    custom_code: Optional[str] = None
    expires_in_days: Optional[int] = 30

class ShortenResponse(BaseModel):
    short_url: str
    code: str
    original_url: str
    expires_at: Optional[str]

# ─── Database Setup ─────────────────────────────────────

CREATE_TABLE = """
CREATE TABLE IF NOT EXISTS urls (
    id          BIGSERIAL PRIMARY KEY,
    code        VARCHAR(20) UNIQUE NOT NULL,
    original    TEXT NOT NULL,
    clicks      INTEGER DEFAULT 0,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    expires_at  TIMESTAMPTZ,
    is_active   BOOLEAN DEFAULT TRUE
);
CREATE INDEX IF NOT EXISTS idx_urls_code ON urls(code);
"""

@app.on_event("startup")
async def startup():
    app.state.db = await asyncpg.create_pool(
        "postgresql://postgres:password@localhost/urlshortener"
    )
    app.state.redis = aioredis.from_url("redis://localhost:6379", decode_responses=True)
    await app.state.db.execute(CREATE_TABLE)

# ─── Routes ────────────────────────────────────────────

@app.post("/shorten", response_model=ShortenResponse)
async def shorten_url(request: ShortenRequest):
    """Create a short URL."""
    
    if not shortener.is_valid_url(request.url):
        raise HTTPException(400, "Invalid URL. Must start with http:// or https://")
    
    # Use custom code or generate one
    code = request.custom_code or shortener.generate_code()
    
    if request.custom_code:
        # Validate custom code
        if not code.isalnum() or len(code) > 20:
            raise HTTPException(400, "Custom code must be alphanumeric, max 20 chars")
    
    # Check for collision
    existing = await app.state.db.fetchrow(
        "SELECT code FROM urls WHERE code = $1", code
    )
    if existing:
        if request.custom_code:
            raise HTTPException(409, f"Code '{code}' is already taken")
        code = shortener.generate_code()  # Retry with new code
    
    # Calculate expiry
    expires_at = None
    if request.expires_in_days:
        from datetime import datetime, timedelta
        expires_at = datetime.utcnow() + timedelta(days=request.expires_in_days)
    
    # Save to database
    await app.state.db.execute(
        """INSERT INTO urls (code, original, expires_at)
           VALUES ($1, $2, $3)
           ON CONFLICT (code) DO NOTHING""",
        code, request.url, expires_at
    )
    
    # Cache it
    cache_data = json.dumps({"url": request.url, "active": True})
    ttl = (request.expires_in_days or 30) * 86400
    await app.state.redis.setex(f"url:{code}", ttl, cache_data)
    
    return ShortenResponse(
        short_url=f"{BASE_URL}/{code}",
        code=code,
        original_url=request.url,
        expires_at=expires_at.isoformat() if expires_at else None
    )

@app.get("/{code}")
async def redirect(code: str, request: Request):
    """Redirect short URL to original."""
    
    # 1. Check Redis cache (fastest)
    cached = await app.state.redis.get(f"url:{code}")
    if cached:
        data = json.loads(cached)
        if data.get("active"):
            # Track click asynchronously (don't block redirect)
            await app.state.db.execute(
                "UPDATE urls SET clicks = clicks + 1 WHERE code = $1", code
            )
            return RedirectResponse(data["url"], status_code=301)
    
    # 2. Check database
    row = await app.state.db.fetchrow(
        """SELECT original, expires_at, is_active
           FROM urls WHERE code = $1""",
        code
    )
    
    if not row:
        raise HTTPException(404, "Short URL not found")
    
    if not row["is_active"]:
        raise HTTPException(410, "This URL has been deactivated")
    
    from datetime import datetime
    if row["expires_at"] and row["expires_at"] < datetime.utcnow():
        raise HTTPException(410, "This URL has expired")
    
    # Cache for future requests
    cache_data = json.dumps({"url": row["original"], "active": True})
    await app.state.redis.setex(f"url:{code}", 86400, cache_data)
    
    # Track click
    await app.state.db.execute(
        "UPDATE urls SET clicks = clicks + 1 WHERE code = $1", code
    )
    
    return RedirectResponse(row["original"], status_code=301)

@app.get("/stats/{code}")
async def get_stats(code: str):
    """Get click statistics for a short URL."""
    row = await app.state.db.fetchrow(
        "SELECT code, original, clicks, created_at, expires_at FROM urls WHERE code = $1",
        code
    )
    if not row:
        raise HTTPException(404, "Short URL not found")
    
    return {
        "code": row["code"],
        "short_url": f"{BASE_URL}/{row['code']}",
        "original_url": row["original"],
        "clicks": row["clicks"],
        "created_at": row["created_at"].isoformat(),
        "expires_at": row["expires_at"].isoformat() if row["expires_at"] else None
    }

@app.get("/health")
async def health():
    return {"status": "healthy"}
```

---

## Running Locally

```bash
# Start services
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=password postgres:15
docker run -d -p 6379:6379 redis:7

# Run app
pip install fastapi uvicorn asyncpg redis[asyncio] pydantic
uvicorn main:app --reload

# Test
curl -X POST http://localhost:8000/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com/vamsi072-maker/backend-engineering-python"}'

# Response: {"short_url": "https://sho.rt/xK9mP4Q", ...}
```
