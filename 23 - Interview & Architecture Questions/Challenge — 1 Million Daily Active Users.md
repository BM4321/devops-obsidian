---
title: "Challenge — 1 Million Daily Active Users"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Capacity Estimation]]"
  - "[[Scaling WebSocket Servers]]"
tags:
  - challenge
  - capacity
  - scaling
  - system-design
---

# Challenge — 1 Million Daily Active Users

> [!challenge] Scenario
> A chat application has grown to **1 million daily active users (DAU)**. You are asked to produce a capacity estimate and then an architecture that handles this scale. Start from the numbers, not the diagram.

## Requirements
- Support 1M DAU with a reasonable peak concurrency.
- Estimate storage, bandwidth, and server count before designing.
- The architecture must handle message fan-out, presence, and history retrieval at this scale.
- Justify every number you write down.

## Constraints
- You must **estimate first** — no architecture before numbers.
- State your assumptions explicitly (messages per user per day, message size, peak-to-average ratio).
- The design must be operationally realistic, not just theoretically correct.

## Hints
- Start with **DAU → peak concurrent** (a common rule of thumb is peak ≈ 10–20% of DAU).
- Estimate **messages per day** = DAU × messages per user per day, then bytes per message.
- Fan-out multiplies writes: one message to a room of N members is N deliveries.
- Storage grows with history retention; separate hot (recent) from cold (archive) data.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — what does "handles 1M DAU" mean? Peak concurrency, message volume, retention window. Ask before estimating.
2. **Estimate** — peak concurrent ≈ 10–20% of DAU ≈ 100k–200k. Messages/day ≈ 1M × 20 msgs ≈ 20M/day ≈ ~230/s average, but peak is 5–10× higher. Each message ~1KB → ~20GB/day of new data; with fan-out to 10 members, ~200GB/day of delivery work.
3. **Identify the bottleneck** — the **fan-out write amplification** and the **connection registry**. Reads (history) are secondary but grow with retention.
4. **Design around it** — a WebSocket server pool with a Redis connection registry and pub/sub (see [[Scaling WebSocket Servers]]); a message store (PostgreSQL) for history; caching for hot rooms; separate the real-time path from the durable history path.
5. **Evaluate tradeoffs** — fan-out can be done eagerly (write to each member's inbox) or lazily (read on demand); eager is faster to read but amplifies writes. Caching hot rooms reduces DB load but adds staleness.
6. **Discuss failure** — Redis down breaks presence/fan-out; DB down breaks history; plan for degradation and capacity headroom.

## Evaluation Criteria
A good answer:
- [ ] Names assumptions explicitly (messages/user/day, message size, peak ratio)
- [ ] Estimates before designing (concurrency, throughput, storage)
- [ ] Identifies the single bottleneck (fan-out write amplification)
- [ ] Justifies each component (registry, pub/sub, store, cache)
- [ ] Discusses failure + graceful degradation
- [ ] Quantifies tradeoffs (eager vs. lazy fan-out)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The point is the *numbers*, not the diagram.
>
> **Assumptions:** 1M DAU; peak concurrent ≈ 15% ≈ 150k; each user sends 20 messages/day; message ≈ 1KB; peak is 5× average; 90-day history retention.
>
> **Estimates:**
> - **Concurrency:** 150k peak concurrent connections.
> - **Throughput:** 1M × 20 = 20M messages/day ≈ 230/s average, ~1,200/s peak.
> - **Storage:** 20M × 1KB = 20GB/day ≈ 1.8TB for 90 days (before indexes/replication).
> - **Fan-out:** average room of 10 members → 200M deliveries/day ≈ 2,300/s of delivery work.
> - **Servers:** ~150k connections ÷ ~10k per server ≈ 15–20 WebSocket servers.
>
> **Architecture:**
> - **WebSocket server pool** behind a sticky load balancer; Redis **connection registry** + **pub/sub** for presence and fan-out (see [[Scaling WebSocket Servers]]).
> - **PostgreSQL** as the durable message store for history; **Redis cache** for hot rooms and recent messages.
> - **Separate paths:** real-time delivery via pub/sub; durable history via DB writes + reads.
>
> **Tradeoffs:** eager fan-out (write to each member's inbox) makes reads trivial but amplifies writes 10×; lazy fan-out (store once, read on demand) saves writes but makes reads scan. For chat, a hybrid — store once, cache hot rooms — is common.
>
> **Failure:** Redis down → presence/fan-out degrade; DB down → history unavailable but real-time still flows. Keep headroom and monitor the fan-out multiplier.
>
> See [[Capacity Estimation]] for the full method.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Capacity Estimation]] · [[Scaling WebSocket Servers]]
