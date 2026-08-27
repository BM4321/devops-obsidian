---
title: "WebSockets API"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[API Design]]"
  - "[[WebSockets]]"
related:
  - "[[WebSockets]]"
  - "[[REST]]"
  - "[[Event-Driven APIs]]"
  - "[[Real-Time Systems]]"
tags:
  - concept
  - api
  - realtime
---

# WebSockets API

> [!abstract] One-line summary
> A WebSocket API is a **long-lived, bidirectional, full-duplex** connection over a single TCP socket — used when a contract needs to push live events to clients (like a chat), rather than the request/response of REST.

## Definition

WebSockets is a protocol that upgrades an HTTP connection to a persistent, bidirectional, full-duplex channel. The **WebSocket API** is the *contract* over that channel: how messages are framed, what events are defined (`open`, `message`, `close`, `error`), what the payload shapes are, and how reconnection and ordering work. It's not "REST over a socket" — it's a different interaction model where either side can send at any time.

## Why It Exists

REST (request/response) is fundamentally **client-pulled**: a client asks, the server answers. But chat, live typing, presence, notifications, and shared cursors are **server-pushed** — the server must deliver an event *without* the client asking. Polling (repeatedly asking) wastes bandwidth, adds latency (up to the poll interval), and floods the API under load. WebSockets solve: **low-latency push**, **fewer requests**, and **a continuous connection** for real-time state. For the chat case study, this is the difference between messages arriving instantly vs within a polling tick.

## Mental Model

REST is like **email**: you send a message, wait, get a reply — each exchange is a separate round trip. A WebSocket is like a **phone call**: once the line is open, either person can speak at any time, and they share one continuous channel (both directions, simultaneously). The "phone line" stays open until someone hangs up.

A WebSocket connection is a **single duplex pipe**; the API defines the *protocol* of the conversation over it (like the words you can say on the phone), separate from the transport being open.

## How It Works

### The handshake (upgrade)
The connection starts as HTTP, then upgrades:

```
Client → GET /chat HTTP/1.1
         Upgrade: websocket
         Connection: Upgrade
         Sec-WebSocket-Key: <base64>
Server → HTTP/1.1 101 Switching Protocols
         Upgrade: websocket
         Connection: Upgrade
         Sec-WebSocket-Accept: <computed>
```

After `101`, both sides can send **frames** freely.

### Message framing
Messages are sent as frames over the single connection: **text frames** (UTF-8 JSON), **binary frames**, and control frames (`ping`/`pong`, `close`). The API typically defines messages as JSON objects with a `type`/`event` discriminator:

```json
{ "type": "message", "payload": { "id": 77, "text": "hi", "author": "alice" } }
{ "type": "typing",   "payload": { "user": "bob" } }
{ "type": "presence", "payload": { "user": "alice", "status": "online" } }
```

### The event API (client side)
The contract is expressed as **events**, not endpoints:

```mermaid
sequenceDiagram
    participant C as Client
    participant W as WebSocket server
    C->>W: HTTP upgrade (101)
    Note over C,W: connection OPEN
    W-->>C: event: "message" {id, text, author}
    W-->>C: event: "presence" {user, status}
    C->>W: event: "typing" {conversation_id}
    W-->>C: event: "delivered" {id}
    W-->>C: event: "error" {code}
    C->>W: close (1000 normal)
```

### Reconnection
Connections drop (networks, proxies, idle timeouts). The client must **reconnect** and re-sync state. Use an exponential-backoff + jitter, send a **resume/ack** token so the server can catch the client up on missed messages. See [[Reconnection]] and [[Message Delivery]].

## Example

Chat app live channel:
- Client connects to `wss://chat.example.com/v1/ws`.
- Server pushes `message` events for new messages, `presence` for online/offline, `typing` indicators.
- Client sends `typing` and `ping` events.
- On disconnect, client reconnects with a `resume` cursor; server replays missed `message` events.

## Code Example

