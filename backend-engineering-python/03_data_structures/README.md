# 03 — Data Structures for Backend Engineering

> The right data structure can make your API 1000x faster. The wrong one can bring down your server.

---

## 🧠 Why Data Structures Matter in Backends

- **HashMap (dict)** → O(1) cache lookups, session stores
- **Queue** → Message processing, job scheduling
- **Heap** → Priority queues for task ordering
- **Trie** → Autocomplete, URL routing
- **Graph** → Social networks, recommendation engines
- **Tree** → Database indexes (B-Trees)

---

## 1. Arrays / Lists

### Backend Use: Pagination, Batch Processing

```python
from typing import List, TypeVar, Generic

T = TypeVar('T')

class PaginatedResult(Generic[T]):
    """Wrapper for paginated API responses — used in every production API."""
    
    def __init__(self, items: List[T], page: int, limit: int, total: int):
        self.items = items
        self.page = page
        self.limit = limit
        self.total = total
        self.total_pages = (total + limit - 1) // limit
        self.has_next = page < self.total_pages
        self.has_prev = page > 1
    
    def to_dict(self) -> dict:
        return {
            "data": self.items,
            "pagination": {
                "page": self.page,
                "limit": self.limit,
                "total": self.total,
                "total_pages": self.total_pages,
                "has_next": self.has_next,
                "has_prev": self.has_prev
            }
        }

def paginate(items: list, page: int, limit: int) -> PaginatedResult:
    start = (page - 1) * limit
    end = start + limit
    return PaginatedResult(
        items=items[start:end],
        page=page,
        limit=limit,
        total=len(items)
    )

# Example
all_users = [{"id": i, "name": f"user_{i}"} for i in range(1, 101)]
result = paginate(all_users, page=2, limit=10)
print(result.to_dict())
```

---

## 2. Hash Maps (Dictionaries)

### How HashMaps Work Internally

A HashMap stores key-value pairs using a **hash function**:
1. Hash the key → integer index
2. Store value at that index in an array
3. Handle collisions (two keys hash to same index)

This gives O(1) average-case reads and writes.

```python
import time
from collections import defaultdict, Counter

# Backend Use Case 1: In-memory session store
class SessionStore:
    """Mimics how Redis stores sessions — O(1) read/write."""
    
    def __init__(self):
        self._store: dict = {}           # session_id → session_data
        self._expiry: dict = {}          # session_id → expiry timestamp
    
    def set(self, session_id: str, data: dict, ttl_seconds: int = 3600):
        self._store[session_id] = data
        self._expiry[session_id] = time.time() + ttl_seconds
    
    def get(self, session_id: str) -> dict | None:
        if session_id not in self._store:
            return None
        if time.time() > self._expiry[session_id]:
            self.delete(session_id)
            return None
        return self._store[session_id]
    
    def delete(self, session_id: str):
        self._store.pop(session_id, None)
        self._expiry.pop(session_id, None)

session_store = SessionStore()
session_store.set("sess_abc123", {"user_id": 1, "role": "admin"}, ttl_seconds=3600)
print(session_store.get("sess_abc123"))  # {'user_id': 1, 'role': 'admin'}


# Backend Use Case 2: Rate limiting counter
class RateLimiter:
    """Track requests per user — O(1) per check."""
    
    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window = window_seconds
        self._requests: dict = defaultdict(list)  # user_id → [timestamps]
    
    def is_allowed(self, user_id: str) -> bool:
        now = time.time()
        window_start = now - self.window
        
        # Remove old timestamps outside the window
        self._requests[user_id] = [
            t for t in self._requests[user_id]
            if t > window_start
        ]
        
        if len(self._requests[user_id]) >= self.max_requests:
            return False
        
        self._requests[user_id].append(now)
        return True

limiter = RateLimiter(max_requests=5, window_seconds=60)
for i in range(7):
    allowed = limiter.is_allowed("user_123")
    print(f"Request {i+1}: {'✓ allowed' if allowed else '✗ blocked'}")
```

---

## 3. Stack

### How It Works
LIFO — Last In, First Out. Like a stack of plates.

