# Project 3: Distributed Chat Application

> Real-time chat with WebSockets, Kafka for persistence, and Redis for horizontal scaling.

---

## Architecture

```
[Browser] ←WebSocket→ [API Server 1] ←→ [Redis Pub/Sub] ←→ [API Server 2] ←WebSocket→ [Browser]
                             ↓
                          [Kafka]
                             ↓
                    [Message Storage Worker]
                             ↓
                        [PostgreSQL]
```

Why this architecture?
- WebSocket connections are stateful — sticky to one server
- Redis pub/sub broadcasts messages across all servers
- Kafka persists messages durably and enables replay

---

## Key Code

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect, Depends
import redis.asyncio as aioredis
import json
import asyncio
from typing import Dict, Set

app = FastAPI()

class ConnectionManager:
    """
    Manages WebSocket connections per room.
    Each server instance has its own set of connections.
    Redis pub/sub bridges across instances.
    """
    
    def __init__(self):
        self.connections: Dict[str, Set[WebSocket]] = {}
        self.redis = None
    
    async def setup(self, redis_url: str):
        self.redis = aioredis.from_url(redis_url)
        # Subscribe to all room channels
        asyncio.create_task(self._listen_to_redis())
    
    async def connect(self, websocket: WebSocket, room_id: str, user_id: int):
        await websocket.accept()
        if room_id not in self.connections:
            self.connections[room_id] = set()
        self.connections[room_id].add(websocket)
        
        # Notify room of new user
        await self.broadcast_to_room(room_id, {
            "type": "user_joined",
            "user_id": user_id,
            "room_id": room_id
        })
    
    async def disconnect(self, websocket: WebSocket, room_id: str, user_id: int):
        self.connections[room_id].discard(websocket)
        await self.broadcast_to_room(room_id, {
            "type": "user_left",
            "user_id": user_id
        })
    
    async def broadcast_to_room(self, room_id: str, message: dict):
        """Publish to Redis → all servers get it → deliver to their clients."""
        await self.redis.publish(f"room:{room_id}", json.dumps(message))
    
    async def _listen_to_redis(self):
        """Listen for messages from Redis and deliver to local WebSocket connections."""
        pubsub = self.redis.pubsub()
        await pubsub.psubscribe("room:*")  # Subscribe to all room channels
        
        async for msg in pubsub.listen():
            if msg["type"] != "pmessage":
                continue
            
            channel = msg["channel"].decode().replace("room:", "")
            data = json.loads(msg["data"])
            
            # Deliver to all local connections in this room
            if channel in self.connections:
                dead = set()
                for ws in self.connections[channel]:
                    try:
                        await ws.send_json(data)
                    except:
                        dead.add(ws)
                self.connections[channel] -= dead

manager = ConnectionManager()

@app.websocket("/ws/{room_id}")
async def websocket_endpoint(
    websocket: WebSocket,
    room_id: str,
    user_id: int  # In production: extract from JWT token
):
    await manager.connect(websocket, room_id, user_id)
    
    try:
        while True:
            data = await websocket.receive_json()
            
            message = {
                "type": "message",
                "id": str(uuid.uuid4()),
                "room_id": room_id,
                "user_id": user_id,
                "content": data["content"],
                "timestamp": datetime.utcnow().isoformat()
            }
            
            # Broadcast to room (via Redis pub/sub)
            await manager.broadcast_to_room(room_id, message)
            
            # Persist to Kafka → stored in PostgreSQL
            await kafka_producer.publish("chat.messages", message)
    
    except WebSocketDisconnect:
        await manager.disconnect(websocket, room_id, user_id)
```

---

## Frontend Connection Example

```javascript
const ws = new WebSocket("ws://localhost:8000/ws/room-123?user_id=1");

ws.onopen = () => {
  console.log("Connected to chat room");
};

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log(`${message.user_id}: ${message.content}`);
};

ws.send(JSON.stringify({ content: "Hello everyone!" }));
```
