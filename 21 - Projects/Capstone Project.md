---
title: "Capstone Project"
type: project
stage: "Capstone"
status: not-started
prerequisites:
  - "[[Project 7 — Distributed Chat System]]"
  - "[[Software Architecture Roadmap]]"
related:
  - "[[Project Index]]"
  - "[[Chat System Design]]"
tags:
  - project
  - capstone
---

# CAPSTONE — Production-Grade Chat Platform

> [!abstract] The Final Goal
> The entire curriculum converges here: design and build (or justify building on Matrix) a **production-grade chat platform** that meets demanding requirements. This is where you go from a blank page to a defended architecture.

> [!warning] Design Before Reading
> Do the design yourself *before* reading the reference approaches below. Use [[System Design Approach]]. Then compare your reasoning to the reference solutions.

## Requirements

### Functional
- [ ] User registration and authentication
- [ ] User profiles
- [ ] One-to-one conversations
- [ ] Group conversations
- [ ] Real-time messaging
- [ ] Message history
- [ ] Read receipts
- [ ] Typing indicators
- [ ] Presence
- [ ] File uploads
- [ ] Notifications
- [ ] Offline support
- [ ] Multi-device synchronization
- [ ] Message retries
- [ ] Message ordering
- [ ] Rate limiting

### Non-Functional (define your numbers)
- Latency target (p95) for a delivered message: ___
- Availability target (SLO): ___
- Max users / concurrent connections: ___
- Storage for messages/files: ___
- RPO/RTO for backups: ___

### Cross-cutting
- [ ] Security (auth, authorization, E2EE or TLS)
- [ ] Monitoring + alerts (see [[Observability]])
- [ ] Backups (see [[Backups]])
- [ ] Deployment + CI/CD (see [[DevOps]])
- [ ] Scaling strategy (see [[Autoscaling]], [[Replication]])

---

## Your Design Task

Before reading the reference architecture, produce:
1. **Requirements** (functional + NFRs) — see [[Functional vs Non-Functional Requirements]]
2. **Domain model** — see [[Domain Model]]
3. **Database design** — see [[Schema Design]]
4. **API + WebSocket protocol**
5. **Architecture diagram** — see [[Architecture Diagrams]]
6. **Scaling + failure plan**
7. **An [[ADR Index|ADR]] for your key decisions** (at least 3)

Draw the architecture:

```mermaid
flowchart LR
    Client[Flutter Client] --> Edge[Nginx/LB]
    Edge --> API[App Servers]
    API <--> Redis[(Redis: presence, pub/sub)]
    API --> PG[(PostgreSQL)]
    API --> Q[(Queue)]
    Q --> Workers[Workers]
    API --> OS[(Object Storage)]
    Edge --> CDN[CDN]
```

---

## TWO Architecture Approaches

### OPTION A — Build the backend yourself

**Stack (from the curriculum):** Flutter/Dart · Python/FastAPI · PostgreSQL · Redis · Linux/Docker/Nginx · GitHub Actions · VPS→cloud.

- You own everything: data model, real-time protocol, presence, receipts, sync, scaling, deployment.
- Maximum control and learning value; maximum engineering effort.

### OPTION B — Use Matrix

**Stack:** Flutter + matrix-dart-sdk · a homeserver (Synapse) · Matrix federation/E2EE.

- Matrix provides the messaging protocol, sync, federation, E2EE, multi-device — out of the box.
- You integrate and extend instead of building the core.

### Comparison

| Criterion | Option A (Build yourself) | Option B (Matrix) |
|-----------|---------------------------|-------------------|
| **Engineering effort** | Very high — you build everything | Low-Medium — integrate the SDK |
| **Flexibility** | Total — you control every design choice | Constrained by the Matrix model |
| **Scalability** | You design it (LB, Redis, replicas) | Federation designed for it, but running a homeserver is real work |
| **Interoperability** | None — closed to your app | High — Matrix is an open federated standard |
| **Security** | You must get E2EE/auth right | E2EE + identity built in (Olm/Megolm) |
| **Complexity** | High across the stack | Protocol/federation complexity hidden, but present |
| **Maintenance** | You operate everything | You operate a homeserver; features come from Matrix |
| **Learning value** | Highest — this is the curriculum's payoff | High for Matrix/distributed protocol understanding |
| **Operational cost** | Your whole stack to run | Homeserver + its dependencies to run |

### Which to choose? — the honest answer (tradeoffs under conditions)

- Choose **Option A** if your goal is *learning to architect and build a full system* (the curriculum's purpose) — you will never understand distributed messaging better than by building it.
- Choose **Option B** if your goal is a *shipping product fast* with federation, E2EE, and multi-device handled for you, or if you want a real interop messaging product.
- **Best answer:** do both. Build Option A first to *understand*, then integrate Option B to see how a mature protocol solves the same problems — that comparison *is* the capstone.

---

## Reference Architecture (Option A) — read after designing

### Components
- **Flutter client:** offline-first, local store, sync queue (see [[Offline-First Applications]], [[Client Synchronization]])
- **API server (FastAPI, modular monolith):** REST + WebSocket. See [[Backend Architecture]], [[ADR-003 — Monolith First|ADR-003]].
- **PostgreSQL:** durable messages, rooms, membership, receipts, users. See [[ADR-001 — PostgreSQL vs MongoDB|ADR-001]].
- **Redis:** presence, typing, pub/sub fan-out across servers. See [[ADR-004 — Redis for Presence|ADR-004]].
- **Queue + workers:** file processing, notifications, heavy jobs. See [[Message Queues]].
- **Object storage + CDN:** file uploads, static assets. See [[Object Storage]], [[CDN]].
- **Nginx/LB + HTTPS:** edge and TLS. See [[Nginx]], [[HTTPS]].

### Message flow
```mermaid
sequenceDiagram
    participant S as Sender Client
    participant API as App Server
    participant PG as PostgreSQL
    participant R as Redis Pub/Sub
    participant Rec as Recipient Clients
    S->>API: send message (WebSocket)
    API->>PG: persist message
    API->>R: publish to room channel
    R-->>API: fan out to server(s)
    API-->>Rec: push message
    Rec-->>API: ack/read receipt
```

### The hard problems and where the curriculum covers them
| Problem | Where covered |
|---------|---------------|
| Message ordering | [[Ordering]], [[Message Delivery]] |
| Exactly-once delivery | [[Exactly-Once Delivery]], [[Idempotency]] |
| Multi-device sync | [[Multi-Device Synchronization]], [[Client Synchronization]] |
| Conflict resolution | [[Conflict Resolution]] |
| Scaling WebSockets | [[Scaling WebSocket Servers]] |
| Presence | [[Presence]] |
| E2EE | [[Encryption]], [[Matrix E2EE]] |
| Offline | [[Offline Messaging]] |

---

## Final Assessment

You have completed the curriculum when you can:
- [ ] Design the full system from a blank page
- [ ] Explain every component's *why* with tradeoffs
- [ ] Defend each choice against alternatives (ADRs)
- [ ] Estimate capacity (see [[Capacity Estimation]])
- [ ] Identify and address the bottleneck
- [ ] Design for failure and graceful degradation
- [ ] Explain Matrix and contrast it with a custom build
- [ ] Operate, monitor, and scale the deployed system

> [!success] You've reached the goal
> "I can take an idea from a blank page, reason about it, design it, build it, deploy it, and defend my architectural decisions."

---
> [!info] Related
> [[Project Index]] · [[Software Architecture Roadmap]] · [[Chat System Design]] · [[Case Studies Index]]
