---
title: "WebSockets"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[TCP]]"
  - "[[HTTP]]"
related:
  - "[[HTTP]]"
  - "[[Reverse Proxy]]"
  - "[[Load Balancer]]"
  - "[[HTTPS]]"
  - "[[NAT]]"
tags:
  - concept
  - networking
  - real-time
  - protocol
---

# WebSockets

## Definition
**WebSockets** is a protocol that provides a **full-duplex, persistent, message-based** channel between a client and server over a **single TCP connection**. It starts life as a normal HTTP request and then **upgrades** the connection so that, after the handshake, either side can push frames at any time — the server is no longer limited to responding only when the client asks. It's the standard way to do real-time bidirectional communication on the web.

## Why It Exists

Plain **HTTP is request/response and unidirectional-ish**: the server can only send a response after the client sends a request. For real-time needs (chat, live notifications, collaborative editing, dashboards, gaming), this is broken:

- **HTTP polling**: client repeatedly re-asks ("any news?") — wasteful, laggy, floods the server.
- **Long-polling**: hold a request open until data arrives — still one direction, connection churn, head-of-line delays.

Developers needed a **persistent, bidirectional, low-latency** channel where the **server can push** without being asked. WebSockets fills exactly that gap: one TCP connection, both sides send messages freely, minimal per-message overhead after the handshake.

```mermaid
flowchart LR
    subgraph HTTP request/response
        C1[Client] -->|request| S1[Server]
        S1 -->|response| C1
    end
    subgraph WebSocket full-duplex
        C2[Client] <-->|both directions, anytime| S2[Server]
    end
```

## Mental Model
Think of a **two-way radio** vs **sending letters**:

- HTTP is letters: you send a letter (request), they reply (response). To get another reply you must send another letter, and you can't both talk at once.
- WebSocket is a **walkie-talkie / phone call you keep open**: once connected, either party can speak at any time, in both directions, with the connection staying open.

The crucial thing is the connection is **persistent and shared** — not a new connection per message. This is what makes server push natural.

## How It Works

### The upgrade handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP established
    C->>S: HTTP GET /chat HTTP/1.1<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Key: abc123<br/>Sec-WebSocket-Version: 13
    S-->>C: HTTP/1.1 101 Switching Protocols<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Accept: <derived>
    Note over C,S: Connection upgraded to WebSocket (frame protocol)
    C->>S: Text frame "hello"
    S-->>C: Text frame "hi!" (server can push anytime)
```

Step by step:
1. Client sends a normal **HTTP GET** with `Upgrade: websocket`, `Connection: Upgrade`, and a random base64 `Sec-WebSocket-Key`.
2. Server confirms with **`101 Switching Protocols`**, returning `Sec-WebSocket-Accept` (a hash of the key + a GUID) — this proves the server understood and agrees.
3. From then on, the **same TCP connection** speaks the **WebSocket frame protocol**, not HTTP. Both sides can send text/binary **frames** whenever they want.
4. WebSocket frames are **small** (a few bytes of overhead per message) vs. HTTP's full headers.

### Frames
- Messages are split into **frames** carrying an opcode (text `0x1`, binary `0x2`, close `0x8`, ping `0x9`, pong `0xA`), a length, and a payload.
- Text is UTF-8; binary is raw bytes.

### Heartbeat (ping/pong)
- Because idle TCP connections get dropped by proxies/NAT timeouts, WebSocket has **application-level heartbeat**: the server (or client) sends a **ping** frame; the peer replies with a **pong**. If no pong, the peer is considered dead and the connection is closed. This keeps NAT mappings and proxy sessions alive (see [[NAT]]).

### Connection state (client-side)
The `readyState` lifecycle: `CONNECTING → OPEN → CLOSING → CLOSED`.

### Comparison table

| | HTTP polling | SSE | WebSocket |
|--|-------------|-----|-----------|
| Direction | server→client | server→client | **both** (full-duplex) |
| Protocol | HTTP | HTTP (EventSource) | Upgrade to WS |
| Reconnects | manual | auto | manual |
| Binary | no | text only | yes |
| Browser support | universal | good | universal |

- **SSE** (Server-Sent Events) is one-way (server→client) but simpler and auto-reconnects; use it when you only need server push and want plain HTTP.

### Over a reverse proxy
The proxy must pass the **Upgrade/Connection** headers and switch to **tunneling** (not buffering) the stream. On Nginx: `proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "upgrade";` (see [[Reverse Proxy]]).

## Code Example

### Client (browser)

```javascript
const ws = new WebSocket("wss://chat.example.com/socket");
ws.onopen = () => ws.send("hello");
ws.onmessage = (e) => console.log("received:", e.data);
ws.onclose = () => console.log("closed");
```

### Client (Python — `websockets`)

```python
import asyncio, websockets

