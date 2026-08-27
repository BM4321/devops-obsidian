---
title: "Message Delivery"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[Idempotency]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Idempotency]]"
  - "[[At-Least-Once Delivery]]"
  - "[[Exactly-Once Delivery]]"
  - "[[Read Receipts]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
tags:
  - concept
  - real-time
  - delivery
  - distributed-systems
---

# Message Delivery

## Definition
**Message delivery** is the problem of getting a message from a sender to all intended recipients, **reliably, in order, and without duplicates**, even when recipients are offline, on multiple devices, or connected to different servers. It's the core correctness problem of any real-time system: "did everyone who should get this message actually get it, exactly once, in the right order?"

## Why It Exists
Sending a message is easy; **guaranteeing delivery** is hard. The network drops packets, clients disconnect mid-delivery, servers crash, and a recipient may be offline when the message is sent. You must decide:

- **How many times** a message may be delivered (at-most / at-least / exactly-once).
- **How you know** a message was received (acknowledgements).
- **In what order** messages arrive (ordering).
- **How you avoid** duplicates when retrying (dedupe).
- **To which devices** a message goes (multi-device delivery).

These are the same guarantees distributed systems reason about (see [[Distributed Systems Fundamentals]]), applied to the real-time push path.

## Mental Model
Think of **registered mail vs. a text message**:

- **At-most-once** is a postcard: you send it, and if it's lost, it's lost — you don't retry. No duplicates, but possible loss.
- **At-least-once** is a courier who retries until you sign: you *will* get it, but if the signature is lost, they may deliver a **duplicate**.
- **Exactly-once** is a courier with a **receipt number**: they retry until you sign, but the receipt number lets them know you already got it, so they don't re-deliver. No loss, no duplicates — but it costs more.

The message itself is the parcel; the **ack** is the signature; the **message id** is the receipt number used for dedupe.

## How It Works

### The delivery problem
A message must travel: sender → server → (persist) → broker → recipient's server → recipient's device(s). Each hop can fail.

```mermaid
sequenceDiagram
    participant A as Sender
    participant S as Server
    participant DB as Message store
    participant B as Broker (Redis)
    participant R as Recipient server
    participant D as Recipient device
    A->>S: send message (with client msg_id)
    S->>DB: persist message (server msg_id)
    S->>B: publish to room
    B->>R: fan-out
    R->>D: deliver message
    D-->>R: ack (msg_id)
    R-->>S: ack
    Note over S: delivery confirmed
```

### Delivery guarantees

| Guarantee | Meaning | Loss? | Duplicates? | Cost |
|-----------|---------|-------|-------------|------|
| **At-most-once** | Try once, don't retry | Yes | No | Lowest |
| **At-least-once** | Retry until acked | No | Yes | Medium |
| **Exactly-once** | Retry until acked, dedupe | No | No | Highest |

- **At-most-once**: fire and forget. Fine for ephemeral data (typing indicators, presence) where loss is acceptable.
- **At-least-once**: retry on failure until the recipient acks. The recipient may get duplicates, so it must **dedupe**.
- **Exactly-once**: at-least-once + **idempotent dedupe** (see [[Idempotency]]). The recipient tracks seen message ids and drops repeats. True exactly-once across a distributed system is expensive; most systems implement **at-least-once + dedupe** and call it "effectively once."

### Acknowledgements (acks)
The recipient sends an ack for each message id. The server only considers a message delivered when acked. If not acked within a timeout, the server **retries** (at-least-once) or marks it undelivered (at-most-once).

### Ordering
Ordering is hard because messages can take different paths. Options:
- **Per-sender ordering**: messages from one sender arrive in the order sent (use a sequence number per sender).
- **Global ordering**: all messages in a room arrive in one order (requires a single ordering authority — expensive, see [[Consensus]]).
- **Per-recipient ordering**: each recipient sees a consistent order (usually by a server-assigned sequence number per room).

For chat, **per-room ordering by a server-assigned sequence number** is the common choice: the server assigns `seq` on persist, and clients sort by `seq`.

### Dedupe
Because retries happen, recipients must dedupe. The recipient keeps a set of **recently-seen message ids** and drops any message whose id it has already processed:

```python
seen: set[str] = set()   # recently processed message ids

async def on_message(msg):
    if msg.id in seen:
        return   # duplicate, drop
    seen.add(msg.id)
    # ... process ...
```

### Delivery to multiple devices
A user may be online on several devices. The server must deliver to **each device** independently, and each device acks independently. A message is "delivered" to the user only when all (or the primary) devices ack. This is covered deeply in [[Multi-Device Synchronization]].

## Code Example

### FastAPI — persist, publish, and track delivery

```python
import uuid
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

@app.websocket("/send")
async def send_message(ws: WebSocket, room_id: str):
    await ws.accept()
    while True:
        payload = await ws.receive_json()
        # server assigns a unique id + sequence number
        msg = {
            "id": str(uuid.uuid4()),
            "room": room_id,
            "sender": payload["sender"],
            "text": payload["text"],
            "seq": await r.incr(f"seq:{room_id}"),   # per-room ordering
        }
        # persist for offline + history
        await r.rpush(f"room:{room_id}:messages", json.dumps(msg))
        # publish for real-time fan-out
        await r.publish(f"room:{room_id}", json.dumps(msg))
```

