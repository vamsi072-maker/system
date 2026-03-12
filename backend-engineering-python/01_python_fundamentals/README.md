# 01 — Python Fundamentals for Backend Engineering

> Before building APIs, databases, and distributed systems — you need to master the language they're built with.

---

## 🧠 Why Python for Backend?

Python powers the backends of **Instagram, Spotify, Dropbox, YouTube**, and thousands of startups. Here's why:

- **Readable syntax** — teams move faster
- **Massive ecosystem** — libraries for everything
- **Async support** — handles thousands of concurrent requests
- **Rapid prototyping** — ship features in hours, not days

---

## 1. Variables & Data Types

### What is a Variable?

A variable is a **named container in memory** that holds a value. When you write `x = 10`, Python:
1. Allocates memory
2. Stores the integer `10` there
3. Binds the name `x` to that memory address

```python
# Basic types every backend engineer uses daily
name = "vamsi"           # str  — usernames, messages, API keys
age = 24                 # int  — counts, IDs, status codes
price = 9.99             # float — prices, percentages, scores
is_active = True         # bool — feature flags, user status
user_id = None           # NoneType — absence of value (null in other languages)

# Check type dynamically
print(type(name))        # <class 'str'>
print(type(user_id))     # <class 'NoneType'>
```

### Backend Use Case: Config Loading

```python
# In real backends, you load config from environment variables
import os

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://localhost/mydb")
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
MAX_CONNECTIONS = int(os.getenv("MAX_CONNECTIONS", "10"))

print(f"Connecting to: {DATABASE_URL}")
print(f"Debug mode: {DEBUG}")
```

---

## 2. Collections: Lists, Dicts, Sets, Tuples

### Lists — Ordered, Mutable

```python
# Backend: storing a queue of jobs, list of endpoints
endpoints = ["/api/users", "/api/posts", "/api/auth/login"]
endpoints.append("/api/logout")   # Add
endpoints.remove("/api/posts")    # Remove
print(endpoints[0])               # Access by index

# Slicing — very common in pagination
all_items = list(range(100))
page_1 = all_items[0:10]   # items 0–9
page_2 = all_items[10:20]  # items 10–19
```

### Dictionaries — Key-Value Store (Like a Mini Database)

```python
# Backend: JSON payloads, user sessions, cache entries
user = {
    "id": 1,
    "username": "vamsi",
    "email": "vamsi@example.com",
    "role": "admin",
    "is_active": True
}

# Access
print(user["username"])           # vamsi
print(user.get("phone", "N/A"))   # Safe access — returns "N/A" if missing

# Update
user["last_login"] = "2025-01-01"

# Iterate (common when building API responses)
for key, value in user.items():
    print(f"{key}: {value}")
```

### Sets — Unique Values, Fast Lookup

```python
# Backend: tracking unique visitors, permission sets
active_sessions = {"sess_abc", "sess_def", "sess_xyz"}
active_sessions.add("sess_new")

# O(1) membership check — much faster than list for large datasets
if "sess_abc" in active_sessions:
    print("Session valid")
```

---

## 3. Functions

### Why Functions Matter in Backend

Functions are the **building blocks of APIs**. Every endpoint in a web server is a function.

```python
# Basic function
def greet(name: str) -> str:
    return f"Hello, {name}!"

# With default arguments
def create_user(username: str, role: str = "user", is_active: bool = True) -> dict:
    return {
        "username": username,
        "role": role,
        "is_active": is_active
    }

print(create_user("vamsi"))
print(create_user("admin_user", role="admin"))
```

### Type Hints — Production Standard

```python
from typing import Optional, List, Dict

def get_users(
    page: int = 1,
    limit: int = 10,
    role: Optional[str] = None
) -> List[Dict]:
    """
    Fetch paginated users from database.
    
    Args:
        page: Page number (1-indexed)
        limit: Max users per page
        role: Filter by role (optional)
    
    Returns:
        List of user dictionaries
    """
    # In real backend, this queries the DB
    users = [{"id": i, "username": f"user_{i}"} for i in range(limit)]
    return users
```

### Higher-Order Functions — Used in Middleware

```python
from typing import Callable
import time

# Decorator pattern — used heavily in Flask, FastAPI, Django
def timer(func: Callable) -> Callable:
    """Measure how long a function takes — useful for performance monitoring."""
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_database_query():
    time.sleep(0.5)
    return {"data": "result"}

slow_database_query()  # Prints: slow_database_query took 0.5001s
```

---

## 4. Control Flow

```python
# If/elif/else — request routing logic
def handle_request(method: str, path: str) -> str:
    if method == "GET" and path == "/health":
        return "200 OK"
    elif method == "POST" and path == "/users":
        return "201 Created"
    elif method == "DELETE":
        return "403 Forbidden"
    else:
        return "404 Not Found"

# Match statement (Python 3.10+) — cleaner for status codes
def http_status_message(code: int) -> str:
    match code:
        case 200: return "OK"
        case 201: return "Created"
        case 400: return "Bad Request"
        case 401: return "Unauthorized"
        case 404: return "Not Found"
        case 500: return "Internal Server Error"
        case _:   return "Unknown Status"
```

---

## 5. Loops

