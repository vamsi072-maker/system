# 09 — Message Queues: Kafka & RabbitMQ

> Message queues decouple your services, prevent data loss, and let you process millions of events without crashing.

---

## 🧠 Why Message Queues?

### Without Queue (Tight Coupling)
```
User registers → API calls Email Service (synchronously)
  → Email service is down? User registration FAILS.
  → Email service is slow? User waits 5 extra seconds.
  → Spike of 10,000 registrations? Email service dies.
```

### With Queue (Decoupled)
```
User registers → API publishes event to queue → Returns "201 Created" immediately
  → Email worker picks up event (whenever it's ready)
  → Email service down? Events wait in queue
  → Spike of 10,000? Workers process at their own pace
```

---

## 1. Kafka — Distributed Event Streaming

### Mental Model

```
Kafka is like a commit log:
- Messages are written to ordered, immutable log files called partitions
- Messages are kept for a configurable retention period (e.g., 7 days)
- Multiple consumers can read the same messages independently
- Each partition maintains its own offset (position pointer)

Used by: LinkedIn (created it), Uber, Netflix, Airbnb, Stripe
Scale: 1+ trillion messages per day at LinkedIn
```

```python
# pip install aiokafka

import asyncio
import json
from aiokafka import AIOKafkaProducer, AIOKafkaConsumer
from dataclasses import dataclass, asdict
from typing import Callable, Any
from datetime import datetime
import uuid

# ─────────────────────────────────────────
# Event Schema — Always use typed events
# ─────────────────────────────────────────

@dataclass
class Event:
    event_id: str
    event_type: str
    version: str
    timestamp: str
    payload: dict
    
    @classmethod
    def create(cls, event_type: str, payload: dict) -> 'Event':
        return cls(
            event_id=str(uuid.uuid4()),
            event_type=event_type,
            version="1.0",
            timestamp=datetime.utcnow().isoformat(),
            payload=payload
        )
    
    def to_json(self) -> bytes:
        return json.dumps(asdict(self)).encode("utf-8")
    
    @classmethod
    def from_json(cls, data: bytes) -> 'Event':
        d = json.loads(data.decode("utf-8"))
        return cls(**d)

# ─────────────────────────────────────────
# Kafka Producer
# ─────────────────────────────────────────

class EventProducer:
    """
    Publishes events to Kafka topics.
    Producers send to a topic. Kafka distributes across partitions.
    """
    
    def __init__(self, bootstrap_servers: str = "localhost:9092"):
        self.bootstrap_servers = bootstrap_servers
        self._producer: AIOKafkaProducer = None
    
    async def start(self):
        self._producer = AIOKafkaProducer(
            bootstrap_servers=self.bootstrap_servers,
            value_serializer=lambda v: v,
            acks="all",                  # Wait for ALL replicas to acknowledge
            enable_idempotence=True,     # Exactly-once delivery
            compression_type="gzip",
            max_batch_size=16384,        # Batch small messages together
            linger_ms=5                  # Wait 5ms to batch
        )
        await self._producer.start()
        print("Kafka producer started")
    
    async def stop(self):
        if self._producer:
            await self._producer.stop()
    
    async def publish(self, topic: str, event: Event, key: str = None):
        """Publish event to a topic. Key determines which partition."""
        await self._producer.send_and_wait(
            topic=topic,
            value=event.to_json(),
            key=key.encode() if key else None
        )
        print(f"[Producer] Published: {event.event_type} to topic '{topic}'")
    
    async def publish_user_event(self, event_type: str, user_id: int, data: dict):
        """Helper for user-related events."""
        event = Event.create(event_type, {
            "user_id": user_id,
            **data
        })
        # Use user_id as key → same user events go to same partition (ordering)
        await self.publish("user.events", event, key=str(user_id))

# ─────────────────────────────────────────
# Kafka Consumer
# ─────────────────────────────────────────

class EventConsumer:
    """
    Consumes events from Kafka topics.
    Consumer groups: multiple instances share the work.
    Each partition is consumed by exactly ONE instance in a group.
    """
    
    def __init__(
        self,
        topics: list,
        group_id: str,
        bootstrap_servers: str = "localhost:9092"
    ):
        self.topics = topics
        self.group_id = group_id
        self.bootstrap_servers = bootstrap_servers
        self._consumer: AIOKafkaConsumer = None
        self._handlers: dict[str, Callable] = {}
    
    def on(self, event_type: str):
        """Decorator to register event handlers."""
        def decorator(func: Callable):
            self._handlers[event_type] = func
            return func
        return decorator
    
    async def start(self):
        self._consumer = AIOKafkaConsumer(
            *self.topics,
            bootstrap_servers=self.bootstrap_servers,
            group_id=self.group_id,
            auto_offset_reset="earliest",    # Start from beginning if new group
            enable_auto_commit=False,         # Manual commits for reliability
            max_poll_records=100
        )
        await self._consumer.start()
        print(f"Consumer '{self.group_id}' started, subscribed to {self.topics}")
    
    async def run(self):
        """Main consumption loop."""
        try:
            async for msg in self._consumer:
                try:
                    event = Event.from_json(msg.value)
                    handler = self._handlers.get(event.event_type)
                    
                    if handler:
                        await handler(event)
                    else:
                        print(f"[Consumer] No handler for event: {event.event_type}")
                    
                    # Commit AFTER processing (at-least-once delivery)
                    await self._consumer.commit()
                
                except Exception as e:
                    print(f"[Consumer] Error processing message: {e}")
                    # In production: send to dead-letter topic
        finally:
            await self._consumer.stop()


# ─────────────────────────────────────────
# Example: Event-Driven User System
# ─────────────────────────────────────────

async def demo_kafka():
    producer = EventProducer()
    await producer.start()
    
    # Consumer for email notifications
    email_consumer = EventConsumer(
        topics=["user.events"],
        group_id="email-notification-service"
    )
    
    @email_consumer.on("user.registered")
    async def send_welcome_email(event: Event):
        print(f"[Email] Sending welcome email to user {event.payload['user_id']}")
        # await email_service.send_welcome(event.payload['email'])
    
    @email_consumer.on("user.password_reset_requested")
    async def send_reset_email(event: Event):
        print(f"[Email] Sending reset email to {event.payload['email']}")
    
    # Analytics consumer — reads SAME events independently
    analytics_consumer = EventConsumer(
        topics=["user.events"],
        group_id="analytics-service"
    )
    
    @analytics_consumer.on("user.registered")
    async def track_signup(event: Event):
        print(f"[Analytics] Tracking signup for user {event.payload['user_id']}")
    
    # Publish events
    await producer.publish_user_event("user.registered", 1, {
        "email": "vamsi@example.com",
        "username": "vamsi"
    })
    
    await producer.stop()
```

