---
title: "Scaling WebSocket Servers"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[Redis]]"
  - "[[Pub-Sub]]"
  - "[[Load Balancer]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
  - "[[Message Delivery]]"
  - "[[Reconnection]]"
  - "[[Redis]]"
  - "[[Pub-Sub]]"
  - "[[Load Balancer]]"
tags:
  - concept
  - real-time
  - scaling
  - websocket
  - distributed-systems
---

# Scaling WebSocket Servers

## Definition
**Scaling WebSocket servers** is the problem of moving from one server holding all connections to **many servers** sharing the load, while preserving correct delivery, presence, and ordering. The core challenge: a WebSocket connection is **stateful and pinned to one server**, so cross-server messaging requires a **central broker** (Redis pub/sub) and careful handling of connection state, stickiness, and fan-out.

## Why It Exists
A single server can hold only so many connections (memory, file descriptors, CPU). At scale you need **horizontal scaling** — many servers. But WebSockets are fundamentally different from stateless HTTP:

- **HTTP**: any server can handle any request; the load balancer just distributes.
- **WebSocket**: a connection is **pinned** to the server that accepted it. A message for a client on server 3 must reach server 3.

So scaling WebSockets means solving: **how does a message sent to a client on server 1 reach a client on server 5?** The answer is a **central broker** that fans out messages to the right server, which then pushes to its local connections.

## Mental Model
Think of a **call center with many operators**:

- Each operator (server) has their own set of active calls (connections).
- If a caller on operator 1's line needs to reach someone on operator 5's line, the operators can't just shout across the room — they use a **central switchboard** (the broker).
- The switchboard routes the message to the right operator, who then speaks to their caller.
- The switchboard doesn't hold the calls; it just **routes** them. Each operator still manages their own calls.

The broker (Redis pub/sub) is the switchboard: it doesn't hold connections, it just **fans out** messages to the right server.

## How It Works

### 1. One server vs many

```mermaid
flowchart LR
    subgraph One server
        C1[Client] --> S[WS server]
        C2[Client] --> S
        S -->|local broadcast| C1
        S -->|local broadcast| C2
    end
```

With one server, broadcasting is trivial: iterate your local connections. The problem appears with many servers:

```mermaid
flowchart LR
    C1[Client A] -->|wss| LB[WS-aware LB]
    C2[Client B] -->|wss| LB
    C3[Client C] -->|wss| LB
    LB --> S1[WS server 1]
    LB --> S2[WS server 2]
    LB --> S3[WS server 3]
    S1 -->|local conns| C1
    S2 -->|local conns| C2
    S3 -->|local conns| C3
    S1 <-->|pub/sub| REDIS[(Redis broker)]
    S2 <-->|pub/sub| REDIS
    S3 <-->|pub/sub| REDIS
```

Client A (server 1) sends a message to Client C (server 3). Server 1 can't reach C directly — it **publishes** to Redis, and server 3 **subscribes** and delivers to its local connection C.

### 2. Sticky sessions vs central broker

| Approach | How it works | Pros | Cons |
|----------|-------------|------|------|
| **Sticky sessions** | LB routes a client's frames to the same server | Simple, no broker for the connection itself | Server holds all state; a server failure loses its connections; rebalancing is hard |
| **Central broker** | Servers share state via Redis; messages fan out via pub/sub | Any server can serve any client; resilient to server failure | Broker is a dependency; more hops; ordering must be handled |

In practice you use **both**: sticky sessions keep a client's frames on one server (efficient), and a **central broker** handles cross-server messaging (correct). The broker is what makes the system work across many servers.

### 3. Redis Pub/Sub fan-out

```mermaid
sequenceDiagram
    participant A as Client A (server 1)
    participant S1 as WS server 1
    participant R as Redis pub/sub
    participant S3 as WS server 3
    participant C as Client C
    A->>S1: send message to room
    S1->>R: PUBLISH room:42 "message"
    R->>S3: (subscribed) receive message
    S3->>C: deliver to local connection
```

- Each server **subscribes** to the rooms its clients are in.
- A server that receives a message **publishes** it to the room's channel.
- Redis fans it out to all subscribed servers, which deliver to their local connections.
- The **sending server also delivers locally** (its own clients in the room) — it doesn't re-publish to itself.

