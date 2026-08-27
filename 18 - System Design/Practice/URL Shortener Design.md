---
title: "URL Shortener Design"
type: practice
stage: "15 - System Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Caching]]"
related:
  - "[[System Design Practice Index]]"
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[When Complexity Is Justified]]"
tags:
  - practice
  - system-design
  - url-shortener
---

# URL Shortener Design — Exercise

> [!exercise] Exercise
> Design a URL shortener. Users paste a long URL and get a short link (e.g., `s.lc/x7F2`); clicking the short link redirects to the long URL. It powers a marketing campaign that can **peak at 10,000 clicks/second**, and it must **track click counts** (a business metric).

## Scenario

A marketing platform needs short links that survive a viral spike. The redirect is user-facing, so latency matters. Click counts are reported to marketers, so they should be *accurate* (not lose clicks) but do not need to be real-time to the second.

## Requirements (your checklist to confirm)

- **Functional:** `POST /link` (create, returns short code) and `GET /:code` (redirect). Click counting. Optional: analytics per link.
- **Scale:** peak 10k rps on reads (redirects); writes (link creation) are far rarer — say thousands of new links/day, ~1M links total.
- **NFRs:** redirects fast (the click path is user-facing); reads ≫ writes; counts durable/accurate.

> [!hint] Hint
> Almost everyone over-engineers this one. Start by estimating the *actual* read and write rates before you add components. The write path is nearly nothing; the read path is everything. And the dataset of links is tiny — fit it in memory.

## Expected reasoning

You should end up: estimate read peak (~10k rps), write peak (tiny, ~a few/s), storage (~1M links × small bytes ≈ 1 GB), and realize the **read path is the only real bottleneck** — and that one Redis cache comfortably absorbs 10k rps. Therefore you design a cache-first read path and reject sharding and a CDN as unjustified (see [[When Complexity Is Justified]]). You also handle the **ID-generation** question (short code that's hard to collide and gives no usable info).

## Evaluation criteria

- [ ] Stated assumptions and capacity table (QPS, storage, cache size) *before* choosing components.
- [ ] Named the read path as the bottleneck.
- [ ] Justified *rejecting* unnecessary components (CDN, sharding, multi-AZ) with the measured/number reasoning.
- [ ] Chose a collision-safe ID scheme and justified it.
- [ ] Described ≥1 failure mode (Redis down, DB down) and the graceful degradation.
- [ ] Communicated the design as a *reasoning chain*, not a menu.

## Reference solution

> [!note] Reference — attempt the design yourself before reading
>
> **Clarify:** reads dominate, writes negligible, counts matter (accurate, not instant). Latency user-facing.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Redirects (peak) | 10k rps |
> | Redirects (daily) | ~10k × 86.4k ≈ 864M/day |
> | Link creates | ~1M total, a few hundred/s max |
> | Storage | 1M × ~200 B ≈ 200 MB → fits one box |
> | Cache working set | top 5M links × 200 B ≈ 1 GB → one Redis |
>
> **Bottleneck:** reads (10k rps) against a single DB — that's the only pressure point. Writes and storage are trivial.
>
> **Design around it:**
> - **Cache-first read path.** Every `GET /:code` hits Redis; on miss, fall back to DB and write back. Redis ~100k+ rps reads ≫ 10k needed → **one cache node is enough**.
> - **DB** handles new-link creates and is the source of truth.
> - **ID generation:** use a counter + base62 encoding, or a random base62 string of sufficient length (e.g., 7 chars ≈ 62^7 ≈ 3.5 trillion combinations → collision-negligible). Prefer a scheme where we *control* the mapping (we have a DB of records) so we don't need a third-party shortening trick. (In this direction we *can* choose short keys and store the long URL.)
> - **Counts:** async. Redirect replies 302; a lightweight async write (queue or batch) records the click so redirect latency never blocks on counting.
>
> **Failure modes:**
> - Redis down → fall back to DB (slower but correct); redirects still work, only slower.
> - DB down → cache still serves the hot links (degraded but alive); only new-link creation fails.
> - Counts not durable *immediately* → acceptable; we batch, so a crash may lose a few counts (state this tradeoff).
>
> **Justify:** one LB + one Redis + one DB + an id generator + an async counter. We **reject** the CDN (bandwidth isn't the issue) and **reject** sharding (storage ~1 GB fits one node). The estimate is what makes this simple answer *correct*, not just simple.

```mermaid
flowchart LR
    U[Click short link] --> LB[Load balancer]
    LB --> API[Redirect API]
    API -->|cache hit| R[(Redis)]
    API -->|miss → DB → write-back| PG[(PostgreSQL)]
    PG --> R
    API --> RED[302 → long URL]
    API -. async .-> Q[Counter queue]
    Q --> C[(Count store)]
```

<details>
<summary>Final design justification (one paragraph to memorize the *reasoning*)</summary>
The read path is the only thing that matters at 10k rps, the dataset is small (fits one Redis), and writes are negligible. So one cache + one DB + one id generator + an async counter. Everything more complex (CDN, sharding) is unjustified *because the numbers say so*, not because I prefer simplicity.
</details>

## Quiz

<details>
<summary>1. Why is a CDN *not* justified for this design?</summary>
The bottleneck is **reads at 10k rps**, which a single Redis absorbs easily, not **bandwidth** or **geographic distance**. A CDN's job is offloading bandwidth/latency to edge nodes — here the number (10k rps, tiny bytes) doesn't cross the threshold that would make a CDN earn its invalidation complexity. "We could" isn't "justified"; the estimate must say *why*.
</details>

<details>
<summary>2. What is the real risk if Redis (the cache) dies?</summary>
Not total failure — redirects fall back to the DB (slower but correct), and only cold paths pay the miss cost. The real risk is a **cache miss storm**: on a cold/flush, 10k rps of misses hit the DB at once, potentially saturating it. The mitigation is to let the DB breathe and warm the cache gradually, not all-or-nothing. This is a failure mode many forget.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The campaign now needs **per-campaign click analytics**: "how many clicks, by hour, for the last 30 days, per link." The current counter store is a single log. Redesign the *counts path* so it can answer these analytical queries at scale without slowing redirects, and without storing 864M rows of raw data forever. Name what you'd **not** build and why.

<details>
<summary>Reference reasoning</summary>
Redirects stay untouched (the read path is already fine). Counts: instead of a raw event per click (864M/day ≈ ~300B/yr — too much raw), aggregate into a **pre-aggregated time-series** — e.g., a `link_hourly (link_id, hour_bucket, count)` table updated asynchronously from the queue, plus a daily rollup. This gives per-hour answers with ~24 rows/link/day (≈ 24M rows/yr for 1M links) instead of 864M. Analytics queries hit the small aggregate store, never the raw stream. For "vs last 30 days" you compute from the hourly+ daily rollups. **Don't** build a real-time analytics engine (ClickHouse, Druid) — at this volume a partitioned Postgres aggregate table suffices and is far cheaper to run. The judge: you kept the redirect path simple and moved the counting into a bounded, aggregated store that fits the need. The unjustified complexity (a dedicated analytics DB) is the thing you push back on.
</details>

## Further Reading

- Kleppmann, *DDIA* — designing data that fits and the read-path caching patterns.
- This exercise cross-references the [[System Design Approach]] and [[When Complexity Is Justified]] notes.

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
