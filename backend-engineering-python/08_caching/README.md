# 08 — Caching: Redis, Strategies & LRU

> Instagram serves 500M users not by being clever — by caching aggressively. Caching is the #1 scalability tool.

---

## 🧠 Why Cache?

```
Without cache:
  Request → API → Database query (5-50ms) → Response

With cache:
  Request → API → Redis (< 1ms) → Response

10x–100x faster. Database load drops 90%.
```

---

## 1. Redis Fundamentals

```python
# pip install redis[asyncio]

import asyncio
import redis.asyncio as aioredis
import json
import time
from typing import Optional, Any
from functools import wraps

class Cache:
    """
    Production Redis cache wrapper.
    Redis is a key-value store kept entirely in memory.
    Persistence: RDB snapshots + AOF (Append-Only File).
    """
    
    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.redis = aioredis.from_url(
            redis_url,
            encoding="utf-8",
            decode_responses=True,
            max_connections=50    # Connection pool
        )
    
    async def get(self, key: str) -> Optional[Any]:
        value = await self.redis.get(key)
        if value is None:
            return None
        return json.loads(value)
    
    async def set(self, key: str, value: Any, ttl: int = 300):
        """TTL in seconds. None = no expiry."""
        await self.redis.setex(key, ttl, json.dumps(value, default=str))
    
    async def delete(self, key: str):
        await self.redis.delete(key)
    
    async def delete_pattern(self, pattern: str):
        """Delete all keys matching a pattern."""
        keys = await self.redis.keys(pattern)
        if keys:
            await self.redis.delete(*keys)
    
    async def exists(self, key: str) -> bool:
        return await self.redis.exists(key) > 0
    
    async def increment(self, key: str, amount: int = 1) -> int:
        return await self.redis.incrby(key, amount)
    
    async def expire(self, key: str, ttl: int):
        await self.redis.expire(key, ttl)

cache = Cache()
```

---

## 2. Cache Strategies

### Strategy 1: Cache-Aside (Lazy Loading) — Most Common

```python
class UserService:
    def __init__(self, db, cache: Cache):
        self.db = db
        self.cache = cache
        self.cache_ttl = 300  # 5 minutes
    
    async def get_user(self, user_id: int) -> Optional[dict]:
        """
        Cache-Aside Pattern:
        1. Check cache
        2. If miss → query DB → store in cache
        3. Return data
        
        Cache only gets populated when data is requested.
        On cache miss, one request hits DB (thundering herd problem below).
        """
        cache_key = f"user:{user_id}"
        
        # 1. Try cache
        cached = await self.cache.get(cache_key)
        if cached:
            return cached  # Cache HIT — fast path
        
        # 2. Cache MISS — go to database
        user = await self.db.find_user(user_id)
        if not user:
            # Cache the miss too (negative caching) — prevents DB hammering
            await self.cache.set(cache_key, None, ttl=60)
            return None
        
        # 3. Store in cache for next time
        await self.cache.set(cache_key, user, ttl=self.cache_ttl)
        return user
    
    async def update_user(self, user_id: int, data: dict) -> dict:
        """Cache invalidation — the hard part."""
        # Update DB
        user = await self.db.update_user(user_id, data)
        
        # Invalidate ALL related cache keys
        await self.cache.delete(f"user:{user_id}")
        await self.cache.delete(f"user:email:{user['email']}")
        await self.cache.delete_pattern(f"users:list:*")  # Invalidate lists
        
        return user
```

### Strategy 2: Write-Through — Always Consistent

```python
async def update_user_write_through(self, user_id: int, data: dict) -> dict:
    """
    Write-through: Update DB AND cache simultaneously.
    Cache is ALWAYS fresh — no staleness.
    Downside: write latency increases (two writes).
    """
    # Update DB
    user = await self.db.update_user(user_id, data)
    
    # ALSO update cache immediately
    await self.cache.set(f"user:{user_id}", user, ttl=300)
    
    return user
```

### Strategy 3: Cache Stampede Prevention

```python
import asyncio

class SmartCache:
    """
    Problem: 10,000 requests hit expired cache simultaneously.
    All of them miss → all hit DB → DB dies.
    
    Solution: Lock-based cache population.
    First request gets the lock, populates cache.
    Others wait, then get data from cache.
    """
    
    def __init__(self, cache: Cache, db):
        self.cache = cache
        self.db = db
        self._locks: dict = {}
    
    async def get_or_compute(self, key: str, compute_fn, ttl: int = 300) -> Any:
        # Check cache
        cached = await self.cache.get(key)
        if cached is not None:
            return cached
        
        # Acquire lock for this key
        if key not in self._locks:
            self._locks[key] = asyncio.Lock()
        
        async with self._locks[key]:
            # Double-check after acquiring lock
            cached = await self.cache.get(key)
            if cached is not None:
                return cached  # Another coroutine populated it
            
            # We have the lock — compute the value
            value = await compute_fn()
            await self.cache.set(key, value, ttl=ttl)
            return value

smart_cache = SmartCache(cache, db)

async def get_expensive_report():
    return await smart_cache.get_or_compute(
        key="analytics:daily_report",
        compute_fn=lambda: db.generate_daily_report(),
        ttl=3600
    )
```

---

## 3. LRU Cache — Least Recently Used