```python
from collections import deque

class RequestCallStack:
    """
    Tracks middleware execution order.
    Real use: distributed tracing (like what Datadog/Jaeger do).
    """
    
    def __init__(self):
        self._stack: deque = deque()
    
    def enter(self, middleware_name: str):
        self._stack.append({"name": middleware_name, "start": time.time()})
        print(f"  {'  ' * (len(self._stack)-1)}→ Entering {middleware_name}")
    
    def exit(self):
        if self._stack:
            frame = self._stack.pop()
            elapsed = (time.time() - frame["start"]) * 1000
            print(f"  {'  ' * len(self._stack)}← Exiting {frame['name']} ({elapsed:.2f}ms)")

# Simulating middleware stack
stack = RequestCallStack()
stack.enter("AuthMiddleware")
stack.enter("RateLimitMiddleware")
stack.enter("LoggingMiddleware")
stack.enter("RouteHandler")
stack.exit()  # RouteHandler
stack.exit()  # LoggingMiddleware
stack.exit()  # RateLimitMiddleware
stack.exit()  # AuthMiddleware
```

---

## 4. Queue

### Backend Use: Job Processing, Message Queues

FIFO — First In, First Out. Like a line at a bank.

```python
from collections import deque
import threading
from typing import Callable, Any

class JobQueue:
    """
    Simple in-memory job queue.
    In production: replace with Redis Queue, Celery, or Kafka.
    """
    
    def __init__(self):
        self._queue: deque = deque()
        self._lock = threading.Lock()
    
    def enqueue(self, job: dict):
        with self._lock:
            self._queue.append(job)
            print(f"[Queue] Job enqueued: {job['name']} | Queue size: {len(self._queue)}")
    
    def dequeue(self) -> dict | None:
        with self._lock:
            if self._queue:
                job = self._queue.popleft()
                print(f"[Queue] Job dequeued: {job['name']}")
                return job
            return None
    
    def size(self) -> int:
        return len(self._queue)

# Simulate: email sending queue
email_queue = JobQueue()
email_queue.enqueue({"name": "send_welcome_email", "to": "user@example.com"})
email_queue.enqueue({"name": "send_password_reset", "to": "other@example.com"})
email_queue.enqueue({"name": "send_invoice", "to": "billing@example.com"})

# Worker processes jobs one by one
while email_queue.size() > 0:
    job = email_queue.dequeue()
    print(f"  Processing: {job}")
```

---

## 5. Trees

### Binary Search Tree — How DB Indexes Work

Database indexes (B-Trees) are trees that make `WHERE id = 5` run in O(log n) instead of O(n).

```python
class TreeNode:
    def __init__(self, key: int, value: any):
        self.key = key
        self.value = value
        self.left: 'TreeNode' = None
        self.right: 'TreeNode' = None

class BinarySearchTree:
    """
    Simplified model of how database indexes work.
    Real DBs use B+ Trees, but concept is identical.
    """
    
    def __init__(self):
        self.root: TreeNode = None
    
    def insert(self, key: int, value: any):
        if not self.root:
            self.root = TreeNode(key, value)
        else:
            self._insert(self.root, key, value)
    
    def _insert(self, node: TreeNode, key: int, value: any):
        if key < node.key:
            if node.left is None:
                node.left = TreeNode(key, value)
            else:
                self._insert(node.left, key, value)
        elif key > node.key:
            if node.right is None:
                node.right = TreeNode(key, value)
            else:
                self._insert(node.right, key, value)
        else:
            node.value = value  # Update existing
    
    def search(self, key: int) -> any:
        """O(log n) search — this is why DB indexes are fast."""
        return self._search(self.root, key)
    
    def _search(self, node: TreeNode, key: int) -> any:
        if node is None:
            return None
        if key == node.key:
            return node.value
        elif key < node.key:
            return self._search(node.left, key)
        else:
            return self._search(node.right, key)

# Simulating a DB index on user IDs
index = BinarySearchTree()
users = [(5, "vamsi"), (3, "alice"), (8, "bob"), (1, "charlie"), (4, "dave")]
for uid, name in users:
    index.insert(uid, name)

print(index.search(3))  # alice — O(log n) lookup!
print(index.search(9))  # None — not found
```

---

## 6. Heap — Priority Queue

### Backend Use: Task Scheduling, Alerts

```python
import heapq
from dataclasses import dataclass, field

@dataclass(order=True)
class Task:
    priority: int           # Lower = higher priority
    created_at: float = field(compare=False)
    name: str = field(compare=False)
    data: dict = field(compare=False)

class PriorityTaskQueue:
    """
    Process critical tasks before non-critical ones.
    Used in notification systems, job schedulers.
    """
    
    def __init__(self):
        self._heap: list = []
    
    def push(self, name: str, priority: int, data: dict):
        task = Task(
            priority=priority,
            created_at=time.time(),
            name=name,
            data=data
        )
        heapq.heappush(self._heap, task)
        print(f"Added task '{name}' with priority {priority}")
    
    def pop(self) -> Task | None:
        if self._heap:
            return heapq.heappop(self._heap)
        return None
    
    def size(self) -> int:
        return len(self._heap)

queue = PriorityTaskQueue()
queue.push("send_newsletter", priority=10, data={})      # Low priority
queue.push("send_password_reset", priority=1, data={})   # HIGH priority
queue.push("send_weekly_report", priority=8, data={})
queue.push("send_2fa_code", priority=1, data={})         # HIGH priority

print("\nProcessing order:")
while queue.size() > 0:
    task = queue.pop()
    print(f"  Processing: {task.name} (priority: {task.priority})")
```