Python + FastAPI (WebSocket endpoint):

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active = {}
    async def connect(self, ws: WebSocket, room: str):
        await ws.accept()
        self.active.setdefault(room, []).append(ws)
    async def send(self, room: str, event: dict):
        for ws in self.active.get(room, []):
            await ws.send_json(event)

manager = ConnectionManager()

@app.websocket("/v1/rooms/{room}")
async def room_ws(ws: WebSocket, room: str):
    await manager.connect(ws, room)
    try:
        while True:
            data = await ws.receive_json()  # e.g. {"type":"ping"}
            if data["type"] == "ping":
                await ws.send_json({"type": "pong"})
    except WebSocketDisconnect:
        manager.active[room].remove(ws)
```

### TypeScript client — the event API + reconnection:

```ts
type Handler = (payload: any) => void;

class ChatSocket {
  private ws: WebSocket;
  private handlers: Record<string, Handler[]> = {};
  private resumeId: string | null = null;

  constructor(private url: string) {}

  connect() {
    this.ws = new WebSocket(this.url);
    this.ws.addEventListener("open", () => this.emit("open"));
    this.ws.addEventListener("message", (e) => {
      const msg = JSON.parse(e.data);
      (this.handlers[msg.type] || []).forEach((h) => h(msg.payload));
    });
    this.ws.addEventListener("close", () => this.reconnect()); // backoff+retry
    this.ws.addEventListener("error", () => this.ws.close());
  }

  on(type: string, handler: Handler) {
    (this.handlers[type] ||= []).push(handler);
  }

  send(type: string, payload: any) {
    this.ws.send(JSON.stringify({ type, payload, resume_id: this.resumeId }));
  }
}
```

## Architecture Example

REST for the "pull/history" path, WebSocket for the "live push" path — the two coexist:

```mermaid
flowchart LR
    Client -->|REST: GET history, send| REST[API]
    Client -->|WS: live events| LB2[WS gateway]
    LB2 --> ConnMgr[Connection manager / Redis pub-sub]
    REST --> DB[(DB)]
    ConnMgr --> R[(Redis pub/sub)]
    R --> Services[Services push events]
```

The WS gateway must be **stateful** (holds connections), so scaling means sticky routing or a shared pub/sub (Redis) to fan out events to whichever node holds a given connection. That is the hard part of scaling WebSockets — see [[Real-Time Systems]] and [[Scaling WebSocket Servers]].

## Tradeoffs

| Criterion | REST | WebSockets |
|-----------|------|-----------|
| Latency (push) | High (poll) | Low (instant push) |
| Direction | Client→server request/response | Bidirectional full-duplex |
| Connection | Ephemeral per request | Long-lived, stateful |
| Scalability | Trivial (stateless) | Hard (connection affinity, fan-out) |
| Load balancing | Stateless | Sticky connections needed |
| Offline/retry | Easy (re-request) | Must reconnect + resume |
| Tooling/caching | Excellent | Poor (no HTTP cache) |
| Fits | Resource pull | Live push |

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Persistent connections + fan-out infra |
| Complexity | Medium-High | State, reconnection, ordering |
| Performance | High for live push | Low-latency |
| Scalability | Medium | Stateful; harder to scale than REST |
| Reliability | Medium | Reconnection + resume is on you |
| Security | Medium | Auth during upgrade + message-level |
| Operational burden | High | Connection mgmt, monitoring |
| Dev experience | Medium | Real-time is more complex to debug |

## Common Mistakes

- **Using WebSockets for everything** when request/response (REST) or a simple push (SSE) suffices — adds statefulness for no benefit.
- **No reconnection logic / no resume** → dropped messages after a network blip.
- **Trying to use HTTP status codes** → WebSockets have no request/response statuses; use message-level `error` events.
- **Exponential backoff + jitter ignored** → reconnect-storm on server restart.
- **One giant monolithic message schema** instead of typed `type` events.
- **No ping/pong keepalive** → idle connections silently dropped by proxies.
- **Trusting origin / no auth at upgrade** → cross-site hijack.

## When To Use

- Real-time bidirectional (chat, collaboration, live notifications, dashboards, gaming).
- Server pushes need to reach the client with low latency.
- The client must stay continuously synchronized (presence, typing, read receipts).

## When NOT To Use

- Plain request/response data → REST.
- Occasional server→client notifications with no need for a persistent channel → **webhooks** (see [[Event-Driven APIs]]).
- High-latency-tolerant, infrequent updates → polling or webhooks are simpler and cheaper.
- When you need to push but the client is firewalled behind a one-way NAT/proxy → webhooks or SSE may fit better.

## Related Concepts
[[WebSockets]] · [[REST]] · [[Event-Driven APIs]] · [[Reconnection]] · [[Presence]] · [[Real-Time Systems]] · [[Scaling WebSocket Servers]]

## Case Study

The chat app is the textbook WebSocket case. REST carries history loading (`GET /v1/rooms/{id}/messages`) and message sends (idempotent), but **live delivery** of new messages, typing indicators, presence, and read receipts would be unbearable over polling (5–15s latency, wasted requests, throttled by mobile carriers).

The switch: a WebSocket endpoint `ws://chat.example.com/v1/rooms/{id}` that streams typed `message`/`typing`/`presence` events. The client connects on app start, reconnects with exponential backoff + a `resume_id`, and on resume the server replays missed `message` events so no message is lost. REST remains for durable history and non-real-time actions. The two coexist cleanly: **pull for the past, push for the present.**

