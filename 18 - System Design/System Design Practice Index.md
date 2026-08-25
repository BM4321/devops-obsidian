---
title: "System Design Practice Index"
type: index
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
related:
  - "[[System Design]]"
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
tags:
  - index
  - practice
  - system-design
---

# System Design Practice Index

> [!abstract] Purpose
> Ten realistic design exercises. Each trains the **method** ([[System Design Approach]]) on a different domain, so you build the *habit* — not memorized answers. Do each one yourself first, end-to-end, **before** opening the reference solution. The reference is there to expose gaps in your *reasoning*, not to give you a script.

## How to practice (critical)

1. **Set a timer** — 30–45 minutes per design. This mirrors a real session and fights perfectionism.
2. **Run the 7 steps on paper** — clarify → estimate → bottleneck → design → tradeoffs → failure → justify.
3. **Produce three artifacts**: a capacity table, a Mermaid diagram, and a written tradeoff justification.
4. **Only then** open the reference. Compare *reasoning*, not just components. Where did your bottleneck differ? Where did your estimate miss by >10×?
5. **Re-attempt on a spaced cadence** — a month later, redo a random one without notes. Fluency is the goal.

---

## Core notes to have open

- [[System Design Approach]] — the method every exercise runs.
- [[Capacity Estimation]] — the numbers and formulas.
- [[When Complexity Is Justified]] — why we reject components as often as we add them.
- [[High Availability Design]] — the redundancy/failover lens each design applies.

---

## The exercises

| Exercise | Domain / core lesson | Recommended order |
|----------|----------------------|-------------------|
| [[URL Shortener Design]] | Where the bottleneck really is; ID generation | 1 |
| [[File Storage Service Design]] | Metadata vs. bytes; object storage | 2 |
| [[Notification System Design]] | Fan-out, delivery semantics, dedupe | 3 |
| [[Social Media Feed Design]] | Fan-out on write vs. read; hot-feed cache | 4 |
| [[Chat System Design]] | Real-time hot path; cross-refs [[Capstone Project]] | 5 |
| [[Email Delivery System Design]] | Queues, retries, reputation | 6 |
| [[Collaborative Document Editor Design]] | CRDT/OT, ordering, presence | 7 |
| [[Payment System Design]] | Idempotency, exactly-once, ledger | 8 |
| [[Ride-Sharing System Design]] | Geospatial indexing, matching, multi-AZ | 9 |
| [[Video Streaming Platform Design]] | Bandwidth math; encoding ladder; CDN | 10 |

The ordering is pedagogical, not by difficulty: it builds from the least to the most distributed state.

---

## Practice log

| Exercise | Date | Time taken | Bottleneck I named | Gap found (comparing to reference) |
|----------|------|-----------|--------------------|------------------------------------|
| | | | | |
| | | | | |

Use the log to track which part of the *method* you keep missing (usually it's "naming the bottleneck" or "estimates" — the same place every time).

---

## Related Concepts

[[System Design]] · [[System Design Approach]] · [[Capacity Estimation]] · [[When Complexity Is Justified]] · [[High Availability Design]]