---

## 7. Graph — Social Networks & Routing

```python
from collections import defaultdict, deque
from typing import List, Optional

class Graph:
    """
    Directed graph — models: follower networks, dependencies, workflows.
    Undirected: friendship networks, network topology.
    """
    
    def __init__(self, directed: bool = True):
        self.directed = directed
        self._adjacency: dict = defaultdict(set)
    
    def add_edge(self, from_node: str, to_node: str):
        self._adjacency[from_node].add(to_node)
        if not self.directed:
            self._adjacency[to_node].add(from_node)
    
    def get_neighbors(self, node: str) -> set:
        return self._adjacency[node]
    
    def bfs(self, start: str) -> List[str]:
        """Breadth-First Search — finds shortest path, used in social networks."""
        visited = set()
        queue = deque([start])
        result = []
        
        while queue:
            node = queue.popleft()
            if node not in visited:
                visited.add(node)
                result.append(node)
                queue.extend(self._adjacency[node] - visited)
        
        return result
    
    def get_mutual_friends(self, user_a: str, user_b: str) -> set:
        """LinkedIn's 'mutual connections' feature."""
        return self._adjacency[user_a] & self._adjacency[user_b]
    
    def get_followers_of_followers(self, user: str) -> set:
        """Twitter's 'people you might know' suggestions."""
        second_degree = set()
        for follower in self._adjacency[user]:
            second_degree |= self._adjacency[follower]
        return second_degree - self._adjacency[user] - {user}

# Social network example
social = Graph(directed=False)
social.add_edge("vamsi", "alice")
social.add_edge("vamsi", "bob")
social.add_edge("alice", "charlie")
social.add_edge("bob", "charlie")
social.add_edge("alice", "dave")

print("Mutual friends:", social.get_mutual_friends("vamsi", "charlie"))
print("People you may know:", social.get_followers_of_followers("vamsi"))
```

---

## 8. Trie — Autocomplete & URL Routing

```python
class TrieNode:
    def __init__(self):
        self.children: dict = {}
        self.is_end: bool = False
        self.data: dict = None  # Store route handler or metadata

class Trie:
    """
    Used for: autocomplete, URL routing, IP routing tables.
    FastAPI and Flask both use trie-like structures for routing.
    """
    
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word: str, data: dict = None):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
        node.data = data
    
    def search(self, word: str) -> bool:
        node = self._traverse(word)
        return node is not None and node.is_end
    
    def autocomplete(self, prefix: str) -> List[str]:
        """Return all words starting with prefix."""
        node = self._traverse(prefix)
        if not node:
            return []
        
        results = []
        self._dfs(node, prefix, results)
        return results
    
    def _traverse(self, text: str) -> Optional[TrieNode]:
        node = self.root
        for char in text:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
    
    def _dfs(self, node: TrieNode, current: str, results: list):
        if node.is_end:
            results.append(current)
        for char, child in node.children.items():
            self._dfs(child, current + char, results)

# Search autocomplete
search_trie = Trie()
terms = ["backend", "backpressure", "database", "datadog", "docker", "django"]
for term in terms:
    search_trie.insert(term)

print(search_trie.autocomplete("back"))   # ['backend', 'backpressure']
print(search_trie.autocomplete("da"))     # ['database', 'datadog']
print(search_trie.autocomplete("d"))      # All 'docker', 'django', 'database', 'datadog'
```

---

## 📝 Data Structure Cheat Sheet

| Structure | Time Complexity | Backend Use Case |
|-----------|----------------|-----------------|
| Array/List | O(1) index, O(n) search | Pagination, batch data |
| HashMap | O(1) average read/write | Sessions, caching, rate limiting |
| Stack | O(1) push/pop | Call stacks, undo history |
| Queue | O(1) enqueue/dequeue | Job queues, message processing |
| BST | O(log n) search | DB index simulation |
| Heap | O(log n) insert, O(1) min | Priority queues, schedulers |
| Graph | O(V+E) traversal | Social networks, routing |
| Trie | O(m) search (m=length) | Autocomplete, URL routing |

**Next:** [04 - Algorithms →](../04_algorithms/README.md)
