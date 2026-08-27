---
title: "System Design Approach"
type: concept
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[Architecture Fundamentals]]"
  - "[[Capacity Estimation]]"
related:
  - "[[Capacity Estimation]]"
  - "[[When Complexity Is Justified]]"
  - "[[High Availability Design]]"
  - "[[Architecture Decision Records]]"
tags:
  - concept
  - system-design
  - method
---

# System Design Approach

> [!abstract] One-line summary
> **System design** is a repeatable **7-step method** — clarify requirements → estimate scale → find the bottleneck → design around it → evaluate tradeoffs → analyze failure → justify — that turns any vague product ask into a defensible architecture, regardless of the domain.

## Definition

System design is the discipline of **deriving an architecture from a set of requirements and constraints**. It is *not* a menu of components ("use a queue, a cache, a CDN") — it is a chain of reasoning in which every component is a *consequence* of an estimate, a constraint, or a named bottleneck. The same prompt can yield radically different designs depending on the answers to a handful of clarifying questions; the method exists to surface and test those answers.

## Why It Exists

Interviews, architecture reviews, and real planning all share the same trap: people jump to solutions before agreeing on the problem. When you design against the *wrong* scale or the *wrong* NFR, you produce a system that is simultaneously over-engineered (unjustified complexity) and under-engineered (missing the actual constraint). The method exists to impose **order and evidence** on a process that otherwise defaults to intuition and fashion. It gives you the *habit* of making each decision only after you have something to decide *against*.

## Mental Model

**You are a triage doctor, not an architect drawing blueprints.** A patient (the product idea) arrives with a symptom. Your job is not to order every available test — it's to find **the one organ that will kill the patient first**, treat it, then re-evaluate. Every system has a *single dominant bottleneck* (the organ). Design starts by finding it and shaping everything else around it. All the extra components (queues, caches, shards) are treatments you only administer when a measured symptom *earns* them.

A second mental model: **the funnel.** Every design flows narrow → wide: requirements funnel to estimates, estimates funnel to one bottleneck, the bottleneck funnels to the core component, and everything else (the rest of the architecture) is what's needed to support that core component.

## How It Works

### Step 1 — Clarify requirements

Before anything, resolve the ambiguity that makes the question answerable. Get functional scope (what are the core flows?) and non-functional constraints (scale, latency, availability, durability). Push until the prompt is concrete.

> [!important] The clarifying questions
> - **Functional:** What are the top 2–3 user flows? Who are the users? What are the inputs/outputs?
> - **Scale:** How many users / requests? Read-to-write ratio? Data size per record?
> - **NFRs:** What latency is acceptable? What availability? What durability (can we lose writes)? Consistency level?
> - **Constraints:** Budget? Team? Existing infra? Geography? Compliance (GDPR/PII)?

> [!tip] The "How to sign" negotiation
> Get the *hard constraints* first, and reflect them back. "So we need ~1M daily active users, writes that must never be lost, and a read p99 under 200ms — is that right?" If the interviewer/PM says "let's keep it simple," **that's a constraint too** — record it and design simpler.

### Step 2 — Estimate scale

Before any component choice, put numbers on the system. See the full treatment in [[Capacity Estimation]]. Compute, at minimum:

- **Traffic (QPS / RPS)** — request rate at peak.
- **Storage** — data volume and its growth.
- **Bandwidth** — network in/out, especially for media.
- **Cache size** — the working set that must fit in memory.

Estimates are *order-of-magnitude*, not precise. Round up generously, sanity-check against the clarified scale, and write down the assumptions ("DAU 10M, peak = 10× average").

### Step 3 — Identify the bottleneck

Every system is constrained by one thing that dominates. Common bottlenecks by stage of growth:

| Stage | Typical bottleneck |
|-------|-------------------|
| Single server | CPU / connections / DB writes |
| Few servers | DB reads, network I/O |
| Many servers | Cross-node coordination, data consistency, hot keys |

**Ask: what fails first as we turn up the dial?** For a read-heavy feed: reads. For a chat app: write fan-out / ordering. For video: bandwidth. For payments: exactly-once integrity. Naming the bottleneck makes Step 4 deterministic instead of a shopping list.

### Step 4 — Design around the bottleneck

