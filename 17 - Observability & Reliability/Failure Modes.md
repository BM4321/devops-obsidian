---
title: "Failure Modes"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Graceful Degradation]]"
  - "[[Error Handling]]"
related:
  - "[[Graceful Degradation]]"
  - "[[Circuit Breaker]]"
  - "[[Incident Management]]"
  - "[[Alerts]]"
  - "[[SLO SLA SLI]]"
tags:
  - concept
  - failure
  - reliability
  - resiliency
---

# Failure Modes

## Definition
**Failure modes** are the *ways a system can fail*. In distributed systems, most failures are not "it's completely down" — they are **partial**, **cascading**, **correlated**, or **silent**. Designing for reliability means **cataloguing the ways each component can fail** and engineering a response for each category, because the failure *mode* determines the response: a silent data-corruption failure needs a very different defense than a loud total outage. A **failure-mode matrix** (per component × per failure type) is the practical deliverable that turns "make it reliable" into concrete mitigations.

## Why It Exists
Novice engineers plan for the failure they can picture ("the server goes down") and are blindsided by the failures that actually happen: the DB is up but *slow* (partial), one bad deploy takes down everything downstream (cascading), all instances die together because of a shared dependency (correlated), or data is silently corrupted with no error at all (silent). If you don't anticipate the *category* of failure, you can't design the defense — and you won't even know the failure occurred. Classifying failure modes lets you **plan a defense and a detection** for each, so reliability is designed, not discovered in an incident.

## Mental Model
Think of the **types of structural damage** an engineer assesses in a building — you don't just ask "will it collapse?" You ask *how* it might fail: is one floor sagging (partial)? Does removing one beam bring the whole roof down (cascading)? Do all floors share one weak foundation (correlated)? Is there a crack that's invisible until it's catastrophic (silent)? Each kind needs a different inspection and reinforcement. Systems are the same: **name the failure, then design the detection and the containment for that specific shape of failure.**

## The failure categories

### 1. Partial failure
A component works for some requests/users and not others, or is degraded (slow) but not down.
- **Example**: the DB handles reads but a specific shard/replica is slow; some rooms get messages, others don't.
- **Danger**: the *average* looks healthy (see [[Metrics]]), so it's easy to miss; a fraction of users experience a full outage silently.
- **Design**: alert on **percentiles (p99)** and per-key/per-partition error rates, not just aggregates; route around the bad partition.

### 2. Cascading failure
One failure triggers others, which trigger more — the problem grows until it takes the fleet down.
- **Example**: moderation API down → chat API retries keep timing out → threads pile up → chat API OOMs → gateway sees no healthy API → whole chat down.
- **Danger**: the *original* cause is small; the amplified outcome is catastrophic.
- **Design**: [[Circuit Breaker]] stops hammering the source; **timeouts** prevent hangs; **bulkheads** isolate resource pools per dependency; bound queues/threads.

### 3. Correlated failure
A single shared cause takes down *many* components at once, even though each is redundant.
- **Example**: all instances are same AZ same image; a bad deploy or one AZ outage kills all together; or every service shares one auth provider that fails.
- **Danger**: redundancy is an illusion — the copies share a common dependency, so the "redundancy" doesn't help.
- **Defense**: **diversity** — multi-AZ/multi-region, canary/shadow deploys, independent (non-shared) dependencies, no single shared of failure (SPOF) in the *correlated* sense.

### 4. Silent failure
The system is wrong but **doesn't error** — data corrupted, lost, or wrong, with success statuses.
- **Example**: a message is "delivered" but the receiver's copy is silently dropped; a write is lost on failover with no error; a log truncates.
- **Danger**: the most dangerous — no alert fires, no error surfaces; you don't know until a user notices or data proves wrong.
- **Defense**: **detection-oriented design** — checksums, reconciliation/jobs that verify, cross-source comparison, read-after-write, and **alerts on *absence*** (expected jobs not running, message counts mismatched), not just on errors.

