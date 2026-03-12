# 11 — Distributed Systems

> Distributed systems are hard. Everything that can fail, will fail. Your job is to design systems that survive failure gracefully.

---

## 1. CAP Theorem

```
CAP Theorem: In a distributed system, you can only guarantee TWO of:
  C — Consistency: Every read returns the most recent write
  A — Availability: Every request gets a response (no errors)
  P — Partition Tolerance: System works even when network partitions occur

Network partitions WILL happen → you MUST choose P.
So really: CP or AP.

CP (Consistency + Partition Tolerance):
  → HBase, Zookeeper, MongoDB (with strong consistency mode)
  → Choose when: banking, inventory, anything where stale data is dangerous

AP (Availability + Partition Tolerance):
  → Cassandra, DynamoDB (eventual consistency), CouchDB
  → Choose when: social feeds, product catalogs, where eventual consistency is OK

Example:
  Banking: CP — you'd rather the ATM be unavailable than show wrong balance
  Social feed: AP — better to show slightly stale feed than return error
```

---

## 2. Fault Tolerance

### Circuit Breaker Pattern

```python
import asyncio
import time
from enum import Enum
from typing import Callable, Any

class CircuitState(Enum):
    CLOSED = "closed"       # Normal operation — requests pass through
    OPEN = "open"           # Service is failing — reject requests immediately
    HALF_OPEN = "half_open" # Testing if service recovered

class CircuitBreaker:
    """
    Without circuit breaker:
    → ServiceB is down
    → ServiceA keeps retrying (500ms each)
    → ServiceA's thread pool fills up
    → ServiceA becomes slow/unresponsive
    → Cascading failure takes down the entire system
    
    With circuit breaker:
    → ServiceB is down
    → After 5 failures: circuit OPENS
    → ServiceA fails fast (< 1ms) — no waiting
    → After 60s: circuit goes HALF_OPEN to test recovery
    → ServiceB recovered → circuit CLOSES
    """
    
    def __init__(
        self,
        name: str,
        failure_threshold: int = 5,
        recovery_timeout: int = 60,
        success_threshold: int = 2
    ):
        self.name = name
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.success_threshold = success_threshold
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = 0
    
    async def call(self, func: Callable, *args, **kwargs) -> Any:
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = CircuitState.HALF_OPEN
                print(f"[{self.name}] Circuit HALF_OPEN — testing recovery")
            else:
                raise Exception(f"[{self.name}] Circuit is OPEN — failing fast")
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        self.failure_count = 0
        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.success_threshold:
                self.state = CircuitState.CLOSED
                self.success_count = 0
                print(f"[{self.name}] Circuit CLOSED — service recovered")
    
    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            print(f"[{self.name}] Circuit OPEN — too many failures ({self.failure_count})")

# Usage
payment_circuit = CircuitBreaker("payment-service", failure_threshold=3)

async def call_payment_service(amount: float) -> dict:
    # Simulate payment service
    if amount > 1000:
        raise Exception("Payment service error")
    return {"status": "success", "amount": amount}

async def process_payment(amount: float) -> dict:
    try:
        return await payment_circuit.call(call_payment_service, amount)
    except Exception as e:
        print(f"Payment failed: {e}")
        return {"status": "failed", "fallback": "retry_later"}
```

### Retry with Exponential Backoff

```python
import asyncio
import random

async def retry_with_backoff(
    func: Callable,
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    exponential_base: float = 2.0,
    jitter: bool = True
) -> Any:
    """
    Exponential backoff with jitter — AWS and Google Cloud SDK pattern.
    
    Why jitter? Without it, all retrying clients retry at the same time
    → thundering herd hits your recovering server.
    Jitter randomizes retry timing → spreads the load.
    
    Backoff: 1s → 2s → 4s → 8s → 16s...
    With jitter: 0.7s → 1.3s → 3.8s → 7.2s...
    """
    last_exception = None
    
    for attempt in range(max_retries + 1):
        try:
            return await func()
        except Exception as e:
            last_exception = e
            
            if attempt == max_retries:
                break
            
            delay = min(base_delay * (exponential_base ** attempt), max_delay)
            if jitter:
                delay = delay * (0.5 + random.random() * 0.5)
            
            print(f"Attempt {attempt + 1} failed: {e}. Retrying in {delay:.2f}s...")
            await asyncio.sleep(delay)
    
    raise last_exception
```

---

## 3. Event-Driven Architecture

