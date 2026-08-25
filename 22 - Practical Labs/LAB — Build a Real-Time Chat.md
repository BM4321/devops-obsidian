---
title: "LAB — Build a Real-Time Chat"
type: lab
stage: "9 - Real-Time Systems"
difficulty: advanced
status: pending
prerequisites:
  - "[[LAB — Build a WebSocket Server]]"
  - "[[Message Delivery]]"
  - "[[Presence]]"
  - "[[Read Receipts]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
related:
  - "[[Message Delivery]]"
  - "[[Presence]]"
  - "[[Read Receipts]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
tags:
  - lab
  - real-time
  - chat
---

# LAB — Build a Real-Time Chat

> [!abstract] Objective
> Build a real-time chat backend on top of your WebSocket server: rooms, presence, message delivery with acks, read receipts, reconnection with resync, and offline message storage. This is the full chat case study applied to general real-time architecture.

## Prerequisites
- [[LAB — Build a WebSocket Server]] — the connection layer you build on.
- [[Message Delivery]] — delivery guarantees, acks, ordering, dedupe.
- [[Presence]] — online/offline state with TTL.
- [[Read Receipts]] — read watermarks.
- [[Reconnection]] — backoff, resync, dedupe.
- [[Offline Messaging]] — storing and delivering messages to offline users.

## Goal
Build: a multi-room chat backend with presence, reliable delivery, read receipts, reconnection, and offline message storage, using FastAPI + Redis.

## Requirements
- [ ] Multiple rooms; clients join a room and receive only that room's messages.
- [ ] Presence: online/offline per user with a TTL, published to the room.
- [ ] Message delivery: persist each message, assign a per-room sequence, publish to the room.
- [ ] Acks: each client acks each message; the server tracks delivery.
- [ ] Read receipts: a per-user read watermark per room, published to participants.
- [ ] Reconnection: client resyncs from its cursor; server returns missed messages; client dedupes.
- [ ] Offline storage: messages persist in Redis so offline users catch up on reconnect.

## Step-by-Step

### Step 1: Setup
```bash
mkdir chat-server && cd chat-server
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" redis
# start Redis: redis-server
```

### Step 2: Rooms and message persistence
```python
import json, uuid
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

@app.websocket("/room/{room_id}")
async def room_ws(ws: WebSocket, room_id: str, user_id: str):
    await ws.accept()
    while True:
        payload = await ws.receive_json()
        if payload["type"] == "message":
            msg = {
                "id": str(uuid.uuid4()),
                "room": room_id,
                "sender": user_id,
                "text": payload["text"],
                "seq": await r.incr(f"seq:{room_id}"),
            }
            await r.rpush(f"room:{room_id}:messages", json.dumps(msg))
            await r.publish(f"room:{room_id}", json.dumps(msg))
```

### Step 3: Presence
On connect, set a presence key with a TTL; refresh on activity; delete on disconnect:

```python
PRESENCE_TTL = 60
key = f"presence:{user_id}:{room_id}"
await r.set(key, "online", ex=PRESENCE_TTL)
# refresh on each message; delete in finally
```

Publish presence changes so other clients see online/offline updates.

### Step 4: Delivery and acks
Track per-client delivery. On receiving a message, deliver to the room's clients and expect an ack:

```python
# client sends: {"type":"ack","id":msg_id}
# server marks the message delivered for that client
```

### Step 5: Read receipts
Store a per-user read watermark per room and publish it:

```python
# client sends: {"type":"read","seq":N}
await r.set(f"read:{room_id}:{user_id}", N)
await r.publish(f"room:{room_id}", json.dumps({"type":"read","user":user_id,"seq":N}))
```

### Step 6: Reconnection and resync
On connect, the client sends its cursor; the server returns missed messages:

```python
if payload["type"] == "resync":
    last_seq = payload["last_seq"]
    msgs = await r.lrange(f"room:{room_id}:messages", last_seq, -1)
    for m in msgs:
        await ws.send_text(m)
```

### Step 7: Client (Dart/Flutter)
Build a client that connects, sends, acks, shows presence, shows read receipts, and resyncs on reconnect with backoff + jitter + dedupe (see [[Reconnection]]).

## Deliverables
- A working multi-room chat backend with presence, delivery, acks, read receipts, and resync.
- A client that reconnects and catches up without duplicates.
- A short note explaining your delivery guarantee (at-least-once + dedupe).

## Verification
- [ ] Two clients in a room exchange messages in real time.
- [ ] A client in another room does NOT receive the messages.
- [ ] Presence shows online/offline and updates live.
- [ ] Read receipts update the sender's UI.
- [ ] Disconnect a client, send messages, reconnect — the client catches up with no gaps and no duplicates.

## Stretch Goals
- Add typing indicators (throttled, TTL-based).
- Add multi-device support (per-device delivery, shared read watermark).
- Add pagination for large resyncs.

## Common Pitfalls
- Not persisting messages — offline users lose them.
- No dedupe on resync — the ack-lost case causes duplicates.
- Per-device read state instead of per-user — read doesn't sync.
- No TTL on presence — dead users show online forever.

## Reflection Questions
- What delivery guarantee did you implement, and where does it break?
- How do you handle a client that reconnects to a different server?
- Where would this break at scale?

---
> [!info] Related
> [[LAB — Build a WebSocket Server]] · [[LAB — Scale a WebSocket Server]] · [[Message Delivery]]
