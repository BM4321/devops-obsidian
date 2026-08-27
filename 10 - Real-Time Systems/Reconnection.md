---
title: "Reconnection"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[Message Delivery]]"
  - "[[Idempotency]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Message Delivery]]"
  - "[[Offline Messaging]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Idempotency]]"
tags:
  - concept
  - real-time
  - reconnection
  - resilience
---

# Reconnection

## Definition
**Reconnection** is the client's strategy for re-establishing a dropped WebSocket and **resyncing** to the correct state — catching up on messages missed while disconnected, without losing or duplicating any. It combines **exponential backoff with jitter** (to avoid hammering the server) with **idempotent re-delivery** (to avoid duplicates).

## Why It Exists
Connections **will** drop. Networks are unreliable: NAT timeouts, proxy resets, mobile signal loss, server restarts, load-balancer rebalancing. A robust real-time client must:

- **Reconnect** automatically (not wait for the user to notice).
- **Not hammer the server** when thousands of clients reconnect at once (thundering herd).
- **Resync** to the correct state — it missed messages while offline.
- **Avoid duplicates** — the server may have delivered a message that the client processed but whose ack was lost.

Reconnection is the difference between a demo and a production system. It's the client-side half of the delivery guarantees in [[Message Delivery]].

## Mental Model
Think of **rejoining a conversation after stepping out of the room**:

- You don't burst back in and demand everyone repeat everything at once (that's a thundering herd).
- You wait a moment, then ask "what did I miss?" (resync).
- You don't want to be told the same thing twice (dedupe).
- If the room is still busy, you wait a bit longer before asking again (backoff).

The client is the person stepping back in; the server is the person who tells you what you missed, using a **cursor** (last message you saw) to know where to start.

## How It Works

### 1. Why reconnects happen
- **Network drop**: NAT/proxy timeout, signal loss, Wi-Fi switch.
- **Server-side**: restart, crash, load-balancer rebalance, deployment.
- **Idle timeout**: no heartbeat, connection closed.

### 2. Exponential backoff + jitter
When a connection drops, the client retries with **exponential backoff** (wait longer each time) plus **jitter** (randomize the wait) to avoid synchronized retries:

```
attempt 1: wait ~1s
attempt 2: wait ~2s
attempt 3: wait ~4s
attempt 4: wait ~8s
... capped at, say, 30s
```

**Jitter** (randomizing each wait) is critical: without it, if 10,000 clients drop at once, they all retry at the same times — a **thundering herd** that crashes the server. Jitter spreads the retries.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: connect
    Note over C,S: connection drops
    C-->>C: wait ~1s (backoff + jitter)
    C->>S: reconnect attempt 1
    Note over C,S: fails
    C-->>C: wait ~2s
    C->>S: reconnect attempt 2
    Note over C,S: fails
    C-->>C: wait ~4s
    C->>S: reconnect attempt 3
    S-->>C: connected
    C->>S: resync (send last seen cursor)
    S-->>C: missed messages since cursor
    C-->>S: ack each
```

### 3. Resync (catch up on missed messages)
On reconnect, the client tells the server **where it left off** — a cursor (last message id / sequence it processed). The server returns all messages after that cursor:

```python
# client sends its cursor on reconnect
{"type": "resync", "last_seq": 42}
# server returns messages with seq > 42
```

The cursor is the key to resync. It must be **persisted client-side** (so it survives app restarts) and **monotonic** (so the server knows where to resume).

### 4. Idempotent re-delivery
The tricky case: the client processed message 42 and sent an ack, but the ack was lost before the connection dropped. On reconnect, the server (at-least-once) re-delivers message 42. The client must **dedupe** by message id so it doesn't process 42 twice:

```python
seen: set[str] = set()   # persisted message ids

async def on_message(msg):
    if msg["id"] in seen:
        return   # duplicate from re-delivery
    seen.add(msg["id"])
    # ... process ...
```

So resync uses the **cursor** (for efficiency — don't resend everything) and **dedupe** (for correctness — handle the ack-lost case). See [[Idempotency]].

### 5. Detecting duplicates
Duplicates are detected by **message id** (a unique id assigned by the server on persist). The client keeps a set of recently-seen ids and drops repeats. The cursor alone isn't enough because the ack-lost case means the server may re-send a message the client already has.

## Code Example

### Client (Dart/Flutter) — reconnect with backoff + jitter + resync

```dart
import 'dart:async';
import 'dart:math';

class ChatClient {
  WebSocket? _ws;
  int _lastSeq = 0;          // persisted cursor
  final Set<String> _seen = {};  // dedupe set

  Future<void> connect() async {
    var attempt = 0;
    while (true) {
      try {
        _ws = await WebSocket.connect('wss://chat.example.com/socket');
        attempt = 0;
        _ws!.add(jsonEncode({'type': 'resync', 'last_seq': _lastSeq}));
        _ws!.listen(_onMessage);
        return;
      } catch (_) {
        attempt++;
        final delay = min(30, pow(2, attempt).toInt()) * 1000;
        final jitter = Random().nextInt(1000);   // spread the herd
        await Future.delayed(Duration(milliseconds: delay + jitter));
      }
    }
  }