Every architectural choice should exist to relieve the named bottleneck. The design is the *consequence*:

- **Read bottleneck** → cache, replication, read replicas, CDN, denormalization.
- **Write bottleneck** → queues, batching, sharding, event sourcing.
- **Bandwidth bottleneck** → compression, CDN, encoding, fewer round trips.
- **Consistency bottleneck** → ordering, single-writer, idempotency keys.

### Step 5 — Verify with tradeoffs

Every mitigation you added has a cost — run a tradeoff table, *for this system*, not in the abstract. Cache adds staleness; sharding adds cross-shard complexity; a queue adds ordering/dedup problems; a CDN adds invalidation. For each choice, state the accepted cost. See [[When Complexity Is Justified]].

### Step 6 — Discuss failure modes

Assume each component dies. What happens? Does the user see degraded or broken? Can you recover, and at what durability/consistency cost? Name 2–3 failure scenarios, the blast radius, and the mitigation (replica, retry, fallback, circuit breaker). A design that only works when everything works is not a design.

### Step 7 — Justify

Close the loop: "Here is the bottleneck, here is why my components relieve it, here is the evidence/estimates, here is what I gave up." This final *synthesis* is what distinguishes a junior from a senior answer. Optionally record each decision as an [[Architecture Decision Records|ADR]] so the reasoning persists.

## Worked Mini-Example

**Prompt:** "Design a URL shortener that handles a viral marketing campaign of up to 10,000 clicks per second at peak, and must keep historical click counts."

**Step 1 — Clarify:** DAU? → "peaks 10k clicks/s, total 1M short links created, top 5 links see 90% of traffic." Read-heavy? Yes — every redirect is a read. Durability of counts? → "accurate counts are a business metric." Latency → "as low as possible, user-facing."

**Step 2 — Estimate:** 10k rps peak ≈ 864M reads/day. Storage: 1M–5M links × ~200 bytes ≈ 1 GB — trivial. Cache working set: top 5M links, each ~200 bytes ≈ 1 GB → fits a single Redis.

**Step 3 — Bottleneck:** Reads at 10k rps against a single DB — that's the bottleneck. Writes (link creation) are tiny. The bottleneck is the read path.

**Step 4 — Design around it:** Put the hot mapping in a cache (Redis) → single-box Redis ~200k rps reads ≫ 10k, so one cache handles it. DB only handles new-link writes and counts. Use a hash-based ID generator (base62) since we control both directions.

**Step 5 — Tradeoffs:** Cache adds staleness → acceptable, we write-through and expiry short. Could add CDN → not needed at 10k rps, premature. So we *reject* the CDN.

**Step 6 — Failure:** Redis dies → fall back to DB (slower but correct), DB absorbs traffic temporarily; counts are written eagerly so no loss. DB dies → Redis still serves redirects (degraded), redirects still work, only new links fail.

**Step 7 — Justify:** One cache + one DB + one id generator. We accept cache staleness, and we deliberately reject sharding/CDN because the bottleneck (10k reads/s) fits one node, and sharding would cost far more than it saves at this scale.

## Architecture Example

```mermaid
flowchart LR
    U[User clicks short link] --> LB[Load balancer]
    LB --> API[Redirect API]
    API -->|read hit| R[(Redis cache)]
    API -->|read miss| PG[(PostgreSQL)]
    PG --> R
    API --> REDIRECT[302 to long URL]
    API -. async .-> MQ[Metric queue]
    MQ --> COUNT[(Count store)]
```

The bottleneck (read path) is relieved by the cache; the write path (link creation + counts) is decoupled behind a queue so redirect latency never waits on counting.

## Tradeoffs

The **method itself** is the tradeoff to weigh: imposing structure takes upfront time (clarifying, estimating) that feels slow when the problem "seems obvious." The payoff is avoiding the far costlier mistake of designing against the wrong scale or the wrong bottleneck.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Mostly the thinking-time cost; a good method avoids building the wrong thing. |
| Complexity | Reduces | Imposes order, filters out gold-plating. |
| Performance | Improves | Guarantees you design around the real bottleneck. |
| Scalability | Improves | Estimates drive scale choices explicitly. |
| Reliability | Improves | Failure modes are named and designed for. |
| Operational burden | Reduces | You only add what earns its ops cost. |
| Dev experience | Better | Decisions become defensible and reviewable. |