```python
from collections import OrderedDict
import threading

class LRUCache:
    """
    LRU Cache: keeps the N most recently accessed items.
    When full, evicts the LEAST recently used item.
    
    Real use: in-process cache before hitting Redis.
    Example: keep 1000 hot users in memory — 0ms access.
    
    Implementation: OrderedDict (doubly linked list + hashmap)
    - O(1) get and put
    - Thread-safe with lock
    """
    
    def __init__(self, capacity: int = 1000):
        self.capacity = capacity
        self.cache: OrderedDict = OrderedDict()
        self._lock = threading.Lock()
        self.hits = 0
        self.misses = 0
    
    def get(self, key: str) -> Optional[Any]:
        with self._lock:
            if key not in self.cache:
                self.misses += 1
                return None
            
            # Move to end (most recently used)
            self.cache.move_to_end(key)
            self.hits += 1
            return self.cache[key]
    
    def put(self, key: str, value: Any):
        with self._lock:
            if key in self.cache:
                self.cache.move_to_end(key)
            
            self.cache[key] = value
            
            if len(self.cache) > self.capacity:
                # Evict least recently used (first item)
                evicted_key = next(iter(self.cache))
                del self.cache[evicted_key]
    
    def invalidate(self, key: str):
        with self._lock:
            self.cache.pop(key, None)
    
    @property
    def hit_rate(self) -> float:
        total = self.hits + self.misses
        return (self.hits / total * 100) if total > 0 else 0

# Simulate cache behavior
lru = LRUCache(capacity=3)
lru.put("user:1", {"name": "Alice"})
lru.put("user:2", {"name": "Bob"})
lru.put("user:3", {"name": "Charlie"})

lru.get("user:1")     # Accessed → moves to most-recent
lru.put("user:4", {"name": "Dave"})  # Evicts user:2 (LRU)

print(lru.get("user:2"))  # None — evicted
print(lru.get("user:1"))  # {'name': 'Alice'} — still here
print(f"Hit rate: {lru.hit_rate:.1f}%")
```

---

## 4. Redis Data Structures for Backend

```python
class RedisAdvanced:
    """
    Redis is more than key-value.
    Use the right data structure for each use case.
    """
    
    def __init__(self, redis):
        self.r = redis
    
    # ── Strings — Basic cache
    async def cache_user(self, user_id: int, data: dict):
        await self.r.setex(f"user:{user_id}", 300, json.dumps(data))
    
    # ── Hashes — Like a mini row of DB data (memory efficient)
    async def update_user_field(self, user_id: int, field: str, value: str):
        """Update single field without fetching entire object."""
        await self.r.hset(f"user:{user_id}:hash", field, value)
        await self.r.expire(f"user:{user_id}:hash", 300)
    
    # ── Sets — Unique membership (online users, tags)
    async def mark_online(self, user_id: int):
        await self.r.sadd("users:online", str(user_id))
        await self.r.expire("users:online", 300)
    
    async def get_online_count(self) -> int:
        return await self.r.scard("users:online")
    
    async def get_mutual_follows(self, user_a: int, user_b: int) -> set:
        return await self.r.sinter(f"follows:{user_a}", f"follows:{user_b}")
    
    # ── Sorted Sets — Leaderboards, rate limiting
    async def add_to_leaderboard(self, user_id: int, score: float):
        await self.r.zadd("leaderboard:global", {str(user_id): score})
    
    async def get_top_players(self, n: int = 10) -> list:
        return await self.r.zrevrange("leaderboard:global", 0, n-1, withscores=True)
    
    async def get_user_rank(self, user_id: int) -> int:
        rank = await self.r.zrevrank("leaderboard:global", str(user_id))
        return rank + 1 if rank is not None else -1
    
    # ── Lists — Job queues, activity feeds
    async def push_activity(self, user_id: int, activity: dict):
        """Keep last 50 activities in feed."""
        key = f"feed:{user_id}"
        await self.r.lpush(key, json.dumps(activity))
        await self.r.ltrim(key, 0, 49)  # Keep only 50 items
    
    async def get_feed(self, user_id: int, limit: int = 20) -> list:
        items = await self.r.lrange(f"feed:{user_id}", 0, limit-1)
        return [json.loads(i) for i in items]
    
    # ── Rate Limiting with Sorted Sets
    async def check_rate_limit(self, user_id: str, max_reqs: int, window: int) -> bool:
        now = time.time()
        key = f"ratelimit:{user_id}"
        
        pipe = self.r.pipeline()
        pipe.zremrangebyscore(key, 0, now - window)  # Remove old entries
        pipe.zadd(key, {str(now): now})              # Add current request
        pipe.zcard(key)                               # Count requests in window
        pipe.expire(key, window)
        results = await pipe.execute()
        
        request_count = results[2]
        return request_count <= max_reqs
```

---

## 📝 Caching Best Practices

```
Cache Key Convention: "{entity}:{id}:{variant}"
  Examples: "user:123", "post:456:comments", "search:python:page:2"

TTL Guidelines:
  Static data (config):      24 hours
  User profiles:             5 minutes
  Search results:            1 minute
  Real-time data (prices):   10 seconds
  Session data:              1 hour (sliding)

Never Cache:
  - Passwords or auth tokens
  - Sensitive PII
  - Write-heavy data that changes every request
```

**Next:** [09 - Message Queues →](../09_message_queues/README.md)
