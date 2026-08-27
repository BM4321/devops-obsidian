---
title: "Capacity Estimation"
type: concept
stage: "15 - System Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Caching]]"
  - "[[Replication]]"
related:
  - "[[System Design Approach]]"
  - "[[When Complexity Is Justified]]"
  - "[[High Availability Design]]"
  - "[[CDN]]"
tags:
  - concept
  - system-design
  - capacity
  - estimation
---

# Capacity Estimation

> [!abstract] One-line summary
> **Capacity estimation** turns a vague "handle 100M users" into concrete order-of-magnitude numbers — traffic (QPS), storage, bandwidth, and cache size — using a handful of reusable formulas and round-to-the-next-power-of-ten thinking.

## Definition

Capacity estimation is the practice of deriving **approximate, defensible resource requirements** for a system from a small set of assumptions about usage. It produces numbers like "≈1,160 reads/sec peak" or "≈60 TB of storage in 3 years" — enough to choose between architectures — without pretending to predict the exact future. Estimates are **order-of-magnitude**: being right to within a factor of 2–3 is a win; being precise is neither possible nor necessary.

## Why It Exists

You cannot design a system without a sense of scale, because scale determines the entire architecture: 100 reads/s can be a single server; 100k reads/s needs a cache + replicas; 10M needs distribution. Estimation exists because:

1. **Architecture is scale-dependent** — the same feature is built differently at different sizes.
2. **It exposes the bottleneck** — a bandwidth or storage number often reveals the real constraint faster than intuition.
3. **It makes tradeoffs concrete** — "do we shard?" is answerable once you know storage.
4. **It forces assumptions to be stated** — and stated assumptions are testable and correctable.

Without estimation, designers pick a cache "because it's normal," and then can't say whether they need one, or one node or twenty.

## Mental Model

**Estimation is Fermi-problem arithmetic**: break a big, unknowable number into a product of small, plausible ones. Think of each estimate as a sentence of multiplication:

```
1M users → 100k DAU → 10 requests/user/day → 1M req/day → ~12 req/s avg → ~120 req/s peak
```

You **round** aggressively (2.2 → 2, 1.4 → 1 or 2) so the arithmetic stays in your head. You **sanity-check** by comparing to known anchors ("a single PostgreSQL box does ~5k writes/s; a Redis box ~100k reads/s"). When you can do this quickly and transparently, you have "the estimation muscle" — the same skill a doctor uses to guess a patient's blood volume.

## How It Works

### The core formulas

**Traffic — QPS (queries per second).**
- Convert daily to seconds: `1 day = 86,400 s ≈ 100k s`.
- `avg QPS = (total daily requests) / 86,400`.
- **Peak QPS** ≈ `avg × peak-factor`, where peak-factor is usually **5–20×** (daily DAU cycles, viral spikes). Use 10× unless told otherwise.

> [!example] Worked
> DAU 10M, each user makes 20 reads + 2 writes per day.
> `Total/day = 10M × 22 = 220M`. `avg QPS = 220M / 86,400 ≈ 2,545`.
> `peak QPS ≈ 2,545 × 10 ≈ 25,450`. So design for ~25k QPS peak, with reads dominating: `reads ≈ 10M×5/86,400×10 ≈ 5,800 rps peak`.

**Storage:** `size = records/day × bytes/record × retention_days`.

> [!example] Worked
> 1M messages/day, 500 bytes each, keep 3 years (≈1,095 days).
  `1M × 500 × 1,095 ≈ 5.5 × 10^11 bytes ≈ 550 GB`. Add index/log overhead → round up to ~1 TB.

**Bandwidth:** `data/s = QPS × bytes/response` (for reads), separately for writes/uploads.

> [!example] Worked
> 25k rps peak, average 2 KB response → `25,000 × 2,000 = 50 MB/s ≈ 400 Mbps` out. A video service at 4 Mbps per stream × 10k concurrent → `10k × 4 Mbps ≈ 40 Gbps` — that's why you need a CDN.

