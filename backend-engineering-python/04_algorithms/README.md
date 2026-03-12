# 04 — Algorithms for Backend Engineering

> Backend engineers don't just solve LeetCode — they apply algorithms to build fast, scalable systems.

---

## 1. Searching Algorithms

### Binary Search — The O(log n) Power

```python
from typing import List, Optional
import bisect

def binary_search(arr: List[int], target: int) -> int:
    """O(log n) search in sorted array. Used for: log file search, version lookup."""
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

# Real backend use: find which log file contains a timestamp
def find_log_file(log_timestamps: List[int], query_time: int) -> int:
    """Binary search to find which log file contains a given timestamp."""
    idx = bisect.bisect_right(log_timestamps, query_time) - 1
    return max(0, idx)

log_files_start = [1000, 2000, 3000, 4000, 5000]  # timestamp of first entry
print(find_log_file(log_files_start, 2500))  # Returns 1 (file starting at 2000)
```

---

## 2. Sorting Algorithms

### Why Backend Engineers Care About Sorting

```python
import time
from functools import cmp_to_key

# Python's built-in sort is Timsort — O(n log n) worst case
# But you need to know HOW to sort complex objects

# Sort users by multiple criteria (real API use case)
users = [
    {"id": 3, "name": "charlie", "score": 85, "created_at": 1000},
    {"id": 1, "name": "alice",   "score": 92, "created_at": 3000},
    {"id": 2, "name": "bob",     "score": 85, "created_at": 2000},
]

# Sort by score DESC, then by created_at ASC (tiebreaker)
sorted_users = sorted(
    users,
    key=lambda u: (-u["score"], u["created_at"])
)
print("Leaderboard:", [(u["name"], u["score"]) for u in sorted_users])
# [('alice', 92), ('bob', 85), ('charlie', 85)]

# External sort — when data is too large to fit in memory
def external_sort_simulation(file_chunks: List[List[int]]) -> List[int]:
    """
    Used when sorting TBs of logs or records.
    Sort each chunk in memory, then merge.
    """
    import heapq
    sorted_chunks = [sorted(chunk) for chunk in file_chunks]
    return list(heapq.merge(*sorted_chunks))

chunks = [[5, 2, 8], [1, 9, 3], [4, 7, 6]]
print(external_sort_simulation(chunks))  # [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

## 3. Graph Algorithms

### Dijkstra's Algorithm — Shortest Path

```python
import heapq
from typing import Dict, Tuple

class ServiceMesh:
    """
    Models microservice network where each edge has a latency cost.
    Dijkstra finds the lowest-latency path between services.
    """
    
    def __init__(self):
        self.graph: Dict[str, List[Tuple[str, int]]] = {}
    
    def add_service(self, name: str):
        self.graph[name] = []
    
    def add_connection(self, from_svc: str, to_svc: str, latency_ms: int):
        self.graph[from_svc].append((to_svc, latency_ms))
    
    def find_fastest_path(self, start: str, end: str) -> Tuple[int, List[str]]:
        """Dijkstra's algorithm — O((V + E) log V)"""
        distances = {node: float('inf') for node in self.graph}
        distances[start] = 0
        previous = {node: None for node in self.graph}
        pq = [(0, start)]  # (cost, node)
        
        while pq:
            current_dist, current = heapq.heappop(pq)
            
            if current_dist > distances[current]:
                continue
            
            if current == end:
                break
            
            for neighbor, weight in self.graph.get(current, []):
                distance = current_dist + weight
                if distance < distances[neighbor]:
                    distances[neighbor] = distance
                    previous[neighbor] = current
                    heapq.heappush(pq, (distance, neighbor))
        
        # Reconstruct path
        path = []
        node = end
        while node:
            path.append(node)
            node = previous[node]
        path.reverse()
        
        return distances[end], path

mesh = ServiceMesh()
for svc in ["gateway", "auth", "users", "posts", "database"]:
    mesh.add_service(svc)

mesh.add_connection("gateway", "auth", 5)
mesh.add_connection("gateway", "users", 10)
mesh.add_connection("auth", "users", 3)
mesh.add_connection("users", "database", 8)
mesh.add_connection("posts", "database", 6)
mesh.add_connection("auth", "posts", 15)

latency, path = mesh.find_fastest_path("gateway", "database")
print(f"Fastest path: {' → '.join(path)} ({latency}ms)")
```

---

## 4. Dynamic Programming

### Memoization — The Backend Caching Pattern

```python
from functools import lru_cache
import time

