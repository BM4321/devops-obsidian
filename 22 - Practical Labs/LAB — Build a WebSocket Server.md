---
title: "LAB — Build a WebSocket Server"
type: lab
stage: "9 - Real-Time Systems"
difficulty: intermediate
status: pending
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[WebSockets]]"
  - "[[HTTP]]"
  - "[[TCP]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
  - "[[Reconnection]]"
tags:
  - lab
  - real-time
  - websocket
---

# LAB — Build a WebSocket Server

> [!abstract] Objective
> Build a FastAPI WebSocket server from scratch: accept the upgrade handshake, manage connections, run heartbeats, and handle clean and abrupt disconnects. You'll demonstrate you understand the connection lifecycle, not just that you can copy a framework example.

## Prerequisites
- [[WebSocket Connections]] — the lifecycle you're implementing.
- [[WebSockets]] — the protocol (handshake, framing, ping/pong).
- [[HTTP]] and [[TCP]] — the transport the upgrade happens over.

## Goal
Build: a WebSocket echo server that tracks connections, sends heartbeats, detects dead connections, and cleans up on disconnect.

## Requirements
- [ ] Accept WebSocket connections at `/socket`.
- [ ] Maintain a registry of connected clients (keyed by a client id).
- [ ] Send a heartbeat ping every 30s and close connections that don't respond.
- [ ] Echo messages back to the sender.
- [ ] Cleanly deregister clients on disconnect (clean and abrupt).
- [ ] Log connection open/close events.

## Step-by-Step

### Step 1: Project setup
```bash
mkdir ws-server && cd ws-server
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" websockets
```

### Step 2: Basic echo server
Create `main.py`:

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket):
    await ws.accept()
    try:
        while True:
            msg = await ws.receive_text()
            await ws.send_text(f"echo: {msg}")
    except WebSocketDisconnect:
        pass
```

Run with `uvicorn main:app --reload`. Test with a client (see below).

### Step 3: Connection registry
Add a registry keyed by client id:

```python
connections: dict[str, WebSocket] = {}

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket, client_id: str):
    await ws.accept()
    connections[client_id] = ws
    try:
        while True:
            msg = await ws.receive_text()
            await ws.send_text(f"echo: {msg}")
    except WebSocketDisconnect:
        pass
    finally:
        connections.pop(client_id, None)   # always clean up
```

### Step 4: Heartbeat
Add a heartbeat task that pings each connection and closes dead ones:

```python
import asyncio

async def heartbeat_loop():
    while True:
        await asyncio.sleep(30)
        for cid, ws in list(connections.items()):
            try:
                await ws.send_text('{"type":"ping"}')
            except Exception:
                await ws.close()
                connections.pop(cid, None)

@app.on_event("startup")
async def start():
    asyncio.create_task(heartbeat_loop())
```

### Step 5: Test client
Write a small Python client to verify:

```python
import asyncio, websockets

async def main():
    async with websockets.connect("ws://localhost:8000/socket?client_id=test1") as ws:
        await ws.send("hello")
        print(await ws.recv())

asyncio.run(main())
```

## Deliverables
- A working WebSocket server with a connection registry and heartbeat.
- A test client that connects, sends, and receives.
- A short note explaining how you detect abrupt death.

## Verification
- [ ] `uvicorn main:app` starts without errors.
- [ ] The test client connects and receives `echo: hello`.
- [ ] Kill a client abruptly (Ctrl-C) and confirm the server logs a disconnect and removes it from the registry.
- [ ] Confirm the heartbeat runs (log ping sends every 30s).

## Stretch Goals
- Add a `/broadcast` endpoint that sends a message to all connected clients.
- Add per-client metadata (e.g. user id, room) to the registry.
- Implement application-level ping/pong (JSON) instead of relying on the library.

## Common Pitfalls
- Forgetting to deregister in a `finally` block — leaks connections.
- Blocking the event loop with synchronous work — stalls all connections.
- Not handling abrupt death — dead clients stay in the registry.

## Reflection Questions
- How does the server detect a client that died without a close frame?
- What happens to the registry if the server crashes?
- Where would this break at scale?

---
> [!info] Related
> [[LAB — Build a Real-Time Chat]] · [[LAB — Scale a WebSocket Server]] · [[WebSocket Connections]]
