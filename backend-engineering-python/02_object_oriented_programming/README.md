# 02 — Object-Oriented Programming for Backend Engineering

> OOP is how backend systems stay organized as they grow from 100 lines to 100,000 lines of code.

---

## 🧠 Why OOP Matters in Backends

Without OOP, a backend codebase becomes a bowl of spaghetti. Every real production backend uses OOP to:
- **Model the business domain** (User, Order, Product)
- **Encapsulate complexity** (hide how DB queries work)
- **Enable reuse** (base classes for all API resources)
- **Make testing easy** (mock objects instead of real DBs)

---

## 1. Classes & Objects

### The Mental Model

A **class** is a blueprint. An **object** is a real thing built from that blueprint.

Think of it this way:
- Class = "User" (the concept)
- Object = `{"id": 1, "name": "Vamsi"}` (a specific user)

```python
from datetime import datetime
from typing import Optional

class User:
    """Represents a user in the system. This models the 'users' table in the DB."""
    
    # Class variable — shared across ALL instances
    total_users: int = 0
    
    def __init__(self, username: str, email: str, role: str = "user"):
        # Instance variables — unique to each object
        self.id = User._generate_id()
        self.username = username
        self.email = email
        self.role = role
        self.is_active = True
        self.created_at = datetime.utcnow()
        self.last_login: Optional[datetime] = None
        
        User.total_users += 1
    
    @staticmethod
    def _generate_id() -> int:
        """In production, this would use a DB sequence or UUID."""
        return User.total_users + 1
    
    def to_dict(self) -> dict:
        """Serialize to dict — used when returning JSON from API."""
        return {
            "id": self.id,
            "username": self.username,
            "email": self.email,
            "role": self.role,
            "is_active": self.is_active,
            "created_at": self.created_at.isoformat()
        }
    
    def deactivate(self):
        """Soft delete — real systems almost never hard-delete users."""
        self.is_active = False
    
    def __repr__(self) -> str:
        return f"User(id={self.id}, username='{self.username}', role='{self.role}')"

# Creating objects
user1 = User("vamsi", "vamsi@example.com", role="admin")
user2 = User("alice", "alice@example.com")

print(user1)                    # User(id=1, username='vamsi', role='admin')
print(user1.to_dict())          # Full dict for API response
print(User.total_users)         # 2 — class variable
```

---

## 2. Encapsulation

### The Concept

Encapsulation means **hiding internal details** and exposing only what's needed. This is like a car — you use the steering wheel and pedals, not the engine internals.

In backends: your `UserService` shouldn't know HOW the database stores passwords. It just calls `user.set_password("secret")`.

```python
import hashlib
import secrets

class SecureUser:
    """User model with proper password handling — production pattern."""
    
    def __init__(self, username: str, email: str):
        self.username = username
        self.email = email
        self._password_hash: Optional[str] = None   # Private: leading underscore
        self.__secret_key = secrets.token_hex(32)    # Very private: double underscore
    
    def set_password(self, plain_password: str) -> None:
        """Hash the password before storing. NEVER store plain passwords."""
        if len(plain_password) < 8:
            raise ValueError("Password must be at least 8 characters")
        
        salt = secrets.token_hex(16)
        # In production, use bcrypt or argon2 instead of sha256
        hash_value = hashlib.sha256(f"{salt}{plain_password}".encode()).hexdigest()
        self._password_hash = f"{salt}:{hash_value}"
    
    def verify_password(self, plain_password: str) -> bool:
        """Check password without exposing the hash."""
        if not self._password_hash:
            return False
        salt, stored_hash = self._password_hash.split(":", 1)
        check_hash = hashlib.sha256(f"{salt}{plain_password}".encode()).hexdigest()
        return check_hash == stored_hash
    
    @property
    def password_set(self) -> bool:
        """Property — controlled read access."""
        return self._password_hash is not None

# Usage
user = SecureUser("vamsi", "vamsi@example.com")
user.set_password("secure_password_123")

print(user.verify_password("secure_password_123"))  # True
print(user.verify_password("wrong_password"))       # False
print(user.password_set)                            # True
# print(user._password_hash)  # You CAN access it, but convention says don't
```

---

## 3. Inheritance

### The Concept

Inheritance lets you **build on top of existing classes**. Real backends use this constantly for:
- Base API resource classes
- Base exception classes
- Database model base classes