### 4. Connection state
Connection state is **node-local** (each server holds its own connections in memory). But **shared state** (presence, device registry, read watermarks, message history) lives in **Redis** so any server can serve any client. This split is crucial:

- **Node-local**: the live socket objects, per-connection buffers.
- **Shared (Redis)**: presence, device lists, read watermarks, message store, room membership.

If a server dies, its connections are lost, but the shared state survives — clients reconnect (possibly to another server) and resync from Redis (see [[Reconnection]]).

### 5. Horizontal scaling
To scale horizontally:
1. Add more WS servers behind a **WS-aware / L4 load balancer** with **sticky sessions**.
2. All servers connect to the **same Redis** (pub/sub + shared state).
3. New servers subscribe to the rooms they need and start serving.
4. The load balancer distributes new connections across servers.

The **bottleneck** becomes Redis (pub/sub throughput) and the load balancer (connection count). Redis pub/sub is fast but not durable — for durable fan-out you'd use a message queue (see [[Message Queues]]).

### 6. Connection limits
Each server has limits:
- **File descriptors** (each socket is an fd) — raise `ulimit`.
- **Memory** (per-connection buffers, registries).
- **CPU** (event loop, broadcast fan-out).

A typical server handles **tens of thousands** of connections (async, event-driven). Beyond that, add more servers.

### 7. Heartbeats at scale
Heartbeats are per-connection, so at scale they're a **constant background load**: 100k connections × 1 ping/30s = ~3,300 pings/sec. Tune the interval to balance liveness detection vs. load. A mass disconnect (network outage) triggers a **thundering herd** of reconnects — mitigated by backoff + jitter (see [[Reconnection]]).

### 8. Monitoring
Monitor per-server and aggregate:
- **Connection count** per server (and total).
- **Message throughput** (in/out per second).
- **Fan-out latency** (publish → deliver).
- **Redis pub/sub lag** and memory.
- **Reconnect rate** (spikes indicate problems).
- **Error rate** (failed writes, dropped connections).

## Code Example

### FastAPI — publish to Redis, subscribe, and deliver locally

```python
import asyncio
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")
pubsub = r.pubsub()

# node-local: room -> set of sockets
rooms: dict[str, set[WebSocket]] = {}

@app.on_event("startup")
async def start():
    await pubsub.subscribe("room:*")   # subscribe to all room channels
    asyncio.create_task(fanout_loop())

async def fanout_loop():
    async for msg in pubsub.listen():
        if msg["type"] == "message":
            channel = msg["channel"].decode()
            room = channel.split(":", 1)[1]
            # deliver to THIS server's local connections in the room
            for ws in list(rooms.get(room, ())):
                try:
                    await ws.send_text(msg["data"].decode())
                except Exception:
                    pass   # dead socket, cleaned up elsewhere

@app.websocket("/room/{room_id}")
async def room_ws(ws: WebSocket, room_id: str):
    await ws.accept()
    rooms.setdefault(room_id, set()).add(ws)
    try:
        while True:
            payload = await ws.receive_text()
            # publish to the room channel; Redis fans out to all servers
            await r.publish(f"room:{room_id}", payload)
    finally:
        rooms.get(room_id, set()).discard(ws)
```

> [!note] The local-delivery subtlety
> The sending server publishes to Redis, and Redis fans out to **all** subscribed servers — including the sender. The sender must **not** double-deliver to its own local clients. In the loop above, the sender's own clients get the message via the fanout loop (from Redis), so the sender should **not** also deliver locally. Handle this by either (a) only publishing and letting the fanout loop deliver everywhere, or (b) delivering locally and having the fanout loop skip the sender. Pick one to avoid duplicates.

## Architecture Example

```mermaid
flowchart TB
    subgraph Edge
        LB[WS-aware LB<br/>sticky sessions]
    end
    subgraph App servers
        S1[WS server 1]
        S2[WS server 2]
        S3[WS server 3]
    end
    subgraph Shared state
        REDIS[(Redis<br/>pub/sub + presence + read + history)]
    end
    C1[Client] --> LB
    C2[Client] --> LB
    LB --> S1
    LB --> S2
    LB --> S3
    S1 <--> REDIS
    S2 <--> REDIS
    S3 <--> REDIS
```

