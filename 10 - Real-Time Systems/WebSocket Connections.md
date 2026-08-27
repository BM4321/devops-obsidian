---
title: "WebSocket Connections"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSockets]]"
  - "[[TCP]]"
  - "[[HTTP]]"
related:
  - "[[Presence]]"
  - "[[Reconnection]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Load Balancer]]"
tags:
  - concept
  - real-time
  - websocket
  - networking
---

# WebSocket Connections

## Definition
A **WebSocket connection** is a persistent, full-duplex, message-based channel between a client and a server, established by an HTTP upgrade and then carried over a single TCP socket. This note is about the *lifecycle and management* of that connection on the server: how it's born (handshake), how it's framed, how it stays alive (heartbeats), how the server tracks thousands of them, and how it dies — cleanly or not.

## Why It Exists
A WebSocket is not a magic pipe; it is a **long-lived, stateful resource** that the server must actively manage. Unlike a REST request (open, respond, close in milliseconds), a WebSocket can live for hours or days. That means the server must:

- **Track** every open connection (who is it, which room, which device).
- **Keep it alive** through NAT timeouts and idle proxies.
- **Detect death** — a client that vanished without a clean close.
- **Clean up** state when a connection ends, so memory and presence don't leak.

If you treat a WebSocket like a fire-and-forget socket, you get silent disconnects, zombie connections, leaked memory, and stale presence. Understanding the lifecycle is the foundation for everything else in this stage.

## Mental Model
Think of a **phone call on a shared office line**:

- The **handshake** is dialing and the other side picking up ("hello, this is the server, we're connected").
- **Frames** are the individual sentences you speak — each is a self-contained unit.
- **Heartbeats** are the "are you still there?" check-ins so you don't keep talking to a dead line.
- **Closing** is hanging up politely (a goodbye frame) vs. the line going dead mid-sentence (an abrupt drop you must detect).

The server is the **switchboard operator** juggling thousands of calls at once: it must know which line belongs to which caller, keep each alive, and notice when one goes silent.

## How It Works

### 1. The upgrade handshake
The connection starts as a normal HTTP request and is upgraded:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP established
    C->>S: HTTP GET /socket<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Key: <random base64><br/>Sec-WebSocket-Version: 13
    S-->>C: HTTP/1.1 101 Switching Protocols<br/>Upgrade: websocket<br/>Sec-WebSocket-Accept: <SHA1(key+GUID)>
    Note over C,S: Now speaking WebSocket frame protocol
    C->>S: Text frame "hello"
    S-->>C: Text frame "hi" (server can push anytime)
```

Key points:
- The `Sec-WebSocket-Key` is a random base64 value; the server returns `Sec-WebSocket-Accept = base64(SHA1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))`. This proves the server actually speaks WebSocket (not a random HTTP endpoint).
- **Authentication happens here, before or during the handshake** (cookie, token in query/header, or a subprotocol). Once upgraded, you can't easily re-authenticate, so validate identity at upgrade time.
- The reverse proxy / load balancer must forward the `Upgrade` and `Connection` headers and then **tunnel** the stream (see [[Load Balancer]]).

### 2. Framing
After upgrade, data travels in **frames**:

| Opcode | Meaning |
|--------|---------|
| `0x1` | Text frame (UTF-8) |
| `0x2` | Binary frame |
| `0x8` | Close frame |
| `0x9` | Ping frame |
| `0xA` | Pong frame |

Each frame has a small header (opcode, length, mask bit). **Client→server frames must be masked** (a 4-byte mask key) to prevent cache-poisoning attacks; server→client frames are unmasked. A message can span multiple frames (fragmentation), but for chat you usually send one frame per message.

### 3. Heartbeats / keepalive
Idle TCP connections are silently dropped by NATs and proxies that time out idle mappings. To keep the connection alive *and* detect death, use **application-level ping/pong**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    S->>C: Ping frame
    C-->>S: Pong frame
    Note over S: connection alive
    S->>C: Ping frame
    Note over S: no pong within timeout
    S-->>S: close connection, mark offline
```