---

## 2. RabbitMQ — Message Broker

### Kafka vs RabbitMQ

| | Kafka | RabbitMQ |
|--|-------|----------|
| Model | Log-based | Queue-based |
| Message retention | Days/weeks | Until consumed |
| Ordering | Per partition | Per queue |
| Use case | Event streaming, analytics | Task queues, RPC |
| Throughput | Millions/sec | ~50K/sec |
| Consumer groups | Yes | Exchange + binding |

```python
# pip install aio-pika

import asyncio
import aio_pika
import json
from typing import Callable

class TaskQueue:
    """
    RabbitMQ for background task processing.
    Think: Celery, but simpler.
    """
    
    EXCHANGE = "backend_tasks"
    
    def __init__(self, amqp_url: str = "amqp://guest:guest@localhost/"):
        self.amqp_url = amqp_url
        self._connection = None
        self._channel = None
    
    async def connect(self):
        self._connection = await aio_pika.connect_robust(self.amqp_url)
        self._channel = await self._connection.channel()
        await self._channel.set_qos(prefetch_count=1)  # One job at a time per worker
    
    async def publish(self, queue_name: str, payload: dict, priority: int = 0):
        """Send a task to the queue."""
        await self._channel.declare_queue(
            queue_name,
            durable=True,          # Queue survives broker restart
            arguments={"x-max-priority": 10}
        )
        
        message = aio_pika.Message(
            body=json.dumps(payload).encode(),
            delivery_mode=aio_pika.DeliveryMode.PERSISTENT,  # Survives restart
            priority=priority
        )
        
        await self._channel.default_exchange.publish(message, routing_key=queue_name)
        print(f"[RabbitMQ] Task published to '{queue_name}': {payload}")
    
    async def consume(self, queue_name: str, handler: Callable, workers: int = 3):
        """Start consuming tasks from a queue."""
        queue = await self._channel.declare_queue(queue_name, durable=True)
        
        async def process_message(message: aio_pika.IncomingMessage):
            async with message.process(ignore_processed=True):
                try:
                    payload = json.loads(message.body.decode())
                    await handler(payload)
                    # Message is auto-acknowledged on success
                except Exception as e:
                    print(f"[RabbitMQ] Handler failed: {e}")
                    await message.nack(requeue=False)  # Send to dead-letter queue
        
        await queue.consume(process_message)
        print(f"[RabbitMQ] Worker listening on '{queue_name}'")
    
    async def close(self):
        await self._connection.close()


# ─────────────────────────────────────────
# Worker Tasks
# ─────────────────────────────────────────

async def process_email_task(payload: dict):
    print(f"[Worker] Sending email to {payload['to']}: {payload['subject']}")
    # await smtp_client.send(...)
    await asyncio.sleep(0.5)  # Simulate work
    print(f"[Worker] Email sent!")

async def process_image_resize(payload: dict):
    print(f"[Worker] Resizing image {payload['image_url']} to {payload['size']}")
    await asyncio.sleep(1)  # Simulate work
    print(f"[Worker] Image processed!")

async def demo_rabbitmq():
    queue = TaskQueue()
    await queue.connect()
    
    # Start workers
    asyncio.create_task(queue.consume("email_tasks", process_email_task))
    asyncio.create_task(queue.consume("image_tasks", process_image_resize))
    
    # Publish tasks
    await queue.publish("email_tasks", {
        "to": "user@example.com",
        "subject": "Welcome!",
        "body": "Thanks for signing up."
    })
    
    await queue.publish("image_tasks", {
        "image_url": "s3://bucket/original.jpg",
        "size": "200x200"
    }, priority=5)  # Higher priority
    
    await asyncio.sleep(3)
    await queue.close()
```

---

## 📝 When to Use What

```
Kafka → Event streaming, audit logs, analytics, event sourcing
  "Something happened" → many consumers react independently

RabbitMQ → Task queues, background jobs, work distribution
  "Do this job" → one worker picks it up and processes it

Both guarantee:
  ✅ No data loss (persistence)
  ✅ Retry on failure
  ✅ Horizontal scaling of consumers
  ✅ Decoupling of producers and consumers
```

**Next:** [10 - System Design →](../10_system_design/README.md)