# DP with memoization — avoid recomputing expensive results
class PricingEngine:
    """
    Computes subscription prices with discounts.
    Real use: discount calculation engines at Stripe, Shopify.
    """
    
    def __init__(self):
        self._cache: dict = {}
    
    def calculate_price(self, base_price: float, discount_tiers: tuple, quantity: int) -> float:
        """
        discount_tiers: ((min_qty, discount_pct), ...)
        Memoize because same inputs always produce same output.
        """
        cache_key = (base_price, discount_tiers, quantity)
        if cache_key in self._cache:
            return self._cache[cache_key]
        
        applicable_discount = 0
        for min_qty, discount in discount_tiers:
            if quantity >= min_qty:
                applicable_discount = discount
        
        price = base_price * quantity * (1 - applicable_discount / 100)
        self._cache[cache_key] = price
        return price

pricing = PricingEngine()
tiers = ((1, 0), (10, 5), (50, 10), (100, 15))  # qty → discount %
print(f"5 items: ${pricing.calculate_price(9.99, tiers, 5):.2f}")
print(f"50 items: ${pricing.calculate_price(9.99, tiers, 50):.2f}")
print(f"100 items: ${pricing.calculate_price(9.99, tiers, 100):.2f}")


# Classic DP: Knapsack — used in resource allocation
def allocate_resources(tasks: List[dict], memory_limit: int) -> List[dict]:
    """
    Given a list of tasks (each with memory cost and priority score),
    select tasks that maximize total priority within memory limit.
    Used in: job schedulers, cloud resource allocation (AWS Lambda).
    """
    n = len(tasks)
    # dp[i][w] = max priority with first i tasks and w MB available
    dp = [[0] * (memory_limit + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        task = tasks[i - 1]
        mem = task["memory_mb"]
        priority = task["priority"]
        
        for w in range(memory_limit + 1):
            # Don't take this task
            dp[i][w] = dp[i-1][w]
            # Take this task if it fits
            if mem <= w:
                dp[i][w] = max(dp[i][w], dp[i-1][w - mem] + priority)
    
    # Backtrack to find which tasks were selected
    selected = []
    w = memory_limit
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i-1][w]:
            selected.append(tasks[i-1])
            w -= tasks[i-1]["memory_mb"]
    
    return selected

tasks = [
    {"name": "ml_training", "memory_mb": 512, "priority": 90},
    {"name": "image_resize", "memory_mb": 128, "priority": 40},
    {"name": "report_gen",   "memory_mb": 256, "priority": 70},
    {"name": "email_send",   "memory_mb": 64,  "priority": 30},
    {"name": "data_export",  "memory_mb": 384, "priority": 60},
]

selected = allocate_resources(tasks, memory_limit=512)
print("Selected tasks:", [t["name"] for t in selected])
```

---

## 5. Consistent Hashing — How Distributed Caches Work

```python
import hashlib
from bisect import bisect, insort

class ConsistentHashRing:
    """
    Used by Redis Cluster, Cassandra, DynamoDB for data distribution.
    When you add/remove a server, only ~1/n of keys need to move.
    Regular hashing: all keys move when server count changes.
    """
    
    def __init__(self, replicas: int = 150):
        self.replicas = replicas
        self.ring: List[int] = []
        self.nodes: Dict[int, str] = {}
    
    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def add_node(self, node: str):
        for i in range(self.replicas):
            h = self._hash(f"{node}:{i}")
            insort(self.ring, h)
            self.nodes[h] = node
        print(f"Added node: {node}")
    
    def remove_node(self, node: str):
        for i in range(self.replicas):
            h = self._hash(f"{node}:{i}")
            self.ring.remove(h)
            del self.nodes[h]
        print(f"Removed node: {node}")
    
    def get_node(self, key: str) -> str:
        if not self.ring:
            return None
        h = self._hash(key)
        idx = bisect(self.ring, h) % len(self.ring)
        return self.nodes[self.ring[idx]]

ring = ConsistentHashRing(replicas=100)
ring.add_node("cache-server-1")
ring.add_node("cache-server-2")
ring.add_node("cache-server-3")

test_keys = ["user:1", "user:2", "session:abc", "post:999", "product:42"]
for key in test_keys:
    node = ring.get_node(key)
    print(f"  '{key}' → {node}")

print("\nAfter adding server-4:")
ring.add_node("cache-server-4")
for key in test_keys:
    node = ring.get_node(key)
    print(f"  '{key}' → {node}")
```

---

## 📝 Algorithm Complexity Reference

| Algorithm | Time | Space | Backend Use |
|-----------|------|-------|------------|
| Binary Search | O(log n) | O(1) | Log search, version lookup |
| Merge Sort | O(n log n) | O(n) | External sorting of large datasets |
| BFS | O(V+E) | O(V) | Shortest path, social graph |
| Dijkstra | O((V+E) log V) | O(V) | Service mesh routing |
| DP (knapsack) | O(n×W) | O(n×W) | Resource allocation |
| Consistent Hashing | O(log n) | O(n) | Distributed cache/DB sharding |

**Next:** [05 - Backend Frameworks →](../05_backend_frameworks/README.md)
