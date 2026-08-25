---
title: "Architecture Challenges Index"
type: index
stage: "23 - Interview & Architecture Questions"
status: learning
related:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Architecture Challenges Index]]"
tags:
  - index
  - challenge
  - interview
---

# Architecture Challenges Index

> [!abstract] Goal
> A set of **difficult architecture challenges** built around the recurring **chat application**. The point is to teach **reasoning**, not memorized answers. Each challenge gives you requirements, constraints, and hints, then walks through the senior reasoning chain — clarify → estimate → bottleneck → design → tradeoffs → failure — and ends with a reference solution that is *one valid answer among many*.

> [!note] How to use these
> Attempt each challenge **before** reading the reference solution. The reference is deliberately hidden in a `<details>` block. The value is in the *chain of thought*, not the final diagram. After attempting, compare your reasoning chain to the expected one — not your diagram to theirs.

## The Challenges

### Real-Time & Scaling
1. [[Challenge — 10,000 Concurrent WebSocket Connections]] — design a system that holds 10k live connections with low latency, presence, fan-out, and multi-server scaling.
2. [[Challenge — 1 Million Daily Active Users]] — capacity estimation first, then architecture for a chat app at 1M DAU.

### Failure & Degradation
3. [[Challenge — Redis Suddenly Goes Down]] — how the chat app behaves and degrades when its presence/pub-sub layer dies.
4. [[Challenge — PostgreSQL Becomes the Bottleneck]] — identify the bottleneck and walk the mitigation ladder: indexes → read replicas → caching → sharding.
5. [[Challenge — Users Lose Connectivity for 30 Minutes]] — offline handling, outbox queue, sync, and push.
6. [[Challenge — Messages Are Duplicated]] — at-least-once delivery plus dedupe and idempotency keys.
7. [[Challenge — Two Devices Send Conflicting Updates]] — conflict resolution: LWW, CRDTs, vector clocks.
8. [[Challenge — Server Crashes While Processing a Message]] — durability, outbox pattern, retries.

### Federation
9. [[Challenge — Two Matrix Homeservers Need to Communicate]] — federation and event sync between homeservers.

## Suggested Order
Start with **1** and **2** (design from scratch), then the failure challenges **3–8** (degrade an existing design), and finish with **9** (federation) once you understand the single-server model.

## The Reasoning Chain (used in every challenge)
1. **Clarify** the goal and constraints — ask what "good" means.
2. **Estimate** scale before designing.
3. **Identify** the single bottleneck.
4. **Design** around it.
5. **Evaluate** tradeoffs.
6. **Discuss** failure modes and graceful degradation.

---
> [!info] Related
> [[System Design Approach]] · [[Capacity Estimation]] · [[Graceful Degradation]] · [[Scaling WebSocket Servers]]
