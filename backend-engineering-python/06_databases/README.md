# 06 — Databases for Backend Engineering

> Your database is the heart of your backend. Choose wrong, and no amount of clever code will save you.

---

## 🧠 SQL vs NoSQL — The Real Distinction

| Dimension | SQL (PostgreSQL) | NoSQL (MongoDB) |
|-----------|-----------------|-----------------|
| Schema | Fixed, enforced | Flexible, document |
| Relationships | Foreign keys, JOINs | Embedded or ref |
| Transactions | ACID, multi-table | Limited (improving) |
| Scaling | Vertical + read replicas | Horizontal sharding |
| Use case | Financial, relational data | Flexible, high-write |
| Examples | Users, Orders, Invoices | Products catalog, Logs |

---

## 1. SQL & PostgreSQL

### Why PostgreSQL Over MySQL?

PostgreSQL supports: JSON columns, full-text search, window functions, CTEs, array types, custom types — all production features.

```python
# pip install asyncpg sqlalchemy[asyncio] alembic

import asyncio
import asyncpg
from contextlib import asynccontextmanager
from typing import Optional, List

# ─────────────────────────────────────────
# Connection Pool — CRITICAL for production
# ─────────────────────────────────────────

class Database:
    """
    Connection pooling: instead of opening/closing a connection per request,
    keep a pool of connections ready. Opening a TCP connection takes ~10-50ms.
    With pooling, you reuse existing connections → much faster.
    """
    
    def __init__(self, dsn: str, min_size: int = 5, max_size: int = 20):
        self.dsn = dsn
        self.min_size = min_size
        self.max_size = max_size
        self._pool: Optional[asyncpg.Pool] = None
    
    async def connect(self):
        self._pool = await asyncpg.create_pool(
            self.dsn,
            min_size=self.min_size,
            max_size=self.max_size,
            command_timeout=60,
            max_inactive_connection_lifetime=300
        )
        print(f"Database pool ready: {self.min_size}-{self.max_size} connections")
    
    async def disconnect(self):
        if self._pool:
            await self._pool.close()
    
    @asynccontextmanager
    async def acquire(self):
        async with self._pool.acquire() as connection:
            yield connection
    
    @asynccontextmanager
    async def transaction(self):
        async with self._pool.acquire() as connection:
            async with connection.transaction():
                yield connection

db = Database("postgresql://user:password@localhost/mydb")


# ─────────────────────────────────────────
# Schema & Migrations
# ─────────────────────────────────────────

CREATE_TABLES_SQL = """
-- Users table
CREATE TABLE IF NOT EXISTS users (
    id          BIGSERIAL PRIMARY KEY,
    username    VARCHAR(50) UNIQUE NOT NULL,
    email       VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role        VARCHAR(20) DEFAULT 'user',
    is_active   BOOLEAN DEFAULT TRUE,
    metadata    JSONB DEFAULT '{}',       -- Flexible extra data
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ              -- Soft delete
);

-- Posts table with foreign key
CREATE TABLE IF NOT EXISTS posts (
    id          BIGSERIAL PRIMARY KEY,
    author_id   BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title       VARCHAR(255) NOT NULL,
    content     TEXT,
    status      VARCHAR(20) DEFAULT 'draft',
    tags        TEXT[],                  -- PostgreSQL array!
    view_count  INTEGER DEFAULT 0,
    published_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes (CRITICAL for performance)
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_users_role ON users(role) WHERE is_active = TRUE;
CREATE INDEX IF NOT EXISTS idx_posts_author ON posts(author_id);
CREATE INDEX IF NOT EXISTS idx_posts_status ON posts(status, published_at DESC);
CREATE INDEX IF NOT EXISTS idx_posts_tags ON posts USING GIN(tags);  -- Array index
CREATE INDEX IF NOT EXISTS idx_users_metadata ON users USING GIN(metadata);  -- JSON index
"""

# ─────────────────────────────────────────
# Repository Pattern with PostgreSQL
# ─────────────────────────────────────────

class UserRepository:
    def __init__(self, db: Database):
        self.db = db
    
    async def find_by_id(self, user_id: int) -> Optional[dict]:
        async with self.db.acquire() as conn:
            row = await conn.fetchrow(
                "SELECT * FROM users WHERE id = $1 AND deleted_at IS NULL",
                user_id
            )
            return dict(row) if row else None
    
    async def find_by_email(self, email: str) -> Optional[dict]:
        async with self.db.acquire() as conn:
            row = await conn.fetchrow(
                "SELECT * FROM users WHERE email = $1 AND is_active = TRUE",
                email
            )
            return dict(row) if row else None
    
    async def create(self, username: str, email: str, password_hash: str) -> dict:
        async with self.db.acquire() as conn:
            row = await conn.fetchrow(
                """
                INSERT INTO users (username, email, password_hash)
                VALUES ($1, $2, $3)
                RETURNING *
                """,
                username, email, password_hash
            )
            return dict(row)
    
    async def search(self, query: str, page: int = 1, limit: int = 10) -> List[dict]:
        offset = (page - 1) * limit
        async with self.db.acquire() as conn:
            rows = await conn.fetch(
                """
                SELECT id, username, email, role, created_at
                FROM users
                WHERE (username ILIKE $1 OR email ILIKE $1)
                  AND deleted_at IS NULL
                ORDER BY created_at DESC
                LIMIT $2 OFFSET $3
                """,
                f"%{query}%", limit, offset
            )
            return [dict(row) for row in rows]
    
    async def get_stats(self) -> dict:
        """Aggregate query — window functions + grouping."""
        async with self.db.acquire() as conn:
            row = await conn.fetchrow(
                """
                SELECT
                    COUNT(*) AS total_users,
                    COUNT(*) FILTER (WHERE is_active) AS active_users,
                    COUNT(*) FILTER (WHERE role = 'admin') AS admins,
                    COUNT(*) FILTER (WHERE created_at > NOW() - INTERVAL '7 days') AS new_this_week
                FROM users
                WHERE deleted_at IS NULL
                """
            )
            return dict(row)


# ─────────────────────────────────────────
# Transactions — ACID in Practice
# ─────────────────────────────────────────

class OrderService:
    """
    Bank transfers, order processing — must be atomic.
    Either ALL steps succeed, or NONE do.
    """
    
    def __init__(self, db: Database):
        self.db = db
    
    async def transfer_funds(self, from_user: int, to_user: int, amount: float):
        async with self.db.transaction() as conn:
            # Step 1: Check balance
            balance = await conn.fetchval(
                "SELECT balance FROM wallets WHERE user_id = $1 FOR UPDATE",
                from_user
            )
            
            if balance < amount:
                raise ValueError(f"Insufficient funds: {balance} < {amount}")
            
            # Step 2: Debit sender
            await conn.execute(
                "UPDATE wallets SET balance = balance - $1 WHERE user_id = $2",
                amount, from_user
            )
            
            # Step 3: Credit receiver
            await conn.execute(
                "UPDATE wallets SET balance = balance + $1 WHERE user_id = $2",
                amount, to_user
            )
            
            # Step 4: Record transaction
            await conn.execute(
                """INSERT INTO transactions (from_user, to_user, amount)
                   VALUES ($1, $2, $3)""",
                from_user, to_user, amount
            )
            
            # If ANY step fails → entire transaction rolls back automatically
            print(f"Transfer of ${amount} from user {from_user} to {to_user} complete")
```

