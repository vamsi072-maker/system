# 10 — System Design

> System design is the skill that separates junior engineers from senior engineers. It's not about code — it's about architecture.

---

## 1. Load Balancing

```python
import random
import time
from typing import List
from dataclasses import dataclass, field

@dataclass
class Server:
    id: str
    host: str
    port: int
    weight: int = 1
    active_connections: int = 0
    is_healthy: bool = True
    response_times: List[float] = field(default_factory=list)
    
    @property
    def avg_response_time(self) -> float:
        if not self.response_times:
            return 0
        return sum(self.response_times[-10:]) / min(len(self.response_times), 10)

class LoadBalancer:
    """
    Production load balancers: Nginx, HAProxy, AWS ALB
    This shows the algorithms behind them.
    """
    
    def __init__(self, servers: List[Server]):
        self.servers = servers
        self._round_robin_idx = 0
    
    def get_healthy_servers(self) -> List[Server]:
        return [s for s in self.servers if s.is_healthy]
    
    def round_robin(self) -> Server:
        """
        Each server gets requests in turn.
        Simple, no state needed per connection.
        Default for: Nginx upstream
        """
        healthy = self.get_healthy_servers()
        if not healthy:
            raise RuntimeError("No healthy servers")
        server = healthy[self._round_robin_idx % len(healthy)]
        self._round_robin_idx += 1
        return server
    
    def least_connections(self) -> Server:
        """
        Route to server with fewest active connections.
        Better for: varying request durations (file uploads, long queries).
        """
        healthy = self.get_healthy_servers()
        return min(healthy, key=lambda s: s.active_connections)
    
    def weighted_round_robin(self) -> Server:
        """
        Servers with higher weight get more traffic.
        Use when: different server capacities (some have more RAM/CPU).
        """
        healthy = self.get_healthy_servers()
        pool = []
        for server in healthy:
            pool.extend([server] * server.weight)
        return random.choice(pool)
    
    def ip_hash(self, client_ip: str) -> Server:
        """
        Same client always routes to same server.
        Use for: session affinity, stateful applications.
        """
        healthy = self.get_healthy_servers()
        hash_val = sum(ord(c) for c in client_ip)
        return healthy[hash_val % len(healthy)]

# Health Check
class HealthChecker:
    def __init__(self, load_balancer: LoadBalancer):
        self.lb = load_balancer
    
    async def check_all(self):
        """Run health checks every 30 seconds."""
        import httpx
        for server in self.lb.servers:
            try:
                async with httpx.AsyncClient() as client:
                    resp = await client.get(
                        f"http://{server.host}:{server.port}/health",
                        timeout=5.0
                    )
                    server.is_healthy = resp.status_code == 200
            except:
                server.is_healthy = False
                print(f"Server {server.id} is DOWN")
```

---

## 2. Rate Limiting

```python
import time
import redis.asyncio as aioredis

class RateLimiter:
    """
    Algorithms:
    1. Token Bucket (used by AWS API Gateway, Stripe)
    2. Sliding Window (more accurate, used by Cloudflare)
    3. Fixed Window (simplest, but allows burst at window boundary)
    """
    
    def __init__(self, redis):
        self.r = redis
    
    async def sliding_window(
        self,
        key: str,
        max_requests: int,
        window_seconds: int
    ) -> tuple[bool, int]:
        """
        Sliding window rate limiter.
        Returns (allowed, remaining_requests).
        """
        now = time.time()
        window_start = now - window_seconds
        pipe_key = f"ratelimit:{key}"
        
        pipe = self.r.pipeline()
        pipe.zremrangebyscore(pipe_key, 0, window_start)  # Remove old
        pipe.zadd(pipe_key, {str(now): now})              # Add current
        pipe.zcard(pipe_key)                               # Count total
        pipe.expire(pipe_key, window_seconds)
        results = await pipe.execute()
        
        count = results[2]
        allowed = count <= max_requests
        remaining = max(0, max_requests - count)
        
        return allowed, remaining
    
    async def token_bucket(
        self,
        key: str,
        capacity: int,
        refill_rate: float  # tokens per second
    ) -> bool:
        """
        Token bucket: allows burst up to capacity, then rate-limits.
        Great for: API quotas that allow short bursts.
        """
        bucket_key = f"bucket:{key}"
        now = time.time()
        
        bucket = await self.r.hmget(bucket_key, "tokens", "last_refill")
        tokens = float(bucket[0] or capacity)
        last_refill = float(bucket[1] or now)
        
        # Add tokens based on elapsed time
        elapsed = now - last_refill
        tokens = min(capacity, tokens + elapsed * refill_rate)
        
        if tokens >= 1:
            tokens -= 1
            await self.r.hmset(bucket_key, {"tokens": tokens, "last_refill": now})
            await self.r.expire(bucket_key, 3600)
            return True
        
        return False
```

---

## 3. Database Sharding