- The server sends a **ping** every N seconds (e.g. 30s); the client must reply with a **pong**.
- If no pong within a timeout (e.g. 2× the interval), the server considers the connection dead and closes it.
- The client can also send pings to keep the server honest and to detect a dead server.
- WebSocket has a built-in ping/pong opcode, but many libraries implement heartbeat at the **application layer** (a JSON `{"type":"ping"}`) so it can carry data and be handled uniformly.

### 4. Server-side connection management
A real server holds **thousands** of connections. It must maintain a registry:

```python
# Conceptual: a connection registry keyed by user/device
connections: dict[str, WebSocket] = {}   # device_id -> socket
```

The server must:
- **Register** on accept (map device/user → socket).
- **Deregister** on close (remove from registry, update presence).
- **Iterate** to broadcast to a room (fan-out).
- **Track** per-connection metadata: user id, device id, room membership, last-seen, auth token.

### 5. When a connection dies
A connection dies in two ways:

- **Clean close:** either side sends a `Close` frame (opcode `0x8`) with a status code and reason. The server can run cleanup deterministically.
- **Abrupt death:** the TCP connection breaks (network drop, client killed, phone lost signal) with **no close frame**. The server only finds out when:
  - A heartbeat ping goes unanswered, or
  - A write fails (e.g. `BrokenPipeError` / `ConnectionResetError`).

This is why **heartbeats are mandatory** — without them, an abruptly-dead client looks online forever.

## Code Example

### Server (FastAPI) — accept, register, heartbeat, cleanup

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
import asyncio

app = FastAPI()
connections: dict[str, WebSocket] = {}   # device_id -> socket

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket, device_id: str):
    await ws.accept()
    connections[device_id] = ws
    try:
        while True:
            # receive_text blocks until a frame arrives; a dead socket
            # raises here, which is how we detect abrupt death
            msg = await ws.receive_text()
            await ws.send_text(f"echo: {msg}")
    except WebSocketDisconnect:
        pass
    finally:
        connections.pop(device_id, None)   # always clean up
```

### Heartbeat loop (server-side)

```python
async def heartbeat(ws: WebSocket, interval: float = 30.0, timeout: float = 60.0):
    while True:
        await asyncio.sleep(interval)
        try:
            # send a ping; if the socket is dead this raises
            await ws.send_text('{"type":"ping"}')
        except Exception:
            await ws.close()
            return
```

> [!note] Library reality
> FastAPI/Starlette's `receive_text()` raises `WebSocketDisconnect` on a clean close and raises a connection error on an abrupt drop. Many production stacks (e.g. `websockets` library, Socket.IO) implement ping/pong and timeout detection for you — but you must still understand the mechanism to tune it and to handle the cleanup correctly.

## Architecture Example

```mermaid
flowchart LR
    C1[Client A] -->|wss| LB[WS-aware LB]
    C2[Client B] -->|wss| LB
    LB --> S1[WS server 1]
    LB --> S2[WS server 2]
    S1 -->|connection registry| R1[(node-local state)]
    S2 -->|connection registry| R2[(node-local state)]
    S1 <-->|pub/sub| REDIS[(Redis)]
    S2 <-->|pub/sub| REDIS