---

## 2. Indexing — The Most Important Performance Topic

```python
"""
UNDERSTANDING INDEXES:

Without index: PostgreSQL scans EVERY row (sequential scan)
  → O(n) — 1 million users? 1 million comparisons.

With index (B-Tree): PostgreSQL uses the sorted tree
  → O(log n) — 1 million users? ~20 comparisons.

Types of indexes:
- B-Tree: Default. Range queries, equality, ordering.
- Hash: Equality only, slightly faster than B-Tree for exact match.
- GIN: Arrays, JSONB, full-text search.
- BRIN: Very large time-series tables (logs, IoT data).
- Partial: Index only subset of rows.
"""

INDEXING_EXAMPLES = """
-- 1. Simple B-Tree index
CREATE INDEX idx_users_email ON users(email);

-- 2. Composite index (order matters! put high-cardinality first)
CREATE INDEX idx_posts_author_status ON posts(author_id, status);
-- Efficient for: WHERE author_id = X AND status = 'published'
-- Also efficient for: WHERE author_id = X
-- NOT efficient for: WHERE status = 'published' (no leftmost prefix)

-- 3. Partial index — index only active users (huge space saving)
CREATE INDEX idx_active_users ON users(email)
WHERE is_active = TRUE AND deleted_at IS NULL;

-- 4. GIN index for JSONB queries
CREATE INDEX idx_user_metadata ON users USING GIN(metadata);
-- Enables: WHERE metadata @> '{"plan": "premium"}'

-- 5. Full-text search index
CREATE INDEX idx_posts_search ON posts
USING GIN(to_tsvector('english', title || ' ' || COALESCE(content, '')));
-- Enables: WHERE to_tsvector('english', title || ' ' || content)
--               @@ plainto_tsquery('machine learning')

-- EXPLAIN ANALYZE — always use this to verify your index is used
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';
"""
```

