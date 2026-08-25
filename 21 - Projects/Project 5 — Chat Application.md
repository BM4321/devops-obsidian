---
title: "Project 5 — Chat Application"
type: project
stage: "9 - Real-Time Systems"
status: not-started
prerequisites:
  - "[[Project 4 — Real-Time Application]]"
  - "[[Message Delivery]]"
  - "[[Read Receipts]]"
  - "[[Presence]]"
related:
  - "[[Project Index]]"
  - "[[Capstone Project]]"
tags:
  - project
---

# PROJECT 5 — Chat Application

> [!abstract] Outcome
> Build a working one-to-one and group chat on a single server: real-time messaging, history, presence, typing indicators, read receipts. This is the heart of the curriculum's case study.

## Requirements
A chat app where authenticated users can message each other in real time, see presence and typing, get read receipts, and view message history.

## Feature List
- [ ] 1:1 and group conversations
- [ ] Real-time message send/receive over WebSocket (see [[LAB — Build a Real-Time Chat]])
- [ ] Message history (persisted in PostgreSQL)
- [ ] Presence (online/offline) via Redis
- [ ] Typing indicators
- [ ] Read receipts (per message / conversation watermark)
- [ ] Membership (join/leave groups)

## Architecture
Single FastAPI server + WebSocket + PostgreSQL + Redis. This matches the [[Modular Monolith]] choice ([[ADR-003 — Monolith First|ADR-003]]).

```mermaid
flowchart LR
    Client[Flutter Client] --WebSocket--> API[FastAPI]
    API --> PG[(PostgreSQL: messages, rooms, members)]
    API <--> RD[(Redis: presence, typing)]
    API --> WS[Connection Registry]
```

## Database Design
`users`, `conversations`, `memberships`, `messages`, `read_receipts`. Normalized with indexes. See the domain model in [[Domain Model]].

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : has
    CONVERSATION ||--o{ MEMBERSHIP : has
    USER ||--o{ MESSAGE : sends
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ READ_RECEIPT : has
    MESSAGE ||--o{ READ_RECEIPT : has
```

## API Specification
- REST: create conversation, list history, add member
- WebSocket: send message, typing, read-receipt events

## Milestones
- [ ] M1: Data model + REST for conversations
- [ ] M2: WebSocket send/receive + persistence
- [ ] M3: Presence + typing
- [ ] M4: Read receipts

## Implementation Tasks
- [ ] Message send flow (validate → persist → fan out)
- [ ] History pagination
- [ ] Presence heartbeats
- [ ] Typing throttling

## Testing Requirements
- [ ] Unit: message service, receipts
- [ ] Integration: two clients exchange a message
- [ ] Test ordering and persistence

## Deployment
- [ ] Runs on one server with Docker Compose

## Failure Scenarios
- [ ] Client offline → messages queued (see [[Offline Messaging]])
- [ ] Duplicate delivery → dedupe (see [[Idempotency]])

## Scaling Considerations
Note what would break at 2 servers — you'll fix it in Project 7 (see [[Scaling WebSocket Servers]]).

## Final Assessment
You can trace a message from sender's client → server → DB → other clients, and explain presence/read-receipt storage and the offline case.

---
> [!info] Next
> [[Project 6 — Production Deployment]]
