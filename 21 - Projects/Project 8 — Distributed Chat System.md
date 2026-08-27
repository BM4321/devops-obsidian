---
title: "Project 8 — Distributed Chat System"
type: project
stage: "8 - Distributed Systems"
status: not-started
prerequisites:
  - "[[Project 7 — Production Deployment]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 8 — Distributed Chat System

> [!abstract] Outcome
> Scale the chat app across multiple application servers with Redis pub/sub for fan-out, a load balancer, and a replicated PostgreSQL. Proves you understand distributed systems, replication, and scaling.

## Requirements
Support many concurrent users across multiple WebSocket servers, with messages fanning out correctly regardless of which server each user is connected to.

## Feature List
- [ ] Load balancer distributing connections (see [[Load Balancer]])
- [ ] Multiple app servers (see [[Scaling WebSocket Servers]])
- [ ] Redis Pub/Sub to broadcast messages across servers (see [[Pub-Sub]])
- [ ] Connection state shared / presence in Redis
- [ ] PostgreSQL replication (read replicas) for history reads
- [ ] Idempotent delivery to avoid duplicates (see [[Idempotency]])
- [ ] Health checks on each server

## Architecture
The reference architecture from the scaling progression:

```mermaid
flowchart LR
    Client --> LB[Load Balancer]
    LB --> A1[App 1]
    LB --> A2[App 2]
    A1 <--> Redis[(Redis Pub/Sub + presence)]
    A2 <--> Redis
    A1 --> PG[(PostgreSQL)]
    A2 --> PG
```

## Database Design
PostgreSQL with read replicas; messages and receipts. Presence purely in Redis.

## API Specification
Same protocol as Project 5; delivery now works regardless of which server a recipient is on.

## Milestones
- [ ] M1: Two app servers behind a load balancer
- [ ] M2: Redis pub/sub fan-out (message on A1 delivered to A2's client)
- [ ] M3: Shared presence + read receipts in Redis
- [ ] M4: PostgreSQL replication + read/write split

## Implementation Tasks
- [ ] Configure load balancer (Nginx/HAProxy)
- [ ] Implement connection registry via Redis
- [ ] Replace in-memory broadcast with Redis Pub/Sub
- [ ] Move presence to Redis
- [ ] Add DB read replicas and route reads

## Testing Requirements
- [ ] Client on server A and client on server B exchange a message
- [ ] Kill one server → connections survive on the other
- [ ] Load test many concurrent connections

## Failure Scenarios
- [ ] Redis dies → presence degrades, messaging continues via DB (see [[Graceful Degradation]])
- [ ] One app server dies → LB routes to the other
- [ ] Duplicate messages on reconnect → deduped

## Scaling Considerations
Explain where the next bottleneck is (likely PostgreSQL writes or Redis pub/sub), and what to add next (sharding, partitioning).

## Final Assessment
Explain how a message reaches a user on a *different* server, what happens if Redis or an app server dies, and where you'd scale next.

---
> [!info] Next
> [[Project 9 — Matrix-Based Chat Client]]