## Quiz

<details>
<summary>1. WebSockets vs REST — when is WebSocket the right transport?</summary>
When the server must **push** events to clients with low latency and the connection is long-lived and bidirectional — chat, presence, typing, live feeds. When the model is request/response or the client only *occasionally* needs updates, REST (or webhooks/SSE) is simpler and cheaper.

</details>

<details>
<summary>2. A WebSocket has no HTTP status codes. How do you express an error in a WebSocket API?</summary>
You define an **application-level `error` event** in your message protocol (e.g. `{"type":"error","code":"NOT_MEMBER","message":...}`) and/or send a `1011` close code. The contract over the socket owns semantics, not HTTP.

</details>

<details>
<summary>3. Why must a WebSocket client implement reconnection with backoff, and what else must it handle?</summary>
Connections drop from network issues, proxies, and idle timeouts. The client must **reconnect with exponential backoff (+ jitter)** to avoid a reconnect-storm, and on resume it must **re-sync state** (a resume id) so messages sent while offline aren't lost. This is the hard part of WS.

</details>

<details>
<summary>4. Why is scaling WebSockets harder than scaling REST?</summary>
REST is **stateless** — any node serves any request. A WebSocket is a **stateful, long-lived connection pinned to one node**. To scale you must keep connections alive across nodes, route a client consistently to the same node, and **fan out** events to the right node via shared state (Redis pub/sub). That connection management + fan-out is the complexity.

</details>

<details>
<summary>5. You only need to send occasional notifications from the server to a client. Is WebSocket the right call?</summary>
Not necessarily. For infrequent, one-way push, a **webhook** (server calls the client's URL) or **SSE (Server-Sent Events)** is often cheaper and stateless. Reserve WebSockets for **bidirectional, low-latency, high-frequency** real-time needs — not for occasional one-way notifications.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You're scaling the chat WebSocket service from one node to many. Design the connection management and **fan-out** so that a message sent in room X reaches every connected client for room X regardless of which node holds each connection. 
> Consider: (1) do you route by room (stickiness) or fan out via a shared pub/sub (Redis)? (2) How does reconnection + resume stay correct when a client's node dies and reconnects elsewhere — where's the resume state stored? (3) How do you handle a burst of 10k clients connecting at once (connection storms)? (4) What happens when Redis (the fan-out) is temporarily down — do you buffer, drop, or fail? Cross-link to [[Scaling WebSocket Servers]], [[Redis]], and [[Real-Time Systems]]. Write the design and the failure modes you must engineer around.

---
> [!info] Next
> [[Event-Driven APIs]] · Back to [[Software Architecture Roadmap]]