async def main():
    async with websockets.connect("wss://chat.example.com/socket") as ws:
        await ws.send("hello")
        reply = await ws.recv()
        print("received:", reply)

asyncio.run(main())
```

### Server (Python — FastAPI / uvicorn)

```python
from fastapi import FastAPI, WebSocket

app = FastAPI()

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket):
    await ws.accept()
    while True:
        msg = await ws.receive_text()     # receive
        await ws.send_text(f"echo: {msg}")  # push back (server can also send unsolicited)
```

### Test from the command line

```bash
# Use websocat if installed, else a tiny Python check
# python -m websockets ws://localhost:8000/ws
```

## Architecture Example

Real-time chat through a reverse proxy + load balancer:

```mermaid
flowchart LR
    C[Browser WS client] -->|wss| RP[Reverse proxy<br/>passes Upgrade]
    RP -->|WS tunnel| LB[Load balancer L4/WS-aware]
    LB --> S1[WS server 1]
    LB --> S2[WS server 2]
    S1 <--> R[(Redis pub/sub)]
    S2 <--> R
```
The servers share state (who's online, room membership) via **Redis pub/sub**, because a client connected to server 1 needs a message meant for someone on server 2. The LB must be **WS-aware or L4** so it doesn't break the upgraded connection; you then add **session affinity** so a client's multiple WS frames hit the same backend.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Latency | Very low | persistent, no handshake per msg |
| Bidirectionality | Yes | server push built-in |
| Overhead | Low after handshake | small frame headers |
| Connection count | High | each client holds a TCP socket |
| Scaling | Hard | stateful, sticky, broadcast fan-out |
| Complexity | Higher | lifecycle, reconnects, heartbeats |
| HTTP interop | Reduced | no caching, must proxy upgrades |

## Common Mistakes
- **Not handling reconnects** — the network will drop connections; you must reconnect and resync state.
- **No heartbeat** — idle connections get killed by NAT/proxies; silent disconnects.
- **Broadcasting to all** when you should filter by room/authorization — leaks data and load.
- **Ignoring backpressure** — a slow client receiving a flood must not block the server.
- **Buffering in the reverse proxy** — breaks real-time; must pass through upgrades.
- **Assume it replaces everything** — you still need auth on upgrade and app-level ack/idempotency.

## When To Use
- Real-time bidirectional: chat, notifications, live dashboards, collaborative editing, presence, multiplayer, streaming telemetry.

## When NOT To Use
- One-way server→client updates → **SSE** is simpler and auto-reconnects.
- Infrequent updates → periodic HTTP/HTTP polling is fine and stateless.
- Unidirectional request/response → plain HTTP/REST.

## Related Concepts
- [[HTTP]] — the protocol it upgrades from.
- [[TCP]] — the connection underneath (reliability, ordering).
- [[Reverse Proxy]] / [[Load Balancer]] — the infra that must carry upgrades.
- [[HTTPS]] — WebSockets should run over wss (TLS) for secure contexts.
- [[NAT]] — why heartbeats matter.
- [[Message Queues]] / [[Pub-Sub]] — the fan-out/scaling layer.

## Case Study
**Chat applications** — the curriculum's recurring through-line — are the canonical WebSocket use case. A chat backend holds one WebSocket per connected user, receives each typed message, persists it, then **publishes** it (Redis pub/sub) so the *other* user's server connection can push it to their browser instantly. Over HTTP this would be relentless polling with seconds of lag; over WebSocket it's a ~tens-of-ms push. Scaling means routing upgraded connections through a WS-aware load balancer, adding heartbeats, and reconnecting clients that drop. This is exactly why WebSockets power chat and why the stage index ([[Web & Network Fundamentals]]) feeds into STAGE 9 real-time work.

## Quiz
<details>
<summary>1. How does a connection become a WebSocket?</summary>
The client sends an HTTP GET with `Upgrade: websocket` + `Connection: Upgrade` + a `Sec-WebSocket-Key`; the server replies `101 Switching Protocols` with `Sec-WebSocket-Accept`. The TCP connection then switches to the WebSocket frame protocol — full-duplex and message-based.
</details>

<details>
<summary>2. What problem do ping/pong (heartbeat) frames solve?</summary>
Idle connections are silently dropped by proxies and NATs. A heartbeat (ping → pong) both keeps the mapping/session alive and lets either side detect a dead peer so it can close and reconnect instead of stalling.
</details>

<details>
<summary>3. Why do reverse proxies/load balancers need special handling for WebSockets, and what else must you do at scale?</summary>
They must forward the `Upgrade`/`Connection` headers and then tunnel the (stream without buffering a normal HTTP response. At scale you also need a WS-aware/L4 load balancer with connection stickiness and a shared bus (Redis pub/sub) so servers on different nodes can message each other's clients.
</details>

---
> [!info] Next
> [[Reverse Proxy]] · Back to [[Software Architecture Roadmap]]
