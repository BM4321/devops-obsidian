---
title: "Presence"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[Redis]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Reconnection]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Scaling WebSocket Servers]]"
tags:
  - concept
  - real-time
  - presence
  - redis
---

# Presence

## Definition
**Presence** is the system's knowledge of whether a user is **online, offline, or away**, and on **which devices**. It answers "is this person available right now?" and "where can I reach them?" Presence is derived from live connection state plus a **time-to-live (TTL)** so that stale "online" indicators expire automatically.

## Why It Exists
Users need to know if someone is available before they message them, and the system needs to know where to deliver messages. But "online" is a **fuzzy, time-based** concept:

- A user's WebSocket can die abruptly (no close frame) — the server only finds out via heartbeat timeout.
- A user may be online on their phone but not their laptop.
- A user may have the app open but be idle.

Without presence, you'd either show everyone as online forever (stale) or constantly re-derive state. Presence gives a **cheap, eventually-consistent** answer to "are they reachable?" and is the backbone of delivery routing.

## Mental Model
Think of a **shared office whiteboard** with a name per person:

- When you walk in, you write your name (register presence).
- You periodically **tap the board** to show you're still there (heartbeat refresh).
- If you stop tapping, someone **erases your name after a timeout** (TTL expiry) — you're considered gone even if you didn't say goodbye.
- The board is the **single source of truth** everyone reads (Redis), not each person's private notebook.

The key insight: presence is **not a boolean you set once** — it's a **lease that must be continuously renewed**, and it expires if not renewed.

## How It Works

### Where presence lives
Presence must be **shared across all WebSocket servers**, because a user connected to server 1 must be visible to users on server 5. So presence lives in a **central store** — typically **Redis** — not in per-node memory.

### The heartbeat + TTL pattern

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WS Server
    participant R as Redis
    C->>S: connect (WebSocket)
    S->>R: SET presence:user:dev1 "online" EX 60
    Note over R: TTL 60s — auto-expires if not refreshed
    loop every 30s
        C->>S: heartbeat / activity
        S->>R: EXPIRE presence:user:dev1 60  (refresh TTL)
    end
    Note over R: if no refresh, key expires → user "offline"
```

- On connect, the server writes a presence key with a TTL (e.g. 60s).
- On each heartbeat/activity, the server **refreshes the TTL** (resets the countdown).
- If the TTL expires (no refresh), the key disappears — the user is considered offline. This handles **abrupt death** without needing a close frame.
- On a clean disconnect, the server can delete the key immediately (faster than waiting for TTL).

### Device lists
A user can be online on many devices. Model presence **per device**, then aggregate:

```
presence:user:42:dev1  -> "online"   (TTL 60)
presence:user:42:dev2  -> "online"   (TTL 60)
presence:user:42:dev3  -> "away"     (TTL 60)
```

A user is "online" if **any** device key is live. Use a Redis **set** of device ids per user, or a hash, to aggregate:

```
presence:user:42  -> {dev1: online, dev2: online, dev3: away}
```

### Consistency
Presence is **eventually consistent** — there's a window (up to the TTL) where a user who just disconnected still shows online. This is acceptable: the TTL bounds the staleness. You trade **immediate accuracy** for **simplicity and crash-safety** (no need to detect every abrupt death instantly).

### Stale state
Stale presence happens when:
- A connection dies abruptly and the TTL hasn't expired yet (shows online for up to TTL seconds).
- A server crashes and its connections' presence keys linger until TTL expiry.
- A user is idle but the app keeps the socket alive (shows online when they're actually away).

Mitigations: short TTLs (faster expiry, more writes), explicit "away" state from client activity, and server-side cleanup on crash.

## Code Example

### FastAPI — set presence on connect, refresh on heartbeat, expire on disconnect

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")
PRESENCE_TTL = 60  # seconds

def presence_key(user_id: str, device_id: str) -> str:
    return f"presence:{user_id}:{device_id}"

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket, user_id: str, device_id: str):
    await ws.accept()
    key = presence_key(user_id, device_id)
    await r.set(key, "online", ex=PRESENCE_TTL)
    try:
        while True:
            msg = await ws.receive_text()
            # any activity refreshes presence
            await r.expire(key, PRESENCE_TTL)
            # ... handle message ...
    except WebSocketDisconnect:
        pass
    finally:
        await r.delete(key)   # clean disconnect → remove immediately
```

### Aggregating device presence

```python
async def is_online(user_id: str) -> bool:
    # any live device key means online
    keys = [f"presence:{user_id}:{d}" for d in await device_ids(user_id)]
    return any(await r.exists(*keys) for keys in [keys]) if keys else False
```