```python
# For loop — processing batches of records
user_ids = [101, 102, 103, 104, 105]

# List comprehension — Pythonic, fast, used everywhere
doubled_ids = [uid * 2 for uid in user_ids]

# Dict comprehension — building lookup maps
user_lookup = {uid: f"user_{uid}" for uid in user_ids}
print(user_lookup)  # {101: 'user_101', ...}

# While loop — polling pattern (background workers)
import time

def poll_queue(max_retries: int = 5):
    retries = 0
    while retries < max_retries:
        # Simulate checking message queue
        message = None  # Would call queue.get() in real code
        if message:
            print(f"Processing: {message}")
            break
        retries += 1
        time.sleep(1)
    else:
        print("No messages after max retries")

# Generator — memory-efficient iteration (critical for large datasets)
def stream_records(total: int):
    """Yield records one at a time instead of loading all into memory."""
    for i in range(total):
        yield {"id": i, "data": f"record_{i}"}

# Process 1 million records without running out of memory
for record in stream_records(1_000_000):
    # process record
    pass
```

---

## 6. Modules & Imports

### Project Structure

```
my_backend/
├── main.py
├── config.py
├── models/
│   ├── __init__.py
│   └── user.py
├── services/
│   ├── __init__.py
│   └── auth_service.py
└── utils/
    ├── __init__.py
    └── helpers.py
```

```python
# config.py
import os
from dataclasses import dataclass

@dataclass
class Config:
    database_url: str = os.getenv("DATABASE_URL", "sqlite:///dev.db")
    secret_key: str = os.getenv("SECRET_KEY", "dev-secret-change-in-prod")
    debug: bool = os.getenv("DEBUG", "true").lower() == "true"
    redis_url: str = os.getenv("REDIS_URL", "redis://localhost:6379")

config = Config()

# main.py
from config import config
print(f"Database: {config.database_url}")
```

---

## 7. Error Handling

### Why Error Handling is Critical in Backends

In a backend server, **unhandled exceptions crash the request** — and sometimes the entire server. Proper error handling means:
- Returning meaningful HTTP error codes
- Logging errors for debugging
- Never exposing internal details to users

```python
import logging

# Set up structured logging (production standard)
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s"
)
logger = logging.getLogger(__name__)

# Custom exceptions — define your own for different error types
class DatabaseError(Exception):
    """Raised when database operations fail."""
    pass

class NotFoundError(Exception):
    """Raised when a resource doesn't exist."""
    def __init__(self, resource: str, id: int):
        self.resource = resource
        self.id = id
        super().__init__(f"{resource} with id {id} not found")

class ValidationError(Exception):
    """Raised when input data is invalid."""
    pass

# Using custom exceptions
def get_user_by_id(user_id: int) -> dict:
    if not isinstance(user_id, int) or user_id <= 0:
        raise ValidationError(f"Invalid user_id: {user_id}")
    
    # Simulate DB lookup
    db_result = None  # Assume nothing found
    
    if db_result is None:
        raise NotFoundError("User", user_id)
    
    return db_result

# Handling exceptions — what an API endpoint looks like
def api_get_user(user_id: int) -> dict:
    try:
        user = get_user_by_id(user_id)
        return {"status": 200, "data": user}
    
    except ValidationError as e:
        logger.warning(f"Validation error: {e}")
        return {"status": 400, "error": str(e)}
    
    except NotFoundError as e:
        logger.info(f"Resource not found: {e}")
        return {"status": 404, "error": str(e)}
    
    except DatabaseError as e:
        logger.error(f"DB error: {e}", exc_info=True)
        return {"status": 500, "error": "Internal server error"}
    
    except Exception as e:
        # Catch-all — always have this
        logger.critical(f"Unexpected error: {e}", exc_info=True)
        return {"status": 500, "error": "Something went wrong"}

# Context managers — for resource management (DB connections, file handles)
class DatabaseConnection:
    def __enter__(self):
        print("Opening DB connection")
        self.connection = "mock_connection"
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Closing DB connection")
        # Always closes, even if exception occurred
        if exc_type:
            print(f"Exception occurred: {exc_type.__name__}: {exc_val}")
        return False  # Don't suppress exceptions

with DatabaseConnection() as conn:
    print(f"Using connection: {conn}")
# Connection automatically closed here
```

---

## 🏗️ How It All Connects in a Real Backend

```
HTTP Request
     │
     ▼
[Route Handler / View Function]
     │
     ├── Validates input (raises ValidationError)
     ├── Calls service layer
     │       │
     │       ├── Calls database layer (raises DatabaseError)
     │       └── Calls cache layer
     │
     └── Returns HTTP Response (200, 400, 404, 500)
```

---

## 📝 Summary

| Concept | Backend Use |
|---------|------------|
| Variables | Config, request data, session state |
| Dicts | JSON payloads, DB records, cache entries |
| Functions | API endpoints, middleware, utilities |
| Decorators | Auth checks, logging, rate limiting |
| Generators | Streaming large datasets |
| Exceptions | API error responses, logging |
| Context Managers | DB connections, file handles |

**Next:** [02 - Object-Oriented Programming →](../02_object_oriented_programming/README.md)
