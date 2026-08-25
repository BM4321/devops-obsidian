---
title: "LAB — Scale a WebSocket Server"
type: lab
stage: "9 - Real-Time Systems"
difficulty: advanced
status: pending
prerequisites:
  - "[[LAB — Build a Real-Time Chat]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Redis]]"
  - "[[Pub-Sub]]"
  - "[[Load Balancer]]"
related:
  - "[[Scaling WebSocket Servers]]"
  - "[[Redis]]"
  - "[[Pub-Sub]]"
  - "[[Load Balancer]]"
  - "[[Reconnection]]"
tags:
  - lab
  - real-time
  - scaling
  - websocket
---

# LAB — Scale a WebSocket Server

> [!abstract] Objective
> Take your single chat server and scale it horizontally: run multiple WebSocket servers behind a load balancer, share state in Redis, and fan out messages via Redis pub/sub so a message sent on one server reaches clients on another. You'll demonstrate you understand the central-broker pattern, not just single-node chat.

## Prerequisites
- [[LAB — Build a Real-Time Chat]] — the single-server chat you're scaling.
- [[Scaling WebSocket Servers]] — the architecture you're implementing.
- [[Redis]] and [[Pub-Sub]] — the broker and fan-out mechanism.
- [[Load Balancer]] — must carry upgrades and stick sessions.
- [[Reconnection]] — what happens when a server fails and clients reconnect.

## Goal
Build: two (or more) WebSocket chat servers sharing one Redis, behind a load balancer, so clients on different servers can message each other.

## Requirements
- [ ] Two WebSocket server instances, each with its own connection registry.
- [ ] Both connect to the same Redis for shared state (presence, read watermarks, message history).
- [ ] Redis pub/sub fan-out: a message published on server 1 reaches clients on server 2.
- [ ] No double-delivery: the sending server doesn't deliver locally *and* via the fanout loop.
- [ ] A load balancer (Nginx or a simple proxy) that carries the WebSocket upgrade and uses sticky sessions.
- [ ] Clients reconnect and resync if their server dies.

## Step-by-Step

### Step 1: Setup
```bash
mkdir ws-scale && cd ws-scale
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" redis
# start Redis: redis-server
```

### Step 2: Shared-state server
Create `server.py` that uses Redis for shared state (presence, read watermarks, message history) — the same as your chat lab, but with the shared state in Redis, not node-local.

### Step 3: Redis pub/sub fan-out
Add a subscription loop that delivers messages from Redis to this server's local connections:

```python
import asyncio
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")
pubsub = r.pubsub()
rooms: dict[str, set[WebSocket]] = {}

@app.on_event("startup")
async def start():
    await pubsub.subscribe("room:*")
    asyncio.create_task(fanout_loop())

async def fanout_loop():
    async for msg in pubsub.listen():
        if msg["type"] == "message":
            room = msg["channel"].decode().split(":", 1)[1]
            for ws in list(rooms.get(room, ())):
                try:
                    await ws.send_text(msg["data"].decode())
                except Exception:
                    pass

@app.websocket("/room/{room_id}")
async def room_ws(ws: WebSocket, room_id: str):
    await ws.accept()
    rooms.setdefault(room_id, set()).add(ws)
    try:
        while True:
            payload = await ws.receive_text()
            # publish ONLY — the fanout loop delivers to all servers (incl. this one)
            await r.publish(f"room:{room_id}", payload)
    finally:
        rooms.get(room_id, set()).discard(ws)
```

> [!warning] Avoid double-delivery
> The sending server publishes to Redis, and the fanout loop delivers to *all* subscribed servers — including the sender. So the sender must **not** also deliver locally. In the code above, the sender's own clients get the message via the fanout loop. Do not add a separate local delivery, or your own clients get duplicates.

### Step 4: Run two instances
```bash
uvicorn server:app --port 8001 &
uvicorn server:app --port 8002 &
```

### Step 5: Load balancer with sticky sessions
Configure Nginx to proxy WebSockets with sticky sessions:

```nginx
upstream ws_backend {
    ip_hash;   # sticky sessions
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
}
server {
    listen 8080;
    location / {
        proxy_pass http://ws_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Step 6: Verify cross-server messaging
Connect client A to server 1 and client B to server 2 (via the load balancer). Send a message from A; confirm B receives it.

## Deliverables
- Two WebSocket servers sharing one Redis, with pub/sub fan-out.
- A load balancer with sticky sessions carrying the upgrade.
- A short note explaining the node-local vs. shared state split and how you avoided double-delivery.

## Verification
- [ ] Client A (server 1) and client B (server 2) exchange messages via the load balancer.
- [ ] No duplicate messages on either client.
- [ ] Presence and read watermarks are shared (visible across servers).
- [ ] Kill one server; its clients reconnect to the other and resync without losing messages.

## Stretch Goals
- Add a third server and verify fan-out to all.
- Add connection-count monitoring per server.
- Simulate a server crash and verify clients reconnect + resync (backoff + jitter).

## Common Pitfalls
- **Double-delivery** — delivering locally *and* via the fanout loop.
- **Node-local shared state** — presence/read/history must be in Redis, not per-server memory.
- **LB not WS-aware** — the upgrade breaks or the stream is buffered.
- **No sticky sessions** — a client's frames hit different servers.
- **No reconnect/resync** — a server failure loses clients' state.

## Reflection Questions
- What happens if Redis goes down? How would you make it resilient?
- Where is the bottleneck as you add more servers?
- How does ordering hold up across servers?

---
> [!info] Related
> [[LAB — Build a WebSocket Server]] · [[LAB — Build a Real-Time Chat]] · [[Scaling WebSocket Servers]]