---

## 3. MongoDB — Document Database

```python
# pip install motor (async MongoDB driver)

import asyncio
from motor.motor_asyncio import AsyncIOMotorClient
from datetime import datetime
from typing import Optional, List
from bson import ObjectId

class MongoDB:
    def __init__(self, uri: str, database: str):
        self.client = AsyncIOMotorClient(uri)
        self.db = self.client[database]

class ProductRepository:
    """
    MongoDB shines for product catalogs — each product has
    different attributes (clothing has size, electronics has specs).
    SQL would need dozens of nullable columns or a complex EAV pattern.
    """
    
    def __init__(self, mongo: MongoDB):
        self.collection = mongo.db.products
    
    async def setup_indexes(self):
        await self.collection.create_index("sku", unique=True)
        await self.collection.create_index("category")
        await self.collection.create_index([("name", "text"), ("description", "text")])
        await self.collection.create_index("price")
    
    async def insert(self, product: dict) -> str:
        product["created_at"] = datetime.utcnow()
        result = await self.collection.insert_one(product)
        return str(result.inserted_id)
    
    async def find_by_category(
        self,
        category: str,
        min_price: float = 0,
        max_price: float = float('inf'),
        page: int = 1,
        limit: int = 20
    ) -> List[dict]:
        query = {
            "category": category,
            "price": {"$gte": min_price, "$lte": max_price},
            "in_stock": True
        }
        skip = (page - 1) * limit
        cursor = self.collection.find(query).skip(skip).limit(limit).sort("price", 1)
        return await cursor.to_list(length=limit)
    
    async def full_text_search(self, query: str) -> List[dict]:
        cursor = self.collection.find(
            {"$text": {"$search": query}},
            {"score": {"$meta": "textScore"}}
        ).sort([("score", {"$meta": "textScore"})])
        return await cursor.to_list(length=20)
    
    async def aggregate_by_category(self) -> List[dict]:
        """MongoDB aggregation pipeline — like SQL GROUP BY."""
        pipeline = [
            {"$match": {"in_stock": True}},
            {"$group": {
                "_id": "$category",
                "count": {"$sum": 1},
                "avg_price": {"$avg": "$price"},
                "min_price": {"$min": "$price"},
                "max_price": {"$max": "$price"}
            }},
            {"$sort": {"count": -1}},
            {"$limit": 10}
        ]
        return await self.collection.aggregate(pipeline).to_list(length=10)

# Sample documents — notice flexible schema
products = [
    {
        "sku": "LAPTOP-001",
        "name": "MacBook Pro 16",
        "category": "electronics",
        "price": 2499.99,
        "in_stock": True,
        "specs": {                      # Nested document
            "ram": "32GB",
            "storage": "1TB SSD",
            "processor": "M3 Pro"
        },
        "tags": ["laptop", "apple", "professional"]
    },
    {
        "sku": "SHIRT-042",
        "name": "Blue Oxford Shirt",
        "category": "clothing",
        "price": 49.99,
        "in_stock": True,
        "variants": [                   # Array of documents
            {"size": "S", "stock": 10},
            {"size": "M", "stock": 25},
            {"size": "L", "stock": 8}
        ],
        "tags": ["shirt", "formal", "blue"]
    }
]
```

---

## 📝 Database Design Checklist

```
✅ Choose the right DB for each use case
✅ Always index columns used in WHERE, JOIN, ORDER BY
✅ Use connection pooling (never open a connection per request)
✅ Use transactions for multi-step operations
✅ Soft delete (deleted_at) instead of hard delete
✅ TIMESTAMPTZ not TIMESTAMP (timezone-aware)
✅ BIGSERIAL not SERIAL (future-proof IDs)
✅ EXPLAIN ANALYZE before deploying queries
✅ Add migration scripts (Alembic for SQL)
✅ Separate read replicas from write primary
```

**Next:** [07 - Authentication →](../07_authentication/README.md)