## How to build a failure-mode matrix
For each component, list: what it depends on, what can fail, *how* it fails (which category), the **symptom** (how you'd detect it), the **blast radius**, and the **mitigation**.

| Component | Failure mode | Symptom / detection | Blast radius | Mitigation |
|-----------|--------------|---------------------|--------------|------------|
| PostgreSQL | Partial (read replica lag) | Read latency p99, staleness check | Reads show old data | Route writes to primary, read from quorum |
| PostgreSQL | Correlated (single shared DB) | All replicas down together | Total outage | Multi-region replicas, DR |
| Moderation API | Cascading (timeout hammers) | Error rate up, threads piling | Chat send blocked | [[Circuit Breaker]] + timeout |
| Redis | Silent (lost writes no error) | Miss reconciliation | Some messages lost | Checksums + read-after-write check |
| Deploy | Correlated (same bad image) | All pods crash at once | Full outage | Canary, progressive rollout |

The matrix is a **living document** — updated after every incident and postmortem — that encodes how you'll detect and survive each failure *before* it happens.

## Example
The chat app's real-time delivery has four failure modes planned:
- **Partial**: one room's fan-out is slow → route that room to a degraded path, alert on per-room latency.
- **Cascading**: message store slow → **circuit breaker** stops write-path pileup; the read path (cache) keeps serving.
- **Correlated**: all gateway replicas share one Kafka cluster → the Kafka cluster is a **shared cause**; add a second cluster / tolerate its outage.
- **Silent**: a delivery ack lost with no error → a **reconciliation job** re-checks every undelivered batch and alerts on gaps, so silence becomes a visible discrepancy.

## Code Example
Detecting a **silent** failure — reconciliation that alerts on *absence* of expected work:

```python
# A reconciliation job that detects silent loss (no error anywhere)
def reconcile_deliveries(room_id):
    delivered = store.count(f"delivered:{room_id}", last_hour)
    sent = events.count(f"sent:{room_id}", last_hour)
    if sent != delivered:
        alert(f"delivery_gap room={room_id} sent={sent} delivered={delivered}",
              severity="ticket")          # silent-loss became visible
```
A silent failure produced no error; only a comparison of independent counts reveals the gap.

## Architecture Example
```mermaid
flowchart TB
    subgraph Failed[How it fails]
        Partial[Partial - one shard bad] --> Route[Route around it + p99 alert]
        Cascade[Cascading - dependency piles up] --> CB[Circuit breaker + bulkhead]
        Corr[Correlated - shared cause] --> Div[Diversity - multi-AZ/canary]
        Silent[Silent - no error] --> Recon[Reconciliation + absence alert]
    end
```
Each failure category maps to a specific defense — the matrix is the design that links them.

## Tradeoffs
| Defense | Protects against | Costs |
|---------|------------------|-------|
| Percentile + per-partition alerts | Partial (hidden) failures | Complexity; tuning |
| Circuit breakers / timeouts | Cascading | Slightly degraded feature on trip |
| Diversity (multi-AZ, canary) | Correlated | Cost, ops, slower deploys |
| Reconciliation/checksums | Silent | Extra compute, latency, complexity |

The balance: **you can't defend against everything equally; spend where the failure is *likely* and *damaging*** — the matrix is how you see the tradeoffs explicitly.

## Common Mistakes
- **Planning only for "totally down"** — missing the partial, correlated, and silent failures that dominate.
- **Ignoring correlated failures** — false confidence from "redundancy" that shares one failure.
- **No defense against silent failure** — no reconciliation, so corruption goes unnoticed.
- **Unbounded retries feeding cascades** — the retry loop becomes the cascade.
- **The matrix written once and never updated** — it must be revised after every incident.
- **Not distinguishing "loud" from "silent"** in alert design — you alert on errors but not on *missing* expected activity.

## When To Use
- **During design** — before building, catalog how each dependency can fail.
- **Before incidents** — write detection and mitigation for each category, so an outage is a response, not a discovery.
- **After incidents** — extend the matrix with the failure you just saw.
- **Capacity/chaos reviews** — validate that your defenses actually contain each mode.

## When NOT To Use
- **Trivial single-service systems** with one dependency and no cascade risk — a matrix is overkill.
- **Where you won't maintain it** — a stale matrix is dangerous (it gives false confidence).

## Related Concepts
- [[Graceful Degradation]] — the response once a failure mode is detected.
- [[Circuit Breaker]] — the primary defense against cascading failure.
- [[Incident Management]] — what you run when a failure mode isn't fully contained.
- [[Alerts]] — how you detect partial and silent failures.
- [[SLO SLA SLI]] — failure modes are what can cause an SLO miss.

## Case Study
The chat app "only planned for the server being down," and an incident made that obvious: a deploy pushed one bad image to all replicas (correlated), the moderation dependency started timing out (cascading), and — worst — a write-ahead-log replay bug silently dropped a fraction of messages with every message "delivered" (silent), discovered only when users complained. The team built a **failure-mode matrix**:
- **Correlated**: canary + progressive rollout, no single shared cluster for real-time.
- **Cascading**: circuit breakers + timeouts on moderation and message-store.
- **Partial**: per-room and per-shard latency alerts (p99).
- **Silent**: a reconciliation job comparing sent vs delivered counts, alerting on gaps.

The next failure — a DB shard slowing — was caught as *partial* by a per-shard p99 alert, routed around, and resolved before users noticed. The lesson: **you can't defend against a failure you never named; classify each failure mode, build detection and containment for it, and keep the matrix current after every incident.**

## Quiz
<details>
<summary>1. What are the four categories of failure modes in a distributed system?</summary>
Partial (a component fails/degrades for some requests, not all — easy to hide behind averages), cascading (one failure triggers further failures that amplify outward), correlated (one shared cause — bad image, shared dependency, single AZ — kills many redundant components at once), and silent (the system is wrong but succeeds — data lost/corrupted with no error). Each needs a different detection and defense.
</details>

<details>
<summary>2. Why is a silent failure the most dangerous, and how do you detect it?</summary>
Because it produces no error — a message is "delivered" but lost, data is corrupted, an ack is fake — so no alert fires and no one notices until a user does or data proves invalid. You detect it by designing for *absence*: checksums, reconciliation jobs that compare what was sent vs received, read-after-write checks, and alerting on *missing* expected activity (a job that should run, a count that should match), not just on errors. Silence is made visible by a comparison, not an error handler.
</details>

<details>
<summary>3. What is a failure-mode matrix and how do you build and use one?</summary>
A failure-mode matrix is a table per component × possible failure, listing the category, the symptom/detection, the blast radius, and the mitigation. You build it during design (cataloging how each component can fail) and maintain it after every incident. You use it to decide detection (alerts) and defense (circuit breakers for cascading, diversity for correlated, reconciliation for silent, percentiles for partial) — turning "make it reliable" into concrete, per-failure defenses that are already planned before an outage.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You inherit a chat system that "hasn't gone down," yet users complain of lost messages, and one bad deploy once killed the whole fleet. You suspect all four failure modes are present but unnamed. Produce a failure-mode matrix for the chat's message-delivery path (covering at least one partial, one cascading, one correlated, and one silent failure), and for each: the detection signal, the alert, and the containment — with the tradeoffs of each defense.

<details>
<summary>Reference approach</summary>
A senior matrix for the message-delivery path:
1. **Partial**: a single room's fan-out to one shard slows/fails while the rest is fast.
   - *Detection*: per-room / per-partition **p99 latency and error rate** (not global average).
   - *Mitigation*: route around the bad shard, allow that room to degrade (queue its fan-out) while others stay full speed; alert only on that partition.
2. **Cascading**: the message-store (or a moderation/search) dependency slows → write path piles up → API threads exhaust → everything blocks.
   - *Detection*: queue-depth/thread-pool saturation + error-rate inflection.
   - *Mitigation*: [[Circuit Breaker]] + strict **timeouts** + **bulkhead** per dependency, and bound retries (never retry an open breaker). Contain to the one dependency.
3. **Correlated**: all gateway replicas use the same shared Kafka cluster / the same Docker image / one AZ — so one shared cause takes them all down, defeating the "redundancy."
   - *Detection*: check that redundancy is *not* correlated (diverse instances, multi-AZ); monitor for simultaneous failure across "redundant" units.
   - *Mitigation*: **diversity** — multi-AZ, independent clusters, **canary + progressive rollout** (never ship one bad image to all), so a shared cause is unlikely.
4. **Silent**: a delivery ack is recorded but the receiver's copy never persisted/replayed — "delivered" yet lost.
   - *Detection*: **reconciliation** comparing sent vs delivered counts per message/room, read-after-write, checksums — alerting on *absence*/gap, since no error exists.
   - *Mitigation*: detect, then retry/requeue the gap; alert on the gap; keep an audit trail.
The senior point: **classify each failure and build a matched detection (per-partition, load-shaped, diversity-audit, reconciliation) and containment (breaker/bulkhead, diversity, requeue) — and update the matrix after every postmortem so the system's defenses improve with each incident.**
</details>

---
> [!info] Next
> [[System Design Approach]] · Back to [[Software Architecture Roadmap]]