```python
import hashlib

class ShardRouter:
    """
    Sharding: split data across multiple DB instances.
    When one PostgreSQL server can't handle 500M users.
    
    Instagram shards user data across 12,000+ PostgreSQL shards.
    """
    
    def __init__(self, shard_count: int, shard_connections: dict):
        self.shard_count = shard_count
        self.shards = shard_connections  # {shard_id: db_connection}
    
    def get_shard(self, user_id: int) -> int:
        """Hash-based sharding — even distribution."""
        return user_id % self.shard_count
    
    def get_shard_by_key(self, key: str) -> int:
        """MD5-based sharding for non-integer keys."""
        hash_val = int(hashlib.md5(key.encode()).hexdigest(), 16)
        return hash_val % self.shard_count
    
    def get_connection(self, user_id: int):
        shard_id = self.get_shard(user_id)
        return self.shards[shard_id]
    
    async def query_all_shards(self, sql: str) -> list:
        """Scatter-gather: query ALL shards, merge results."""
        import asyncio
        tasks = [
            self._query_shard(shard_id, sql)
            for shard_id in range(self.shard_count)
        ]
        results = await asyncio.gather(*tasks)
        # Flatten and merge
        return [item for sublist in results for item in sublist]
    
    async def _query_shard(self, shard_id: int, sql: str) -> list:
        conn = self.shards[shard_id]
        # Execute query on this shard
        return []
```

---

## 4. Consistent Hashing (Revisited — System Level)

```python
"""
SYSTEM DESIGN: How Consistent Hashing Solves Scaling

Problem: You have 3 cache servers. You use user_id % 3 to route.
- Server 2 goes down → user_id % 3 is now wrong for 33% of keys
- Add server 4 → user_id % 4 invalidates 75% of cached data!

Solution: Consistent Hashing
- Imagine a circle (ring) with positions 0 to 2^32
- Each server occupies a position on the ring
- Each key maps to the next server clockwise
- Adding/removing a server: only ~1/n keys need to move

Used by: Redis Cluster, Cassandra, DynamoDB, Memcached
"""

# Already implemented in 04_algorithms — see ConsistentHashRing
```

---

## 5. CQRS — Command Query Responsibility Segregation

```python
"""
CQRS: Separate the READ model from the WRITE model.

Write (Command): Normalized, consistent, slower
Read (Query): Denormalized, fast, eventually consistent

Example: Twitter
  Write: User tweets → stored in tweets table (normalized)
  Read: User timeline → pre-computed, stored in Redis
        (denormalized: includes username, avatar URL, etc.)

Why? The read:write ratio is 99:1 on most platforms.
Optimize for reads separately from writes.
"""

class CommandHandler:
    """Handles writes — maintains consistency."""
    
    def __init__(self, db, event_bus):
        self.db = db
        self.event_bus = event_bus
    
    async def create_post(self, author_id: int, content: str) -> dict:
        # Write to normalized DB
        post = await self.db.execute(
            "INSERT INTO posts (author_id, content) VALUES ($1, $2) RETURNING *",
            author_id, content
        )
        
        # Publish event for read model to update
        await self.event_bus.publish("post.created", {
            "post_id": post["id"],
            "author_id": author_id,
            "content": content,
            "created_at": post["created_at"]
        })
        
        return post


class QueryHandler:
    """Handles reads — optimized for speed."""
    
    def __init__(self, read_db, cache):
        self.read_db = read_db
        self.cache = cache
    
    async def get_user_timeline(self, user_id: int) -> list:
        """
        Pre-computed, denormalized feed.
        No JOINs needed — everything is already merged.
        """
        cache_key = f"timeline:{user_id}"
        cached = await self.cache.get(cache_key)
        if cached:
            return cached
        
        # Materialized view — updated asynchronously when posts are created
        posts = await self.read_db.fetch(
            """
            SELECT p.id, p.content, p.created_at,
                   u.username, u.avatar_url  -- Denormalized!
            FROM timeline_entries te
            JOIN posts p ON p.id = te.post_id
            JOIN users u ON u.id = p.author_id
            WHERE te.user_id = $1
            ORDER BY te.created_at DESC
            LIMIT 50
            """,
            user_id
        )
        
        await self.cache.set(cache_key, posts, ttl=30)
        return posts
```

---

## 6. System Design Interview: URL Shortener Architecture

```
Requirements:
  - 100M URLs shortened per day (write: ~1200/sec)
  - 10B redirects per day (read: ~115,000/sec)
  - URL must be < 8 chars

Architecture:

[Client]
   │
   ▼
[CDN / Edge Cache]  ← Cache popular redirects at edge (< 5ms)
   │
   ▼
[Load Balancer]     ← Nginx, distribute across API servers
   │
   ▼
[API Servers]       ← FastAPI, stateless, horizontally scalable
   │        │
   ▼        ▼
[Redis]   [PostgreSQL Primary]
(hot cache) │    └── [Read Replica 1]
            │    └── [Read Replica 2]
            │
            ▼
     [ID Generator]  ← Base62 encode: 62^7 = 3.5T unique URLs
     (Snowflake ID)

Shorten flow:
1. Generate unique ID (Snowflake or counter)
2. Base62 encode → short code
3. Store mapping in PostgreSQL
4. Cache in Redis (TTL = 24h)

Redirect flow:
1. Check CDN cache → HIT: redirect (< 5ms)
2. Check Redis cache → HIT: redirect (< 1ms)  
3. Query PostgreSQL → update Redis → redirect
4. 301 (permanent) vs 302 (temporary) redirect
```

---

## 📝 System Design Checklist

```
1. Clarify requirements (functional + non-functional)
2. Estimate scale (QPS, storage, bandwidth)
3. Choose database (SQL vs NoSQL, why)
4. API design (REST, GraphQL, gRPC)
5. Caching strategy (where, what, TTL)
6. Handle failures (circuit breaker, retry)
7. Monitoring (metrics, alerts, tracing)
8. Security (auth, rate limiting, input validation)
```

**Next:** [11 - Distributed Systems →](../11_distributed_systems/README.md)
