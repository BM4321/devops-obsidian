---
title: "Offline Messaging"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Message Delivery]]"
  - "[[Reconnection]]"
  - "[[Offline-First Applications]]"
related:
  - "[[Message Delivery]]"
  - "[[Reconnection]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Offline-First Applications]]"
  - "[[Read Receipts]]"
tags:
  - concept
  - real-time
  - offline
  - messaging
---

# Offline Messaging

## Definition
**Offline messaging** is the system's ability to **store messages for a recipient who isn't connected**, and **deliver them when they reconnect** — plus a **push-notification fallback** (APNs/FCM) to alert the user that something arrived. It's the persistence layer that makes delivery guarantees meaningful when the recipient isn't online.

## Why It Exists
A message sent to an offline user can't be delivered in real time. But the user must not lose it. So the system must:

- **Persist** the message so it survives until the user returns.
- **Deliver on reconnect** (resync) — the offline messages become the resync history.
- **Notify** the user via push (APNs/FCM) so they know to open the app, even though the WebSocket is down.
- **Paginate** so a user with thousands of missed messages doesn't get flooded at once.

Offline messaging is the bridge between the real-time push path and the durable message store. It's what makes "at-least-once delivery" actually hold for users who aren't online.

## Mental Model
Think of a **post office holding your mail while you're on vacation**:

- While you're away, letters (messages) are **stored** in your mailbox (the message store), not thrown away.
- When you return, the post office hands you **everything that accumulated** (resync on reconnect).
- If there's a lot, they hand it to you **in batches** (pagination), not all at once.
- They also **send you a postcard** (push notification) so you know mail is waiting, even before you check.

The message store is the mailbox; the push notification is the postcard; the resync is picking up your mail.

## How It Works

### 1. Storing messages while offline
Every message is **persisted** to a durable store (Redis list / Postgres) at send time, regardless of whether the recipient is online. This is the same store used for history and resync (see [[Reconnection]]).

```python
# persist on send — the store is the source of truth
await r.rpush(f"room:{room_id}:messages", json.dumps(msg))
```

### 2. Sync on reconnect
When the recipient reconnects, they send their cursor and the server returns all messages after it (see [[Reconnection]]). Offline messages are simply the messages in the store that the client hasn't seen yet.

### 3. Pagination
A user who was offline for a week may have thousands of messages. Delivering all at once floods the client and the network. So the server **paginates** the resync:

```python
# client requests a page of missed messages
{"type": "resync", "last_seq": 42, "limit": 100}
# server returns up to 100 messages after seq 42, plus a "has_more" flag
```

The client fetches pages until caught up, then switches to live streaming.

### 4. Push notifications (APNs/FCM) as fallback
When a message arrives for an offline user, the server can't push it over WebSocket. Instead, it sends a **push notification** via APNs (iOS) or FCM (Android):

```mermaid
sequenceDiagram
    participant A as Sender
    participant S as Server
    participant P as Push service (APNs/FCM)
    participant D as Offline device
    A->>S: send message
    S->>S: persist message
    S->>P: push notification (device token)
    P->>D: "New message from Alice"
    Note over D: user opens app
    D->>S: reconnect + resync
    S->>D: deliver missed messages
```

- The server needs the device's **push token** (registered at app install).
- Push is a **notification**, not the message content — the actual message is delivered on resync.
- Push is a **fallback**: it only fires when the user is offline (no live WebSocket).

## Code Example

### FastAPI — persist, then push if offline

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

async def send_message(room_id: str, msg: dict):
    # 1. persist for offline + history
    await r.rpush(f"room:{room_id}:messages", json.dumps(msg))
    # 2. publish for real-time fan-out
    await r.publish(f"room:{room_id}", json.dumps(msg))
    # 3. if recipient is offline, send a push notification
    for device in await offline_devices(room_id, msg["recipient"]):
        await send_push(device["token"], f"New message from {msg['sender']}")

async def offline_devices(room_id: str, user_id: str) -> list:
    # devices with no live presence key are offline
    online = await r.smembers(f"presence:{user_id}:online")
    all_devices = await r.smembers(f"user:{user_id}:devices")
    return [d for d in all_devices if d not in online]