> [!note] Redis data structures
> Use **keys with TTL** for per-device presence, or a **hash** `presence:user:42` with per-field TTL (Redis 7+ supports field-level TTL). A **set** of device ids per user makes aggregation easy. Choose based on whether you need per-device granularity and how you query.

## Architecture Example

```mermaid
flowchart LR
    C1[User A phone] -->|WS| S1[WS server 1]
    C2[User A laptop] -->|WS| S2[WS server 2]
    C3[User B] -->|WS| S1
    S1 -->|SET presence EX 60| R[(Redis)]
    S2 -->|SET presence EX 60| R
    S1 -->|read presence| R
    S2 -->|read presence| R
    R -->|pub/sub presence change| S1
    R -->|pub/sub presence change| S2
```

- All servers read/write the **same Redis** presence store.
- Presence changes are **published** so other servers can push live updates to their clients.
- A user's devices may be on **different servers** — Redis unifies them.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Accuracy | Eventually consistent | stale up to TTL after abrupt death |
| Crash-safety | High | TTL auto-expires without cleanup |
| Write load | Moderate | one SET/EXPIRE per heartbeat per device |
| Read load | High | presence checked constantly by clients |
| Complexity | Low | just keys + TTL + a set/hash |
| Scalability | Good | Redis handles it; shard by user if needed |
| Staleness | Bounded | by TTL choice (shorter = fresher, more writes) |

## Common Mistakes
- **No TTL** — presence keys never expire; dead users show online forever.
- **TTL too long** — users show online for minutes after leaving.
- **TTL too short** — flapping online/offline under network jitter.
- **Per-node presence only** — users on other servers can't see each other.
- **Not refreshing on activity** — idle-but-connected users expire.
- **Treating presence as a boolean set once** — it's a lease that must be renewed.
- **Ignoring device granularity** — you can't tell "online on phone" from "online on laptop".

## When To Use
- Any system where users need to know availability: chat, collaboration, gaming, live dashboards, call/meeting apps.

## When NOT To Use
- Systems with no notion of availability (pure data pipelines).
- When you need **exact** online/offline with zero staleness — presence is inherently eventually consistent; use explicit connect/disconnect events instead (but you still can't detect abrupt death instantly).

## Related Concepts
- [[WebSocket Connections]] — presence is derived from live connections.
- [[Reconnection]] — reconnect refreshes presence.
- [[Multi-Device Synchronization]] — per-device presence feeds device lists.
- [[Scaling WebSocket Servers]] — presence must be central, not per-node.
- [[Redis]] — the store that makes presence shared and TTL-based.

## Case Study
**Chat application.** When Alice opens the app, her phone connects a WebSocket; the server writes `presence:alice:phone` with a 60s TTL and publishes "Alice online" so her contacts see a green dot. Every 30s heartbeat refreshes the TTL. When Alice's phone loses signal, the socket dies abruptly; the server doesn't know immediately, but 60s later the key expires and contacts see her go offline. If Alice is also logged in on her laptop, the laptop's key keeps her "online" even after the phone drops — presence is **per-device, aggregated per user**. This same pattern powers "is this teammate available?" in collaboration tools and "is this player in a match?" in games.

## Quiz
<details>
<summary>1. Why is presence stored in Redis rather than in each WebSocket server's memory?</summary>
Because a user's devices can be connected to different servers, and users on server 5 must see presence of users on server 1. A central store (Redis) gives every server a shared, consistent view, and Redis's TTL feature makes expiry automatic and crash-safe.
</details>

<details>
<summary>2. How does the TTL pattern handle a user whose connection dies abruptly with no close frame?</summary>
The presence key has a TTL (e.g. 60s) that is refreshed on each heartbeat. If the connection dies, no more heartbeats arrive, the TTL expires, and the key disappears — the user is considered offline. This requires no close frame and is crash-safe.
</details>

<details>
<summary>3. What's the tradeoff between a short and a long presence TTL?</summary>
A short TTL detects offline faster (less stale "online") but causes more writes and can flap online/offline under network jitter. A long TTL is cheaper and more stable but shows users as online for longer after they actually leave. Choose based on how quickly you need availability to update.
</details>

> [!challenge] Senior Engineer Challenge
> A user is online on 3 devices across 2 servers. Their phone's connection dies abruptly. Design the presence update so that (a) the user stays "online" because the laptop is still connected, (b) the phone's device disappears from the device list after the TTL, and (c) other users' clients get a live update without polling. Where does the aggregation happen, and how do you avoid a thundering herd of presence reads when 10k users come online at once?

---
> [!info] Next
> [[Message Delivery]] · Back to [[Software Architecture Roadmap]]
