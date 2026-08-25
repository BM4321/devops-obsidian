---
title: "Challenge — Redis Suddenly Goes Down"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Graceful Degradation]]"
  - "[[ADR-004 — Redis for Presence]]"
  - "[[Scaling WebSocket Servers]]"
tags:
  - challenge
  - failure
  - redis
  - degradation
---

# Challenge — Redis Suddenly Goes Down

> [!challenge] Scenario
> The chat application uses Redis for **presence** and **pub/sub** fan-out (see [[ADR-004 — Redis for Presence]]). At 2:00 AM, Redis goes down completely. Walk through exactly how the chat app **behaves and degrades** — what still works, what breaks, and what you do to recover.

## Requirements
- Describe precisely what breaks and what survives when Redis is down.
- Explain the user-visible impact, not just the internal one.
- Propose a recovery and a mitigation so the next outage is less severe.

## Constraints
- Redis is the single source of truth for presence and the pub/sub fan-out layer.
- You cannot redesign the whole system; you must degrade *within* the existing design.
- Be honest about what is unrecoverable vs. what is merely degraded.

## Hints
- Separate the **presence** role from the **pub/sub** role — they fail differently.
- A server that cannot reach Redis can still deliver to the connections it holds *locally*.
- Cross-server fan-out is the first thing to break; local delivery is the last.
- Think about what clients observe: presence shows everyone offline, messages to remote users vanish.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — is Redis fully down or just unreachable from some servers? Assume full outage for the worst case.
2. **Estimate** — how many servers and connections are affected; how long until clients notice.
3. **Identify the bottleneck** — Redis is the shared state; its loss removes the routing and presence authority.
4. **Design around it** — enumerate the degraded modes: local delivery still works, cross-server fan-out and presence break.
5. **Evaluate tradeoffs** — fail-fast (drop connections) vs. degrade (keep local delivery); each has a different user impact.
6. **Discuss failure** — recovery order: bring Redis back, re-register connections, reconcile presence; then add redundancy (replica, failover) to prevent recurrence.

## Evaluation Criteria
A good answer:
- [ ] Names assumptions explicitly (full outage, single Redis)
- [ ] Distinguishes presence failure from pub/sub failure
- [ ] Identifies what still works (local delivery) vs. what breaks (cross-server)
- [ ] Describes user-visible impact, not just internals
- [ ] Proposes a concrete recovery sequence
- [ ] Proposes a mitigation (replica, failover, graceful degradation)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The key is to separate Redis's two roles.
>
> **What breaks:**
> - **Presence** — the connection registry is gone. Every user appears offline to everyone else, even though their sockets are alive. Presence is *wrong*, not just stale.
> - **Cross-server fan-out** — a server can no longer publish to a room channel or receive messages for members on other servers. A message sent to a room only reaches members connected to the *same* server.
> - **New connections** — a server cannot register a new connection, so presence for new users is unknown.
>
> **What still works:**
> - **Local delivery** — a server can still deliver a message to the connections it holds in memory, because that state is local. Same-server members still get messages.
> - **Durable history** — if messages are also written to PostgreSQL, history is safe; only the real-time push is degraded.
>
> **User-visible impact:** everyone shows offline; messages to users on other servers appear to vanish (they're stored but not pushed); the app feels broken even though the DB is fine.
>
> **Recovery sequence:**
> 1. Restore Redis (or fail over to a replica).
> 2. Servers reconnect and **re-register** their live connections into the registry.
> 3. Reconcile presence from the re-registered state.
> 4. Resume pub/sub fan-out.
>
> **Mitigation:** run Redis with a replica and automatic failover; make presence degrade to "unknown" rather than "offline"; buffer cross-server messages in the durable store and replay on recovery. See [[Graceful Degradation]] for the general pattern and [[ADR-004 — Redis for Presence]] for why Redis was chosen.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Graceful Degradation]] · [[ADR-004 — Redis for Presence]] · [[Scaling WebSocket Servers]]