  void _onMessage(dynamic data) {
    final msg = jsonDecode(data);
    if (msg['type'] == 'message') {
      if (_seen.contains(msg['id'])) return;   // dedupe
      _seen.add(msg['id']);
      _lastSeq = max(_lastSeq, msg['seq']);    // advance cursor
      // ... render ...
    }
  }
}
```

### Server (FastAPI) — resync from cursor

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket, room_id: str):
    await ws.accept()
    while True:
        payload = await ws.receive_json()
        if payload["type"] == "resync":
            last_seq = payload["last_seq"]
            # return all messages after the cursor
            msgs = await r.lrange(f"room:{room_id}:messages", last_seq, -1)
            for m in msgs:
                await ws.send_text(m)
```

## Architecture Example

```mermaid
flowchart LR
    C[Client] -->|connect| LB[WS-aware LB]
    LB --> S1[WS server 1]
    LB --> S2[WS server 2]
    S1 -->|read history| DB[(Message store)]
    S2 -->|read history| DB
    C -->|resync cursor| S1
    S1 -->|missed messages| C
```

- On reconnect, the client may land on a **different server** (LB rebalance). The message store (Redis/DB) is shared, so resync works regardless of which server handles the reconnect.
- The **cursor** and **dedupe set** are client-side; the **message store** is server-side.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reliability | High | auto-reconnect + resync |
| Duplicates | Avoided | via dedupe by message id |
| Server load | Controlled | backoff + jitter prevent thundering herd |
| Complexity | Medium | backoff, cursor, dedupe, resync |
| Latency on reconnect | Higher | backoff means delayed reconnect |
| State | Client + server | cursor client-side, history server-side |

## Common Mistakes
- **No backoff** — reconnect immediately in a tight loop, hammering the server.
- **No jitter** — synchronized retries cause a thundering herd after a mass disconnect.
- **No resync** — the client reconnects but misses everything sent while offline.
- **No dedupe** — the ack-lost case causes duplicate messages.
- **Cursor not persisted** — app restart loses position, causing re-delivery or gaps.
- **Infinite immediate retry** — must cap backoff and eventually give up / notify the user.
- **Resync by timestamp** — timestamps are unreliable; use a monotonic sequence cursor.

## When To Use
- Any persistent real-time connection that can drop: chat, live dashboards, collaboration, gaming, telemetry.

## When NOT To Use
- Stateless request/response (HTTP) — the client just re-issues the request.
- One-way push where loss is acceptable (SSE auto-reconnects but you may not need resync).

## Related Concepts
- [[WebSocket Connections]] — the lifecycle that breaks and must be re-established.
- [[Message Delivery]] — reconnection is the client half of delivery guarantees.
- [[Offline Messaging]] — resync is how offline messages are delivered on reconnect.
- [[Multi-Device Synchronization]] — each device reconnects and resyncs independently.
- [[Idempotency]] — dedupe makes re-delivery safe.

## Case Study
**Chat application.** Alice's phone loses signal mid-conversation. The WebSocket drops. The client starts reconnecting with exponential backoff + jitter (1s, 2s, 4s...). When signal returns, it reconnects — possibly to a different server — and sends its cursor `{last_seq: 42}`. The server returns messages 43–50 that Alice missed. One of those (43) was actually delivered before the drop but its ack was lost, so the server re-sends it; the client's dedupe set drops it. Alice sees messages 43–50 exactly once, in order, with no gap and no duplicate. The same reconnection logic powers live dashboards (a browser tab that reconnects after a network blip) and collaborative editors (a client that resyncs edits after a drop).

## Quiz
<details>
<summary>1. Why is jitter essential in reconnection backoff?</summary>
Without jitter, if thousands of clients drop at once, they all retry at the same times — a thundering herd that can crash the server. Jitter randomizes each retry delay, spreading the reconnects over time.
</details>

<details>
<summary>2. What is a resync cursor and why must it be persisted client-side?</summary>
A cursor is the last message sequence the client processed. On reconnect, the client sends it and the server returns all messages after it. It must be persisted so it survives app restarts — otherwise the client loses its position and either re-delivers old messages or misses new ones.
</details>

<details>
<summary>3. Why is the cursor alone not enough to avoid duplicates?</summary>
Because of the ack-lost case: the client may have processed message 43 and sent an ack, but the ack was lost before the drop. On reconnect, the server (at-least-once) re-sends 43. The cursor can't distinguish "I never got 43" from "I got 43 but my ack was lost." Dedupe by message id handles this.
</details>

> [!challenge] Senior Engineer Challenge
> A mobile network outage drops 50,000 clients simultaneously. Design the reconnection strategy so the servers survive. Consider: (a) how backoff + jitter are tuned, (b) how the server handles the burst of resync requests (each reading history from Redis), (c) how you avoid a thundering herd on the message store, and (d) how you detect that a client has given up vs. is still retrying. What happens to presence during the outage, and how does it recover?

---
> [!info] Next
> [[Offline Messaging]] · Back to [[Software Architecture Roadmap]]