**Cache size:** the **working set** — the hot subset that must fit in memory. Estimate as `hot_data = total_records × active_fraction × bytes`.

> [!example] Worked
> 100M link rows × 200 bytes = 20 GB. If 99% of traffic hits the top 5M links → working set = `5M × 200 = 1 GB` → fits one Redis comfortably. That's why one cache node can serve the hot path.

### The "every-number table" (internalize these)

| Number | Value | Use |
|--------|-------|-----|
| Seconds/day | 86,400 | QPS from daily |
| ~DAU as fraction of MAU | 30–40% | converting scale |
| Peak/average factor | 5–10× | daily peak |
| A single app server | ~1–10k rps | sanity |
| PostgreSQL | ~5–10k writes/s | DB sanity |
| Redis single box | ~100k–1M ops/s | cache sanity |
| SSD random I/O | ~50–100k ops/s | disk sanity |
| 1 GB | 10^9 bytes | storage |
| 1 network packet | ~1.5KB | max MTU sanity |

### Method: top-down vs. bottom-up

Start **top-down** (from DAU) to get order-of-magnitude, then **bottom-up** (from per-request cost) to check. When the two agree within a factor of ~10, your estimate is credible. If they wildly disagree, your assumptions are inconsistent — a symptom worth fixing.

## Example

**Prompt:** "Design a feed for 5M MAU." Estimation sketch:

```
5M MAU → DAU ≈ 5M × 0.4 = 2M
Each DAU: 10 reads + 2 writes/day of ~1KB each.
Reads/day = 2M × 10 = 20M → avg = 20M/86,400 ≈ 231 rps → peak ≈ 2,300 rps.
Writes/day = 2M × 2 = 4M → avg ≈ 46 wps → peak ≈ 460 wps.
Storage of posts/year = 4M/day × 250 B × 365 ≈ 365 GB/yr → ~1 TB in 3 yrs.
Cache: hottest 10M posts × 250 B = 2.5 GB → fits one Redis.
```
Bottleneck: reads (2,300 rps peak) dominate writes (460 wps). So cache reads; DB only absorbs writes.

## Code Example

A tiny estimator you can tune in your head — the shape matters more than the tool:

```python
def estimate(dau, reads_per_user, writes_per_user, peak_factor=10, secs_per_day=86_400):
    reads = dau * reads_per_user
    writes = dau * writes_per_user
    return {
        "read_avg_qps": reads / secs_per_day,
        "read_peak_qps": reads / secs_per_day * peak_factor,
        "write_avg_qps": writes / secs_per_day,
        "write_peak_qps": writes / secs_per_day * peak_factor,
    }

r = estimate(dau=2_000_000, reads_per_user=10, writes_per_user=2)
print(r)  # reads peak ~2,315, writes peak ~463
```

## Architecture Example

```mermaid
flowchart LR
    Est[Assumptions: DAU 2M, 10 reads + 2 writes] --> RQ[Reads: ~2.3k rps peak]
    RQ --> Cache{Does it fit cache?}
    Cache -->|2.5 GB working set| Redis[(Redis: 100k+ rps)]
    Est --> WQ[Writes: ~460 rps peak]
    WQ --> PG[(PostgreSQL: 5k wps ok)]
```

The numbers tell you where to put the money: cache the read path, let one DB take the writes. No sharding needed at this scale — the estimate is the justification.

## Tradeoffs

The skill itself has a cost: you trade precision for speed. Do **not** expect the number to be right — expect it to be *the right order of magnitude*.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Precision | Deliberately low | Order-of-magnitude, ±factor 2–3 |
| Speed | High | Mental arithmetic only |
| Value | High | Drives the whole architecture |
| Risk | Misuse | Wrong-faith numbers → wrong design |

The real tradeoff: **a rough number in time** beats a precise number too late, and both beat a precise number that's confidently wrong because its assumptions were made silently.

