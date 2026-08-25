---
title: "Project 4 — Real-Time Application"
type: project
stage: "9 - Real-Time Systems"
status: not-started
prerequisites:
  - "[[Real-Time Systems]]"
  - "[[Project 3 — Production-Style Backend API]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 4 — Real-Time Application

> [!abstract] Outcome
> Build a real-time app using WebSockets: live updates pushed to clients, presence, and connection management. Proves you understand real-time communication and connection lifecycle.

## Requirements
Add real-time features to the Project 3 backend: a **notification feed** where events appear live on connected clients, with online/offline presence.

## Feature List
- [ ] WebSocket server on FastAPI (see [[LAB — Build a WebSocket Server]])
- [ ] Clients connect, authenticate, and subscribe
- [ ] Server pushes live events (e.g., "task created") to subscribers
- [ ] Presence tracking (who's connected)
- [ ] Heartbeats to detect dead connections
- [ ] Reconnection logic on the client (see [[Reconnection]])
- [ ] Graceful handling when a client disconnects mid-event

## Architecture
FastAPI WebSocket + a connection registry + presence store. On one server this is simple; you'll scale it in Project 7.

```mermaid
flowchart LR
    C[Client] --WebSocket--> WS[WS Server]
    WS --> Registry[Connection Registry]
    WS --> Pres[Presence (Redis)]
    REST[Event producer] --> WS
```

## Database Design
Add an `events` or `notifications` table; presence stays in Redis (ephemeral).

## API Specification
- WebSocket handshake with token auth
- `{"type":"subscribe","channel":"tasks"}`
- `{"type":"event","data":{...}}`

## Milestones
- [ ] M1: WebSocket server + auth on connect
- [ ] M2: Subscribe + push events
- [ ] M3: Presence + heartbeats

## Implementation Tasks
- [ ] FastAPI WebSocket endpoint
- [ ] Auth on the upgrade handshake
- [ ] Connection registry (in-memory)
- [ ] Broadcast helper
- [ ] Heartbeat timer

## Testing Requirements
- [ ] Test auth rejection on connect
- [ ] Test that a subscribed client receives an event
- [ ] Test disconnect cleanup

## Failure Scenarios
- [ ] Client drops connection → cleanup registry
- [ ] Malformed frame → close gracefully

## Security Requirements
- [ ] Auth before subscribing
- [ ] Don't leak another user's events (scope by membership)

## Final Assessment
Explain the full lifecycle: connect → authenticate → subscribe → receive → disconnect, and what happens on each failure.

---
> [!info] Next
> [[Project 5 — Chat Application]]
