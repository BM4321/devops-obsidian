---
title: "System Design"
type: index
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
related:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[High Availability Design]]"
  - "[[When Complexity Is Justified]]"
tags:
  - index
  - stage
---

# System Design — Stage 15

> [!abstract] Purpose
> This stage trains the **method** of system design: turning a vague product ask into a concrete, justified, defensible architecture. The deliverable is *fluency in reasoning* — not memorized answers to specific problems. By the end you can take any design prompt, clarify it, estimate its scale, find its bottleneck, and design around that bottleneck while naming every tradeoff you accepted.

---

## Goal

Move from "I know individual components" to "I can assemble and defend a whole system under constraints." A senior engineer is judged not on the box-and-arrow diagram they draw but on the **questions they ask, the estimates they produce, and the reasons behind each choice**.

## Objectives

By the end of this stage you can:

1. Run the **universal 7-step method** on any prompt. See [[System Design Approach]].
2. Produce defensible **capacity estimates** (QPS, storage, bandwidth, cache) without calculators. See [[Capacity Estimation]].
3. Identify **the** bottleneck of a given system and design around it.
4. Decide **when complexity is justified** and when it is waste. See [[When Complexity Is Justified]].
5. Design for **availability** — redundancy, failover, multi-AZ, zero downtime. See [[High Availability Design]].
6. Walk through a design **under failure**: what breaks, how it degrades, how you recover.
7. Communicate a design **to a skeptical peer**: state assumptions, justify choices, accept tradeoffs.

---

## Core Notes

| Note | What it teaches |
|------|-----------------|
| [[System Design Approach]] | The universal method — the meta-note of this whole curriculum. |
| [[Capacity Estimation]] | Traffic, QPS, storage, bandwidth, cache — formulas + realistic numbers. |
| [[When Complexity Is Justified]] | Measured triggers for adding queues, brokers, sharding, CDN. |
| [[High Availability Design]] | Redundancy, failover, zero-downtime, multi-AZ. |

> [!note] Note on "Progressive Architecture"
> The note `05 - Architecture/Progressive Architecture.md` already exists. In this folder we keep **[[When Complexity Is Justified]]**, which answers the operational "how do I decide" question that the concept note poses.

---

## Practice

Practice is the entire point of this stage. Reasoning only becomes real when you do it, on unfamiliar systems, against your own perfectionism.

Work through the exercises in order. Each is a full, realistic design prompt. Do **not** read the reference solution until you have produced your own design end-to-end — including estimates and tradeoffs.

**The practice index lives in** `[[System Design Practice Index]]`.

| Exercise | Core lesson |
|----------|-------------|
| [[URL Shortener Design]] | Where the bottleneck really is; ID generation. |
| [[File Storage Service Design]] | Metadata vs. bytes; object storage. |
| [[Notification System Design]] | Fan-out, delivery semantics, dedupe. |
| [[Chat System Design]] | Real-time hot path; cross-references the Capstone. |
| [[Social Media Feed Design]] | Fan-out on write vs. read; caching a hot feed. |
| [[Ride-Sharing System Design]] | Geospatial indexing, matching, multi-AZ. |
| [[Video Streaming Platform Design]] | Bandwidth math; encoding ladder; CDN. |
| [[Payment System Design]] | Idempotency, exactly-once, ledger. |
| [[Email Delivery System Design]] | Queues, retries, reputation, SPAM. |
| [[Collaborative Document Editor Design]] | CRDT/OT, ordering, presence. |

---

## Project

**Stage project:** Design one of the following end-to-end and defend it in writing as an ADR-backed architecture brief (use the `ADR Template`):

1. A **short-link analytics service** — combines capacity estimation, caching, and eventual-consistency reporting.
2. A **ride-fare splitter** — cross-references the payment and ride-sharing exercises.
3. A **multi-tenant notification hub** — pushes the notification design to multi-tenant constraints.

Deliverable: 3–5 ADRs, one system diagram, one capacity table, one failure-mode analysis. Goal: *someone else could implement your design without asking you a single architectural question.*

---

## Final Assessment

Pass all of the following to complete the stage:

- [ ] Produce a **complete design** for an unfamiliar prompt in 45 minutes, using the 7-step method, without notes.
- [ ] Make **correct order-of-magnitude estimates** for traffic, storage, and bandwidth for that design.
- [ ] **Name the bottleneck** and show the design mitigates it.
- [ ] **List 5 trade-offs** you accepted and justify each in one sentence.
- [ ] **Describe 3 failure modes** and how each degrades and recovers.
- [ ] Explain **when you would refuse to add** a queue/CDN/shard, and why.

> [!tip] Senior-level bar
> The easiest tell of a junior designer: they describe *what they would build* without *why*. The senior bar is reached when your diagram is a *consequence* of your reasoning, not a *menu* of components you happen to know.

---

## Related Concepts

[[Software Architecture Roadmap]] · [[Architecture Fundamentals]] · [[Capacity Estimation]] · [[System Design Approach]] · [[High Availability Design]] · [[Progressive Architecture]]

---

## Quiz

<details>
<summary>What is the single most important output of a system-design session?</summary>
The **reasoning chain** — the estimates, the named bottleneck, and the justified tradeoffs — not the diagram itself. A diagram without a "why" is a menu, not a design.
</details>

---

> [!info] Review
> This stage's review is practice, not reading. Re-attempt a random [[System Design Practice Index|exercise]] on a cadence and compare your reasoning against the reference each time.
