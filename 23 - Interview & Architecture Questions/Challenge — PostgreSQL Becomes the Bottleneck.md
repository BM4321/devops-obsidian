---
title: "Challenge — PostgreSQL Becomes the Bottleneck"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Query Optimization]]"
  - "[[Replication]]"
  - "[[Sharding]]"
tags:
  - challenge
  - database
  - postgresql
  - scaling
---

# Challenge — PostgreSQL Becomes the Bottleneck

> [!challenge] Scenario
> The chat application stores message history in PostgreSQL. As the user base grows, PostgreSQL becomes the bottleneck: queries slow down, the primary CPU pegs, and read latency climbs. Walk through how you **identify the bottleneck** and the **mitigation ladder** — indexes → read replicas → caching → sharding — deciding at each step when it's justified.

## Requirements
- Diagnose *why* PostgreSQL is the bottleneck before fixing it.
- Walk the mitigation ladder in order, explaining when each step is appropriate.
- Know when to stop optimizing and when to shard.
- Justify each step with evidence, not vibes.

## Constraints
- You must identify the actual bottleneck (reads vs. writes, specific query) before choosing a fix.
- Each mitigation has a cost and a ceiling; state both.
- Sharding is the last resort — explain why.

## Hints
- **Indexes** fix slow *specific* queries; they don't fix a CPU-bound primary or write amplification.
- **Read replicas** offload reads but do nothing for write throughput.
- **Caching** (Redis) absorbs hot reads but adds staleness and a new failure mode.
- **Sharding** distributes writes but breaks cross-shard queries and fan-out — hence last.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — is it reads or writes? Which query is slow? What's the latency SLO?
2. **Estimate** — read:write ratio, hot rows, query frequency. A slow query on a hot path is different from general load.
3. **Identify the bottleneck** — look at the query plan and the load profile. Is it a missing index, a hot row, or raw write volume?
4. **Design around it** — apply the ladder: index the slow query → move reads to replicas → cache hot data → shard only when writes exceed a single primary.
5. **Evaluate tradeoffs** — each step trades complexity for capacity; know the ceiling of each.
6. **Discuss failure** — replicas lag, cache misses, shard hotspots; plan for each.

## Evaluation Criteria
A good answer:
- [ ] Diagnoses reads vs. writes before fixing
- [ ] Identifies the specific slow query / hot path
- [ ] Applies the ladder in order (indexes → replicas → cache → shard)
- [ ] States the ceiling of each mitigation
- [ ] Justifies when sharding becomes necessary
- [ ] Discusses failure modes (replica lag, cache miss, shard hotspot)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The discipline is: *diagnose before you fix, and fix the cheapest thing that works.*
>
> **1. Diagnose.** Check the query plan and the load profile. Is the primary CPU pegged by writes, or are reads slow? A specific query with a seq scan and no index is a *query* problem; a primary saturated by writes is a *capacity* problem. These need different fixes.
>
> **2. Indexes.** If a specific query (e.g. "fetch last 50 messages for room X") is slow, add the right index (e.g. `(room_id, seq)`). Cheap, no new infrastructure. But indexes don't help a write-bound primary — every index adds write cost.
>
> **3. Read replicas.** If reads dominate, offload them to replicas. Cheap and effective for read-heavy workloads. Ceiling: replicas don't increase write throughput, and they lag (a user may not see their own message immediately — see [[Replication]]).
>
> **4. Caching.** Cache hot rooms and recent messages in Redis. Absorbs the read spike and protects the DB. Ceiling: cache misses still hit the DB, and you've added a new failure mode (see [[Challenge — Redis Suddenly Goes Down]]).
>
> **5. Sharding.** Only when writes exceed what a single primary can handle. Shard by `room_id` so a room lives on one shard (keeps fan-out local). Ceiling: cross-shard queries and global operations (search, presence across shards) get hard — see [[Sharding]].
>
> **Tradeoffs:** the ladder is ordered by cost and by ceiling. Indexes are nearly free but narrow; replicas and cache are cheap but don't fix writes; sharding fixes writes but is the most complex. Stop at the step that meets the SLO.
>
> **Failure modes:** replica lag (stale reads), cache miss storms, shard hotspots (a huge popular room on one shard). Plan for each.
>
> See [[Query Optimization]], [[Replication]], and [[Sharding]] for the details.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Query Optimization]] · [[Replication]] · [[Sharding]]