```

- Each server keeps its **own** connection registry in memory (fast, node-local).
- Cross-server messaging goes through **Redis pub/sub** (see [[Scaling WebSocket Servers]]).
- The load balancer must be **WS-aware / L4** and use **sticky sessions** so a client's frames keep hitting the same backend (see [[Load Balancer]]).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Latency | Very low | persistent, no per-message handshake |
| Connection count | High | each client holds a TCP socket + memory |
| Server memory | Significant | per-connection buffers, registries |
| Statefulness | High | connection is stateful; hard to move between nodes |
| Heartbeat cost | Low | a few bytes every ~30s per connection |
| Failure detection | Delayed | only via heartbeat/write failure, not instant |
| Scaling | Hard | sticky sessions + central broker needed |

## Common Mistakes
- **No heartbeat** — idle connections die silently; dead clients look online forever.
- **Not cleaning up on close** — leaked sockets and stale presence entries.
- **Assuming clean close** — most deaths are abrupt; you must detect via heartbeat/write failure.
- **Authenticating after upgrade** — do it at handshake time, not after.
- **Blocking the event loop** — a slow synchronous operation in the handler stalls all connections on that worker.
- **Ignoring backpressure** — a slow client receiving a flood must not block the server (use bounded queues / drop or buffer).
- **Not handling the reverse proxy** — if the proxy buffers or doesn't forward `Upgrade`, the connection breaks.

## When To Use
- Any persistent bidirectional channel: chat, live dashboards, collaborative editing, presence, multiplayer, telemetry streaming.

## When NOT To Use
- One-way server→client push → **SSE** is simpler and auto-reconnects.
- Infrequent updates → plain HTTP polling is stateless and fine.
- Unidirectional request/response → REST.

## Related Concepts
- [[WebSockets]] — the protocol this note builds on.
- [[TCP]] — the underlying reliable, ordered transport.
- [[HTTP]] — the protocol the handshake upgrades from.
- [[Presence]] — depends on connection lifecycle (online = has a live connection).
- [[Reconnection]] — what happens when a connection dies and the client comes back.
- [[Scaling WebSocket Servers]] — managing connections across many nodes.
- [[Load Balancer]] — must carry upgrades and stick sessions.

## Case Study
**Chat application.** Every connected user holds one WebSocket. The server registers each socket keyed by `(user_id, device_id)`, runs a 30s heartbeat, and broadcasts room messages to the sockets in that room. When a user's phone loses signal, the TCP connection breaks with no close frame; the server only notices when the next heartbeat ping fails or a write raises, then it removes the socket and flips presence to offline. When the phone reconnects, the client opens a fresh WebSocket and the server re-registers it and resyncs missed messages (see [[Reconnection]]). The same lifecycle powers live dashboards (a socket per browser tab) and collaborative editors — the mechanism is identical, only the payload differs.

## Quiz
<details>
<summary>1. What exactly happens during the WebSocket upgrade handshake, and why does the server return Sec-WebSocket-Accept?</summary>
The client sends an HTTP GET with `Upgrade: websocket`, `Connection: Upgrade`, a random `Sec-WebSocket-Key`, and version 13. The server replies `101 Switching Protocols` with `Sec-WebSocket-Accept = base64(SHA1(key + GUID))`. The accept value proves the server genuinely speaks WebSocket (it knows the magic GUID), and from then on the same TCP connection speaks the frame protocol.
</details>

<details>
<summary>2. Why is a heartbeat mandatory, and what does it actually detect?</summary>
Idle TCP connections are silently dropped by NATs and proxies, and abrupt client death sends no close frame. A heartbeat (ping → pong) both keeps the mapping alive and lets the server detect a dead peer when a pong doesn't arrive within the timeout — so it can close and clean up instead of leaving a zombie connection that looks online.
</details>

<details>
<summary>3. What's the difference between a clean close and an abrupt death, and how does the server handle each?</summary>
A clean close is a `Close` frame (opcode 0x8) with a status code — the server runs deterministic cleanup. An abrupt death is a broken TCP connection with no close frame; the server only detects it via a failed heartbeat or a failed write, then closes and cleans up. This is why you must always deregister in a `finally` block and why heartbeats are essential.
</details>

> [!challenge] Senior Engineer Challenge
> You run 5 WebSocket servers behind a sticky-session load balancer. A user's connection to server 3 dies abruptly. Their client reconnects and the load balancer routes them to server 5. What state is lost, what must be resynced, and how do you ensure the user doesn't miss messages or see duplicates? Sketch the reconnect + resync flow and identify where Redis must be involved.

---
> [!info] Next
> [[Presence]] · Back to [[Software Architecture Roadmap]]