```python
from abc import ABC, abstractmethod
from typing import List, Optional

# Abstract base class — the template all DB repositories follow
class BaseRepository(ABC):
    """
    Repository pattern — separates data access from business logic.
    Used by Netflix, Airbnb, and most production Python backends.
    """
    
    def __init__(self, db_connection):
        self._db = db_connection
        self._table_name = self._get_table_name()
    
    @abstractmethod
    def _get_table_name(self) -> str:
        """Each subclass must define its table name."""
        pass
    
    def find_by_id(self, id: int) -> Optional[dict]:
        """Generic find by ID — works for any table."""
        # In production: execute SQL query
        query = f"SELECT * FROM {self._table_name} WHERE id = %s"
        print(f"Executing: {query} with id={id}")
        return {"id": id, "mock": "data"}
    
    def find_all(self, limit: int = 100, offset: int = 0) -> List[dict]:
        """Generic paginated fetch — works for any table."""
        query = f"SELECT * FROM {self._table_name} LIMIT %s OFFSET %s"
        print(f"Executing: {query}")
        return []
    
    def delete(self, id: int) -> bool:
        """Generic soft delete."""
        query = f"UPDATE {self._table_name} SET deleted_at = NOW() WHERE id = %s"
        print(f"Executing: {query}")
        return True


# Concrete implementations
class UserRepository(BaseRepository):
    def _get_table_name(self) -> str:
        return "users"
    
    def find_by_email(self, email: str) -> Optional[dict]:
        """User-specific query — not on base class."""
        query = f"SELECT * FROM users WHERE email = %s AND deleted_at IS NULL"
        print(f"Executing: {query} with email={email}")
        return None
    
    def find_active_users(self) -> List[dict]:
        query = "SELECT * FROM users WHERE is_active = TRUE ORDER BY created_at DESC"
        print(f"Executing: {query}")
        return []


class PostRepository(BaseRepository):
    def _get_table_name(self) -> str:
        return "posts"
    
    def find_by_author(self, author_id: int) -> List[dict]:
        query = f"SELECT * FROM posts WHERE author_id = %s AND deleted_at IS NULL"
        print(f"Executing: {query}")
        return []


# Usage
db = "mock_db_connection"
user_repo = UserRepository(db)
post_repo = PostRepository(db)

user_repo.find_by_id(1)           # Uses inherited method
user_repo.find_by_email("v@x.com") # Uses User-specific method
post_repo.find_by_id(5)           # Same inherited method, different table
```

---

## 4. Polymorphism

### The Concept

Polymorphism = "many forms." The same method call behaves differently depending on the object type. This is how backend systems handle multiple payment providers, storage backends, or notification channels.

```python
from abc import ABC, abstractmethod

# Payment gateway abstraction — switch providers without changing business logic
class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount: float, currency: str, token: str) -> dict:
        pass
    
    @abstractmethod
    def refund(self, transaction_id: str, amount: float) -> dict:
        pass

class StripeGateway(PaymentGateway):
    def charge(self, amount: float, currency: str, token: str) -> dict:
        print(f"[Stripe] Charging {amount} {currency} with token {token}")
        return {"status": "success", "provider": "stripe", "transaction_id": "str_123"}
    
    def refund(self, transaction_id: str, amount: float) -> dict:
        print(f"[Stripe] Refunding {amount} for transaction {transaction_id}")
        return {"status": "refunded"}

class PayPalGateway(PaymentGateway):
    def charge(self, amount: float, currency: str, token: str) -> dict:
        print(f"[PayPal] Charging {amount} {currency}")
        return {"status": "success", "provider": "paypal", "transaction_id": "pp_456"}
    
    def refund(self, transaction_id: str, amount: float) -> dict:
        print(f"[PayPal] Refunding {amount}")
        return {"status": "refunded"}

class MockGateway(PaymentGateway):
    """Used in tests — no real money moves."""
    def charge(self, amount: float, currency: str, token: str) -> dict:
        return {"status": "success", "provider": "mock", "transaction_id": "mock_789"}
    
    def refund(self, transaction_id: str, amount: float) -> dict:
        return {"status": "refunded"}


# The business logic doesn't care WHICH gateway — polymorphism in action
class OrderService:
    def __init__(self, payment_gateway: PaymentGateway):
        self.gateway = payment_gateway  # Inject the dependency
    
    def process_order(self, order: dict) -> dict:
        result = self.gateway.charge(
            amount=order["total"],
            currency=order["currency"],
            token=order["payment_token"]
        )
        if result["status"] == "success":
            return {"order_id": order["id"], "payment": result, "status": "confirmed"}
        return {"status": "failed"}


# Swap gateway without changing OrderService at all
stripe_service = OrderService(StripeGateway())
paypal_service = OrderService(PayPalGateway())
test_service = OrderService(MockGateway())  # Tests use this

order = {"id": 1, "total": 99.99, "currency": "USD", "payment_token": "tok_xyz"}
print(stripe_service.process_order(order))
print(paypal_service.process_order(order))
```

---

## 5. Real-World Pattern: Service Layer Architecture

This is how **production Python backends are structured** at companies like Instagram.

```
Request → Route Handler → Service → Repository → Database
                               ↓
                          (Business Logic Lives Here)
```

```python
# models/user.py — Data model
class User:
    def __init__(self, id: int, username: str, email: str):
        self.id = id
        self.username = username
        self.email = email

# repositories/user_repository.py — Data access
class UserRepository:
    def find_by_id(self, id: int) -> Optional[User]:
        # Raw DB query here
        pass
    
    def save(self, user: User) -> User:
        # INSERT or UPDATE
        pass

# services/user_service.py — Business logic
class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo
    
    def register(self, username: str, email: str, password: str) -> User:
        # Business rules:
        if len(username) < 3:
            raise ValidationError("Username too short")
        
        existing = self.repo.find_by_email(email)
        if existing:
            raise ConflictError("Email already registered")
        
        user = User(id=None, username=username, email=email)
        user.set_password(password)
        return self.repo.save(user)

# routes/user_routes.py — HTTP layer (thin, no business logic)
# @app.post("/users")
# def create_user(data: UserCreateSchema):
#     user = user_service.register(data.username, data.email, data.password)
#     return user.to_dict(), 201
```

---

## 📝 Summary

| OOP Concept | Backend Use Case |
|-------------|-----------------|
| Classes | User, Order, Product models |
| Encapsulation | Password hashing, config hiding |
| Inheritance | BaseRepository, BaseException |
| Polymorphism | Payment gateways, storage backends |
| Abstract Classes | Enforcing interface contracts |
| Properties | Controlled field access |

**Next:** [03 - Data Structures →](../03_data_structures/README.md)
