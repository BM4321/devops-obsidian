---
title: "ADR-004 — Redis for Presence"
type: architecture-decision-record
status: accepted
date: 2026-01-01
related:
  - "[[ADR Index]]"
tags:
  - adr
---

# ADR-004 — Redis for Presence and Pub/Sub

## Context
The chat app needs real-time presence (who's online), pub/sub fan-out across multiple WebSocket servers, and ephemeral state (typing indicators, online device lists). This data is high-churn, low-durability, and naturally fits an in-memory store. Durability is *not* required for presence — losing it is acceptable.

## Decision
Use **Redis** for presence state, ephemeral session data, and pub/sub message fan-out between app servers. Keep durable data (messages, users, history) in PostgreSQL (see [[ADR-001 — PostgreSQL vs MongoDB]]).

## Alternatives Considered
- **In-memory per-server maps:** rejected — loses presence/fan-out when servers are >1 (state must be shared).
- **PostgreSQL for presence:** rejected — too heavy for high-churn ephemeral writes; Redis is purpose-built.
- **Dedicated broker (Kafka/NATS):** overkill now; Redis Pub/Sub suffices at this scale (see [[Message Queues]] for when to escalate).

## Reasoning
- Presence/typing is ephemeral and high-write → Redis data structures (hashes, sorted sets, TTL) fit perfectly.
- Multi-server fan-out requires a shared bus → Redis Pub/Sub provides it with minimal ops.
- Progressive architecture: Redis is a single, well-understood component that solves several needs (presence, pub/sub, later caching) at once.

## Tradeoffs
- **Gained:** fast presence, easy fan-out, reusable caching.
- **Given up:** durability of ephemeral state (acceptable — it's ephemeral).
- **Accepted risks:** Redis is a single point of failure → mitigate with [[Graceful Degradation]] (fall back to degraded presence), and monitoring ([[LAB — Simulate Redis Failure]]).

## Consequences
- Presence model in Redis, not PG (see [[Presence]]).
- Pub/sub fan-out design in [[Scaling WebSocket Servers]].
- Redis failure = degraded presence, not message loss (messages stay in PG).

## Status
**Accepted** — 2026-01-01.

---
> [!info] Related
> [[Redis]] · [[Presence]] · [[Scaling WebSocket Servers]] · [[ADR Index]]