## Common Mistakes

- **Inventing false precision** — "exactly 7,231 QPS" when you mean "~10k." Always round to the next power-of-10-friendly number.
- **Using the wrong base unit** — conflating *daily* with *per-second*, or *DAU* with *total registered users*.
- **Forgetting the peak factor** — designing for the *average* leaves you under-provisioned at rush hour.
- **Ignoring growth/retention** — sizing storage for 1 day when you'll keep 3 years.
- **Ignoring bytes per record** — a "small" row becomes GBs when multiplied by millions and days.
- **Not stating assumptions** — an estimate with hidden assumptions is useless because it can't be checked.
- **Not sanity-checking** — "10 TB of user posts in year one" without asking "does that match reality?" (it's huge; be suspicious).

## When To Use

- Before **any** component decision in [[System Design Approach|Step 2]] — always.
- When choosing a database, cache, or whether to shard.
- When sizing budget (cloud cost) or capacity planning.

## When NOT To Use

- **In an incident** — you don't estimate while something is on fire; you measure or guess-and-act.
- When you already have **production telemetry** — observed QPS/bytes are ground truth; don't estimate what you can measure.
- For a small, short-lived, known-size system where the scale is obvious.

## Related Concepts

[[System Design Approach]] · [[When Complexity Is Justified]] · [[High Availability Design]] · [[Caching]] · [[Replication]] · [[Sharding]]

## Case Study

In the [[URL Shortener Design]] exercise, the entire architecture follows from the estimate: 10k rps peak is *small enough to fit one Redis cache*, so the design rejects a CDN and sharding. In [[Video Streaming Platform Design]], the same formula produces 40 Gbps of bandwidth, which *forces* a CDN — the estimate is what justifies the complexity. The lesson: estimation is what decides *whether* you need complexity, so it is the skill this whole stage is built around.

## Quiz

<details>
<summary>1. Convert 21.6M requests per day to average QPS, then to a peak (10×).</summary>
`21.6M / 86,400 ≈ 250 QPS` average. Peak ≈ `250 × 10 = 2,500 QPS`.
</details>

<details>
<summary>2. A service has 10M DAU, each stores 5 photos/day, 2 MB each, kept 1 year. Estimate storage.</summary>
`10M × 5 = 50M photos/day × 2 MB = 100 TB/day` → × 365 ≈ **36.5 PB** in a year. The number is huge because photos are heavy and daily volume is enormous — a signal that object storage + compression/CDN is mandatory, not optional.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A startup asks you to size a system for "a social network for a country of 40M people." First, they can't tell you how many are daily-active or what they'll post. Second, they want object storage for photos sized *right now*. Produce the estimate **and** the 3 questions whose answers would change it by more than 10×. State each assumption you're forced to make and where you would refuse to estimate further until they answer.

<details>
<summary>Reference reasoning</summary>
You refuse to give a firm number until 3 inputs are answered: (1) DAU (40M registered ≠ active; assume DAU ≈ 40M×0.15 ≈ 6M and clearly flag it), (2) post/photo rate per active user per day (assume ~2 posts × 250KB), (3) retention/lifetime of media. With those you get: `6M × 2 = 12M posts/day × 250KB = 3 TB/day ≈ 1 PB/year`. State: "this is within a factor of 10 of reality and only valid if the DAU assumption holds." The design that follows (object storage + CDN + async ingestion) is a *consequence of this number* — if DAU were actually 500k, you'd reject most of it. The senior move is that you refuse to fine-tune before the real inputs exist.
</details>

## Further Reading

- **Alex Xu, *System Design Interview* ch. 2 — Back-of-the-envelope estimation** — why: the canonical speed-run of these arithmetic habits.
- **Kleppmann, *Designing Data-Intensive Applications*** — why: the ground truth on what a single node can actually do, which anchors your sanity checks.

---
> [!info] Next
> [[When Complexity Is Justified]] · Back to [[Software Architecture Roadmap]]
