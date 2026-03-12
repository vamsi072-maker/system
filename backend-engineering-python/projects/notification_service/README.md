# Project 4: Notification Service

> An async notification system using RabbitMQ, Celery, and multiple channels (email, push, SMS).

---

## Architecture

```
[Any Service] → publish event → [RabbitMQ] → [Celery Workers] → [Email/Push/SMS]
                                                     ↓
                                              [PostgreSQL]
                                           (notification log)
```

---

## Code

```python
# pip install celery[redis] aio-pika sendgrid twilio

from celery import Celery
from typing import Literal
from pydantic import BaseModel
from enum import Enum
import json

# ── Celery Configuration ─────────────────────────────

celery_app = Celery(
    "notifications",
    broker="amqp://guest:guest@localhost//",
    backend="redis://localhost:6379/1"
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_expires=3600,
    task_acks_late=True,           # Ack after processing (not before)
    worker_prefetch_multiplier=1,  # Process one at a time (for reliable delivery)
    task_routes={
        "notifications.send_email": {"queue": "email"},
        "notifications.send_push": {"queue": "push"},
        "notifications.send_sms": {"queue": "sms"},
    }
)

# ── Notification Types ───────────────────────────────

class NotificationType(str, Enum):
    WELCOME = "welcome"
    PASSWORD_RESET = "password_reset"
    ORDER_CONFIRMED = "order_confirmed"
    PAYMENT_RECEIVED = "payment_received"
    SECURITY_ALERT = "security_alert"

# ── Celery Tasks ─────────────────────────────────────

@celery_app.task(
    bind=True,
    max_retries=3,
    default_retry_delay=60,        # Retry after 60 seconds
    queue="email"
)
def send_email(self, recipient: str, subject: str, html_body: str, text_body: str):
    """Send email notification with retry logic."""
    try:
        # In production: use SendGrid, AWS SES, or Mailgun
        import sendgrid
        from sendgrid.helpers.mail import Mail
        
        sg = sendgrid.SendGridAPIClient(api_key="SG.your-api-key")
        message = Mail(
            from_email="noreply@yourapp.com",
            to_emails=recipient,
            subject=subject,
            html_content=html_body,
            plain_text_content=text_body
        )
        sg.send(message)
        print(f"Email sent to {recipient}: {subject}")
        return {"status": "sent", "recipient": recipient}
    
    except Exception as exc:
        print(f"Email failed for {recipient}: {exc}")
        raise self.retry(exc=exc)


@celery_app.task(bind=True, max_retries=3, queue="push")
def send_push_notification(self, device_token: str, title: str, body: str, data: dict = {}):
    """Send mobile push notification via FCM."""
    try:
        import firebase_admin
        from firebase_admin import messaging
        
        message = messaging.Message(
            notification=messaging.Notification(title=title, body=body),
            data={k: str(v) for k, v in data.items()},
            token=device_token
        )
        response = messaging.send(message)
        return {"status": "sent", "message_id": response}
    except Exception as exc:
        raise self.retry(exc=exc)


@celery_app.task(bind=True, max_retries=3, queue="sms")
def send_sms(self, phone_number: str, message: str):
    """Send SMS via Twilio."""
    try:
        from twilio.rest import Client
        client = Client("account_sid", "auth_token")
        msg = client.messages.create(
            body=message,
            from_="+1234567890",
            to=phone_number
        )
        return {"status": "sent", "sid": msg.sid}
    except Exception as exc:
        raise self.retry(exc=exc)


# ── Notification Service ─────────────────────────────

class NotificationService:
    """High-level interface for sending notifications."""
    
    TEMPLATES = {
        NotificationType.WELCOME: {
            "subject": "Welcome to {app_name}!",
            "body": "Hi {username}, welcome to {app_name}. We're excited to have you!"
        },
        NotificationType.PASSWORD_RESET: {
            "subject": "Password Reset Request",
            "body": "Click here to reset your password: {reset_link}"
        },
        NotificationType.ORDER_CONFIRMED: {
            "subject": "Order #{order_id} Confirmed",
            "body": "Your order of ${total} has been confirmed and is being processed."
        },
        NotificationType.SECURITY_ALERT: {
            "subject": "Security Alert: New Login Detected",
            "body": "A new login was detected from {location} at {time}."
        }
    }
    
    def send(self, notif_type: NotificationType, recipient: dict, context: dict):
        """Queue a notification for async delivery."""
        template = self.TEMPLATES[notif_type]
        subject = template["subject"].format(**context)
        body = template["body"].format(**context)
        
        # Queue email (async)
        if recipient.get("email"):
            send_email.delay(
                recipient=recipient["email"],
                subject=subject,
                html_body=f"<p>{body}</p>",
                text_body=body
            )
        
        # Queue push notification
        if recipient.get("device_token"):
            send_push_notification.delay(
                device_token=recipient["device_token"],
                title=subject,
                body=body[:100]
            )
        
        print(f"Notification queued: {notif_type} for {recipient.get('email')}")

# Usage from any service:
notif_service = NotificationService()

notif_service.send(
    NotificationType.WELCOME,
    recipient={"email": "vamsi@example.com", "device_token": "fcm_token_123"},
    context={"username": "Vamsi", "app_name": "MyApp"}
)
```

---

## Running Workers

```bash
# Start email worker (3 concurrent)
celery -A notifications worker -Q email --concurrency 3 --loglevel INFO

# Start push worker
celery -A notifications worker -Q push --concurrency 5 --loglevel INFO

# Monitor
celery -A notifications flower  # Web UI at localhost:5555
```