## Common Mistakes

- **Skipping the clarifying step** and designing against your own invented requirements — then discovering the actual constraint was different.
- **Using a component menu** — "every system needs a queue + CDN + microservices" — instead of deriving from the bottleneck.
- **Miscalculating scale** — 10k rps vs. 1k rps changes the design; state assumptions and round generously.
- **Not naming the bottleneck** — designing five mitigations when one dominates.
- **Designing only for the happy path** — no failure-mode discussion.
- **Over-justifying** — defending a solution as "best practice" rather than "best *for this* bottleneck."
- **Silence about tradeoffs** — claiming a design has no downsides; every real design has them.

## When To Use

- Any system-design prompt, interview, or greenfield planning session.
- Whenever the scale, NFRs, or constraints are under-defined and influence the architecture.
- Reviewing an existing design that "feels" bloated or fragile — run the steps to expose the un-stated assumption.

## When NOT To Use

- When you're *fixing* a small, well-bounded bug (the method is overkill for a targeted change).
- When the requirements are already frozen and fully estimated — then the design *is* the consequence; you just document it.
- When a decision genuinely doesn't matter and you're gold-plating — the method can feed over-thinking; know when to stop.

## Related Concepts

[[Capacity Estimation]] · [[When Complexity Is Justified]] · [[High Availability Design]] · [[Architecture Decision Records]] · [[Architecture Fundamentals]] · [[Software Architecture Roadmap]] · [[Progressive Architecture]]

## Case Study

Every exercise in this stage runs this exact method. See the [[System Design Practice Index]] — each prompt is a fresh instance of the same 7 steps, so you train the *habit* rather than the answer. The chat system is the recurring test: its design is determined by a bottleneck (real-time fan-out) that the method makes explicit before any component is chosen.

## Quiz

<details>
<summary>1. Why must the clarify step come before any component choice?</summary>
The same product (e.g., a URL shortener) is architected completely differently at 100 reads/s vs. 10k reads/s, and under "never lose writes" vs. "best-effort." Choosing components without agreement on scale and NFRs is deciding blind — you optimize for a problem that may not be yours.
</details>

<details>
<summary>2. What distinguishes a junior from a senior system-design output?</summary>
The senior output is a **chain of reasoning**: estimates → named bottleneck → components derived from it → explicit tradeoffs → failure modes. The junior output is a **menu of components** drawn from recall, with no "why." Both may draw similar boxes; only one can defend them.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A product manager asks for a system that "can handle 100 million users." Your first clarifying question reveals that "users" means *signups*, not *concurrent* users, and that 99% of them are inactive within a week. The PM insists "we need a distributed system." Apply the 7-step method to decide what you would actually build and what you would push back on. Write the single hardest bottleneck you'd name and the one component you'd refuse to add and why.

<details>
<summary>Reference reasoning</summary>
Step 1 strips "100M users" to: ~1M *active* users, tiny concurrent load, and mostly-write (signups) with little read activity. Step 2: signups at peak are low — a single well-tuned PostgreSQL + cache handles millions of writes/s? No — handle realistically, thousands of signups/s peak. Step 3: the bottleneck is *durability and correctness of writes*, not throughput — you're losing a signup = losing a customer. Step 4: a single DB with replication + a queue for async onboarding email, not a sharded fleet. Step 5: tradeoff — you accept a single-writer DB and reject premature sharding. Step 6: replicate for failover; the async queue is the durability net. Step 7: the "scale" is a signup metric, not a concurrency metric — the true load is trivial; you refuse the distributed components because their complexity outranks the (tiny) scale. The hardest push-back: reframing the PM's metric so the design is honest about what "scale" means.
</details>

## Further Reading

- **Alex Xu, *System Design Interview*** — why: a solid scaffold of exercises that reward the same 7-step method.
- **Kleppmann, *Designing Data-Intensive Applications*** — why: the underlying correctness/complexity tradeoffs for the components you'll name.

---
> [!info] Next
> [[Capacity Estimation]] · Back to [[Software Architecture Roadmap]]