```

### Client (Dart/Flutter) — paginated resync

```dart
Future<void> resync(int lastSeq) async {
  var cursor = lastSeq;
  while (true) {
    final page = await fetchMissed(cursor, limit: 100);
    for (final msg in page.messages) {
      render(msg);
      cursor = msg.seq;
    }
    if (!page.hasMore) break;   // caught up
  }
  // now switch to live streaming
}
```

## Architecture Example

```mermaid
flowchart LR
    A[Sender] -->|WS| S[WS server]
    S -->|persist| DB[(Message store)]
    S -->|publish| B[(Redis pub/sub)]
    B -->|online recipient| S2[Recipient server]
    S2 -->|deliver| D[Online device]
    S -->|offline recipient| P[APNs/FCM]
    P -->|push| D2[Offline device]
    D2 -->|reconnect + resync| S
    S -->|missed messages| D2
```

- **Online** recipients get real-time delivery via pub/sub.
- **Offline** recipients get a push notification and pick up messages on resync.
- The **message store** is the single source of truth for both.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reliability | High | messages never lost, delivered on reconnect |
| Storage | Grows | must store all messages for offline users |
| Latency | Delayed for offline | delivered on reconnect, not instantly |
| Push dependency | External | APNs/FCM can be flaky, rate-limited |
| Complexity | Medium | store + resync + pagination + push |
| Battery/network | Push cost | push notifications wake devices |

## Common Mistakes
- **Not persisting messages** — offline users lose them.
- **Delivering all missed messages at once** — floods the client; paginate.
- **Push as the message channel** — push is a notification; deliver content on resync.
- **No push fallback** — offline users have no idea a message arrived.
- **Not handling push token expiry** — stale tokens cause failed pushes.
- **Ignoring ordering across pages** — pagination must respect the sequence order.
- **Resync by timestamp** — use a monotonic sequence cursor.

## When To Use
- Any system where recipients may be offline and must not lose messages: chat, notifications, collaboration, messaging.

## When NOT To Use
- Ephemeral data that's fine to lose (typing indicators, presence).
- Systems where the recipient is always online (server-to-server, internal).

## Related Concepts
- [[Message Delivery]] — offline messaging is the persistence half of delivery guarantees.
- [[Reconnection]] — resync is how offline messages are delivered.
- [[Multi-Device Synchronization]] — each device resyncs independently.
- [[Offline-First Applications]] — the client-side philosophy of working without a connection.
- [[Read Receipts]] — read state for messages delivered while offline.

## Case Study
**Chat application.** Alice sends a message to Bob, who is offline. The server persists the message to the room's message store and publishes it (no live recipient). It detects Bob's devices are offline (no presence keys) and sends an FCM push: "New message from Alice." Bob's phone shows the notification. When Bob opens the app, the client reconnects, sends its cursor, and the server paginates the missed messages (100 at a time) until Bob is caught up. Bob's read watermark advances, and Alice sees "Read." The same pattern powers email-like notification systems and collaboration tools where users check in periodically.

## Quiz
<details>
<summary>1. Why must every message be persisted even if the recipient is online?</summary>
Because the recipient may go offline at any moment, and the message store is the single source of truth for history, resync, and offline delivery. Persisting at send time guarantees the message survives regardless of the recipient's connection state.
</details>

<details>
<summary>2. What role does a push notification play, and why isn't it the message channel?</summary>
A push notification (APNs/FCM) alerts an offline user that a message arrived, so they know to open the app. It's a notification, not the message content — the actual message is delivered on resync when the user reconnects, because push payloads are limited and unreliable.
</details>

<details>
<summary>3. Why is pagination needed for offline resync?</summary>
A user offline for a long time may have thousands of missed messages. Delivering them all at once floods the client and the network. Pagination delivers them in bounded batches (e.g. 100 at a time) until the client is caught up, then switches to live streaming.
</details>

> [!challenge] Senior Engineer Challenge
> A user is offline for 3 weeks and accumulates 50,000 messages across 20 conversations. Design the resync so the app doesn't freeze or exhaust memory. Consider: (a) pagination strategy per conversation, (b) how the client prioritizes which conversation to sync first, (c) how read receipts and unread counts are computed without loading all 50,000 messages, and (d) how push notifications are batched so the user isn't spammed with 50,000 notifications. Where does the unread-count aggregation happen?

---
> [!info] Next
> [[Multi-Device Synchronization]] · Back to [[Software Architecture Roadmap]]