```python
"""
Event-Driven Architecture (EDA):

Services communicate via events, not direct calls.
Each service is independent — knows nothing about others.

Traditional (synchronous):
  OrderService → calls → InventoryService → calls → NotificationService
  Problem: tight coupling, cascading failures

Event-Driven:
  OrderService → publishes "order.created" event
  InventoryService → listens, reserves stock
  NotificationService → listens, sends email
  AnalyticsService → listens, updates metrics
  
  Services are independent. Any can be down without affecting others.
"""

from dataclasses import dataclass
from typing import Callable, Dict, List
import asyncio

class EventBus:
    """
    In-process event bus (for single-service use).
    In production: replace with Kafka or RabbitMQ.
    """
    
    def __init__(self):
        self._subscribers: Dict[str, List[Callable]] = {}
    
    def subscribe(self, event_type: str, handler: Callable):
        if event_type not in self._subscribers:
            self._subscribers[event_type] = []
        self._subscribers[event_type].append(handler)
    
    async def publish(self, event_type: str, payload: dict):
        handlers = self._subscribers.get(event_type, [])
        tasks = [handler(payload) for handler in handlers]
        await asyncio.gather(*tasks, return_exceptions=True)

# Example: E-commerce order flow
event_bus = EventBus()

@dataclass
class OrderService:
    event_bus: EventBus
    
    async def place_order(self, user_id: int, items: list, total: float) -> dict:
        # 1. Validate and create order
        order = {"id": 12345, "user_id": user_id, "items": items, "total": total}
        print(f"[OrderService] Order created: {order['id']}")
        
        # 2. Publish event — don't call other services directly
        await self.event_bus.publish("order.created", order)
        
        return order

# Each service subscribes independently
async def handle_order_for_inventory(order: dict):
    print(f"[InventoryService] Reserving stock for order {order['id']}")

async def handle_order_for_notifications(order: dict):
    print(f"[NotificationService] Sending confirmation for order {order['id']}")

async def handle_order_for_analytics(order: dict):
    print(f"[AnalyticsService] Recording sale of ${order['total']}")

event_bus.subscribe("order.created", handle_order_for_inventory)
event_bus.subscribe("order.created", handle_order_for_notifications)
event_bus.subscribe("order.created", handle_order_for_analytics)
```

---

## 4. Saga Pattern — Distributed Transactions

```python
"""
Problem: Order placement touches 4 services.
  1. Reserve inventory
  2. Charge payment
  3. Create shipment
  4. Send notification
  
If step 3 fails, we need to UNDO steps 1 and 2.
You can't use a database transaction across services!

Solution: SAGA Pattern
Each step has a compensating action (undo).
If step N fails → run compensating actions for steps N-1 down to 1.
"""

class SagaStep:
    def __init__(self, name: str, action: Callable, compensate: Callable):
        self.name = name
        self.action = action
        self.compensate = compensate

class SagaOrchestrator:
    def __init__(self, steps: list[SagaStep]):
        self.steps = steps
    
    async def execute(self, context: dict) -> dict:
        completed = []
        
        for step in self.steps:
            try:
                print(f"[Saga] Executing: {step.name}")
                result = await step.action(context)
                context.update(result)
                completed.append(step)
                print(f"[Saga] ✓ Completed: {step.name}")
            except Exception as e:
                print(f"[Saga] ✗ Failed at: {step.name} — {e}")
                await self._compensate(completed, context)
                raise
        
        return context
    
    async def _compensate(self, completed: list[SagaStep], context: dict):
        print("[Saga] Starting compensation...")
        for step in reversed(completed):
            try:
                await step.compensate(context)
                print(f"[Saga] ↩ Compensated: {step.name}")
            except Exception as e:
                print(f"[Saga] ✗ Compensation failed for: {step.name} — {e}")

# Example usage
async def reserve_inventory(ctx):
    print(f"  → Reserving items for order")
    return {"reservation_id": "res_123"}

async def cancel_reservation(ctx):
    print(f"  → Canceling reservation {ctx.get('reservation_id')}")

async def charge_payment(ctx):
    print(f"  → Charging payment")
    return {"payment_id": "pay_456"}

async def refund_payment(ctx):
    print(f"  → Refunding payment {ctx.get('payment_id')}")

async def create_shipment(ctx):
    raise Exception("Shipping service unavailable!")  # This will fail

async def cancel_shipment(ctx):
    print(f"  → Canceling shipment")

order_saga = SagaOrchestrator([
    SagaStep("Reserve Inventory", reserve_inventory, cancel_reservation),
    SagaStep("Charge Payment", charge_payment, refund_payment),
    SagaStep("Create Shipment", create_shipment, cancel_shipment),
])
```

---

## 📝 Distributed Systems Principles

```
1. Design for failure — any node can fail at any time
2. Idempotency — retrying the same request should be safe
3. Eventual consistency — accept that data may be briefly stale
4. Use timeouts — never wait forever for a service response
5. Circuit breakers — fail fast, don't cascade failures
6. Observability — logs, metrics, traces (the three pillars)
7. Backpressure — don't let fast producers overwhelm slow consumers
```

**Next:** [12 - Microservices →](../12_microservices/README.md)