- **LB** distributes connections (sticky).
- **Servers** hold node-local connections.
- **Redis** holds shared state and fans out messages.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Scalability | High | add servers horizontally |
| Complexity | High | broker, stickiness, fan-out, ordering |
| Latency | +1 hop | publish → subscribe adds latency |
| Reliability | Broker-dependent | Redis is a single point of failure (use cluster) |
| Ordering | Hard | cross-server ordering needs care |
| Connection state | Node-local | server failure loses connections |
| Monitoring | More moving parts | per-server + aggregate |

## Common Mistakes
- **No central broker** — messages can't reach clients on other servers.
- **Sticky sessions without a broker** — a server failure loses all its connections and their state.
- **Double-delivery** — the sender delivers locally *and* via the fanout loop.
- **Node-local shared state** — presence/read/history must be in Redis, not per-server memory.
- **Not WS-aware LB** — the LB breaks the upgrade or buffers the stream.
- **Ignoring Redis as a bottleneck** — pub/sub throughput and memory limits.
- **No backoff on reconnect** — mass disconnect causes a thundering herd.
- **Not monitoring** — you can't tell which server is overloaded.

## When To Use
- Any real-time system expected to exceed one server's connection capacity: large chat, live dashboards, multiplayer, telemetry at scale.

## When NOT To Use
- Small systems that fit on one server — the broker adds complexity without benefit.
- When you need **durable** fan-out (Redis pub/sub is not durable) — use a message queue instead.

## Related Concepts
- [[WebSocket Connections]] — the connection lifecycle being scaled.
- [[Redis]] — the broker and shared-state store.
- [[Pub-Sub]] — the fan-out mechanism.
- [[Load Balancer]] — must carry upgrades and stick sessions.
- [[Presence]] — shared state that must live in Redis.
- [[Message Delivery]] — the guarantees the fan-out must preserve.
- [[Reconnection]] — what happens when a server fails and clients reconnect.

## Case Study
**Chat application at scale.** The chat backend grows from one server to many. A WS-aware load balancer with sticky sessions distributes connections. Each server holds its local sockets; presence, device registries, read watermarks, and message history live in Redis. When Alice (server 1) sends a message to a room, server 1 publishes it to Redis; all servers subscribed to that room receive it and deliver to their local clients. If server 2 crashes, its clients reconnect (backoff + jitter) to other servers and resync from Redis — no messages lost. Redis becomes the scaling bottleneck, so it's run as a cluster. The same architecture powers live dashboards (each metric fans out via pub/sub) and multiplayer games (each game event is a published message).

## Quiz
<details>
<summary>1. Why can't you scale WebSockets the same way you scale stateless HTTP?</summary>
Because a WebSocket connection is stateful and pinned to the server that accepted it. With HTTP, any server can handle any request. With WebSockets, a message for a client on server 3 must reach server 3 — so you need a central broker to route cross-server messages.
</details>

<details>
<summary>2. What role does Redis pub/sub play, and what's the local-delivery subtlety?</summary>
Redis pub/sub is the central broker that fans out a message to all servers subscribed to a room, so a message sent on server 1 reaches clients on server 3. The subtlety: Redis fans out to the sender too, so the sender must not also deliver locally — otherwise its own clients get duplicates.
</details>

<details>
<summary>3. What state is node-local vs. shared, and why does the split matter?</summary>
Node-local: the live socket objects and per-connection buffers. Shared (Redis): presence, device registries, read watermarks, message history, room membership. The split matters because if a server dies, its connections are lost but the shared state survives — clients reconnect to other servers and resync from Redis without losing data.
</details>

> [!challenge] Senior Engineer Challenge
> You have 20 WebSocket servers behind a sticky-session load balancer, all connected to a single Redis instance. A viral event causes 500k users to connect simultaneously. Design the scaling response. Consider: (a) how you detect that Redis is becoming the bottleneck, (b) how you shard or cluster Redis without breaking pub/sub fan-out, (c) how you handle the load balancer's connection limit, (d) how you prevent a thundering herd when the event ends and users disconnect, and (e) how you monitor per-server connection counts to detect an uneven distribution. What breaks first, and what's your mitigation order?

---
> [!info] Next
> [[Typing Indicators]] · Back to [[Software Architecture Roadmap]]