### Recipient — ack and dedupe

```python
async def deliver(ws: WebSocket, msg: dict, seen: set[str]):
    if msg["id"] in seen:
        return   # duplicate from a retry
    seen.add(msg["id"])
    await ws.send_json(msg)
    await ws.send_json({"type": "ack", "id": msg["id"]})   # ack back
```

## Architecture Example

```mermaid
flowchart LR
    A[Sender] -->|WS| S1[WS server]
    S1 -->|persist| DB[(Message store)]
    S1 -->|publish| B[(Redis pub/sub)]
    B --> S2[Recipient server]
    S2 -->|deliver| D1[Device 1]
    S2 -->|deliver| D2[Device 2]
    D1 -->|ack| S2
    D2 -->|ack| S2
    S2 -->|ack| S1
```

- The **message store** (Redis list / Postgres) holds history and enables offline delivery.
- The **broker** (Redis pub/sub) fans out to the recipient's server.
- Each **device** acks independently; the server tracks per-device delivery.

## Tradeoffs
| Criterion | At-most-once | At-least-once | Exactly-once |
|-----------|--------------|---------------|--------------|
| Reliability | Low (loss) | High (no loss) | Highest |
| Duplicates | None | Possible | None (deduped) |
| Complexity | Lowest | Medium | Highest |
| Latency | Lowest | Medium (retries) | Medium |
| Storage | Minimal | Needs ack tracking | Needs ack + dedupe state |
| Use case | Ephemeral | Chat, notifications | Payments, critical ops |

## Common Mistakes
- **No ack** — you never know if a message arrived.
- **No dedupe with retries** — at-least-once without dedupe = duplicate messages.
- **Assuming global ordering is free** — it requires a single ordering authority and hurts scalability.
- **Using at-most-once for critical messages** — messages get silently lost.
- **Using exactly-once everywhere** — overkill and expensive for ephemeral data.
- **Not handling multi-device** — a message delivered to one device isn't delivered to the user.
- **Client-generated ids without server validation** — collisions and spoofing.

## When To Use
- **At-most-once**: typing indicators, presence, ephemeral telemetry.
- **At-least-once + dedupe**: chat messages, notifications, most real-time data.
- **Exactly-once**: payments, order processing, anything where a duplicate is catastrophic.

## When NOT To Use
- Don't add ack/dedupe machinery for data that's fine to lose (typing, presence).
- Don't use exactly-once for high-volume ephemeral events — the cost isn't justified.

## Related Concepts
- [[Idempotency]] — the mechanism that makes retries safe (dedupe by id).
- [[At-Least-Once Delivery]] — the guarantee most real-time systems actually use.
- [[Exactly-Once Delivery]] — the stronger guarantee, achieved via at-least-once + dedupe.
- [[Read Receipts]] — a delivery signal layered on top of acks.
- [[Reconnection]] — retries and resync when a client reconnects.
- [[Offline Messaging]] — delivering to recipients who aren't connected.
- [[Multi-Device Synchronization]] — per-device delivery and acks.

## Case Study
**Chat application.** Alice sends "hello" to a room. The server assigns a unique `msg_id` and a per-room `seq`, persists it, and publishes it. Bob's server receives it and delivers to Bob's phone and laptop; each device acks. If Bob's phone is offline, the server holds the message and delivers it on reconnect (see [[Offline Messaging]]). If the network drops the delivery, the server retries (at-least-once); Bob's devices dedupe by `msg_id` so he never sees "hello" twice. Bob's read receipt is a separate ack that marks the message read (see [[Read Receipts]]). The same delivery machinery powers live dashboards (each metric is a message) and collaborative editors (each edit is a message) — the guarantees are identical.

## Quiz
<details>
<summary>1. What's the difference between at-least-once and exactly-once delivery?</summary>
At-least-once retries until acked, so the recipient may receive duplicates. Exactly-once is at-least-once plus dedupe: the recipient tracks seen message ids and drops repeats, so the message is processed exactly once. True exactly-once across a distributed system is expensive; most systems do at-least-once + dedupe ("effectively once").
</details>

<details>
<summary>2. Why is dedupe necessary when you have retries?</summary>
Because at-least-once delivery retries messages that weren't acked, and the ack itself can be lost — so the recipient may get the same message twice. Dedupe (tracking seen message ids) lets the recipient drop the duplicate while still guaranteeing the message was received.
</details>

<details>
<summary>3. How do you achieve ordering in a chat room, and why isn't global ordering free?</summary>
Commonly, the server assigns a per-room sequence number on persist, and clients sort by it. Global ordering across all messages requires a single ordering authority (a bottleneck) or consensus, which is expensive and hurts scalability. Per-room ordering is usually sufficient.
</details>

> [!challenge] Senior Engineer Challenge
> You must guarantee that a chat message is delivered to a user who is offline on all devices, and that when they reconnect they receive it exactly once, in order, without missing any. Design the full path: where the message is stored, how the user's devices resync on reconnect, how you dedupe across devices, and how you handle the case where the user is online on one device but offline on another. Where does at-least-once + dedupe break down, and what would you need for true exactly-once?

---
> [!info] Next
> [[Read Receipts]] · Back to [[Software Architecture Roadmap]]
