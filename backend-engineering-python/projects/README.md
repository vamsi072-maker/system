# 🛠️ Projects

> Build these 5 real-world backend systems to solidify everything you've learned.

---

## Project Overview

| # | Project | Tech Stack | Skills Used | Difficulty |
|---|---------|-----------|-------------|-----------|
| 1 | [URL Shortener](./url_shortener/) | FastAPI + Redis + PostgreSQL | Caching, DB, API design | 🟢 |
| 2 | [Auth System](./authentication_system/) | FastAPI + JWT + PostgreSQL | Auth, Security, Sessions | 🟡 |
| 3 | [Chat App](./distributed_chat_app/) | WebSockets + Kafka + Redis | Real-time, Distributed | 🔴 |
| 4 | [Notification Service](./notification_service/) | RabbitMQ + Celery + SMTP | Queues, Async workers | 🟡 |
| 5 | [Scalable API](./scalable_api/) | FastAPI + PostgreSQL + Docker | Full stack | 🔴 |

---

## Build Order

Start with #1 → #2 → #4 → #5 → #3

Each project builds on skills from the previous.

## 📁 Project 2: Authentication System

See [authentication_system/README.md](./authentication_system/README.md)

Key features:
- User registration with email verification
- JWT access + refresh tokens
- OAuth2 (Google login)
- Password reset flow
- Role-based access control

## 📁 Project 3: Distributed Chat App

See [distributed_chat_app/README.md](./distributed_chat_app/README.md)

Key features:
- WebSocket real-time messaging
- Kafka for message persistence
- Redis pub/sub for horizontal scaling
- Room/channel support
- Message history

## 📁 Project 4: Notification Service

See [notification_service/README.md](./notification_service/README.md)

Key features:
- Email notifications (SMTP/SendGrid)
- Push notifications
- RabbitMQ for queuing
- Celery workers
- Template engine
- Delivery tracking
