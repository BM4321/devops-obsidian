---
title: "Load Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: advanced
status: learning
prerequisites:
  - "[[Capacity Estimation]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Capacity Estimation]]"
  - "[[Performance Testing]]"
  - "[[Testing Strategy]]"
  - "[[Observability]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - load-test
  - k6
  - locust
  - performance
---

# Load Testing

> [!abstract] One-line summary
> Load testing subjects a system to **expected and maximum (and beyond) load** — a modeled number of concurrent users and request rate — via tools like **k6** and **locust**, then **ramps** the load, finds where latency and error rate blow out, identifies the **bottleneck**, and interprets results against a target — ideally probing **production cautiously**, not just staging.

## Definition

**Load testing** measures whether a system **holds up under a defined workload**: a specified number of concurrent users (or requests per second) performing realistic actions, sustained over time. It answers "**can it serve the expected load, at acceptable latency, without failing?**" — distinct from [[Performance Testing]] (which measures latency/throughput on a given load) and stress/soak tests (which push past limits or sustain over hours).

It uses tools like **k6** (scriptable, Go-based, high-concurrency) and **locust** (Python, interactive, distributed workers) to generate load, then **ramps** it up to find the breaking point. The output — throughput, latency percentiles, error rates, and where CPU/memory/queue length balloon — tells you **where the bottleneck is and how close to the ceiling you are**. The ultimate test runs **in production** (carefully), because isolated/staging environments don't represent real data shapes, cache warmth, and co-tenancy — but it must be done with guardrails so it doesn't degrade real users.

## Mental Model

Load testing is a **stress test of a bridge**: you drive increasingly heavy trucks across and watch where the bridge sags. Just before failure, you learn its true limit — and whether the first thing to sag is the **road** (latency), the **support pillars** (database), the **toll booth** (API/rate-limit), or a **cable** (some single point). The ramp is "drive heavier and heavier until you find the sag."

The **slow ramp** is crucial: it's not "hammer with N users instantly" (which just measures cold-start flakiness) but "climb to N gradually, observing where each layer starts to bend" — so you can point at *where* the limit is, not just *that* it exists.

## Why It Exists

Systems fail under load in ways unit/integration tests cannot see: **resource exhaustion** (CPU, memory, file descriptors, connection pools, thread limits), **queueing** (requests pile behind a slow dependency), **contention** (DB locks, cache thrash), and **bottlenecks** (one slow link serializes everything). These are emergent, multi-component behaviors. Load testing exists to:

1. **Prove the system meets its capacity target** (from [[Capacity Estimation]]) before launch or before a traffic spike.
2. **Find the bottleneck** — the single point that starts failing first — so you scale the right thing.
3. **Calibrate scaling** (auto-scaling thresholds, pool sizes, cache TTLs).
4. **Build a baseline** to compare against later changes and future [[Performance Testing]].

## How It Works

### 1. Model realistic load
From [[Capacity Estimation]]: users × sessions, a request-rate target, realistic actions (not just "GET everything"), realistic payload sizes, think-times.

### 2. Script the scenario
k6/locust define VUs (virtual users) that perform the user's actions in a loop.

### 3. Ramp
Increase VUs (or request rate) in **stages** — e.g., 0 → 50 → 100 → 200 VUs over 2 minutes each — observing latency/error as you go.

### 4. Measure and correlate
Watch: **response-time percentiles** (p50/p95/p99), **error rate**, **throughput** (req/s), and **system metrics** (CPU, memory, DB connections, Redis, connection pool saturation). The point where latency/p99 jumps or errors start is the **knee** — the practical limit.

### 5. Interpret
Find *what* saturated first (the bottleneck) — DB, API, WS broker, connection pool — and convert to a capacity number ("N req/s before p99 > 300ms").

## Example

**Scenario:** chat app — users send messages and poll history. Target from [[Capacity Estimation]]: 200 concurrent senders at ~5 msg/s with p95 < 500ms.

```
given: 200 concurrent virtual users, realistic send + read loop
ramp:   0 → 50 → 100 → 200 VUs over 3 minutes
act:   each VU sends a message and GETs history
observe: p95 latency per stage, error rate, and the API/DB metric
```

## Code Example

```javascript
// k6 script
import http from "k6/http";
import { check } from "k6";

export const options = {
  stages: [
    { duration: "1m", target: 50 },     // ramp to 50 VUs
    { duration: "1m", target: 100 },    // to 100
    { duration: "1m", target: 200 },    // to 200 — find the knee
    { duration: "1m", target: 0 },      // ramp down
  ],
  thresholds: {
    http_req_duration: ["p(95)<500"],   // FAIL if p95 > 500ms
    http_req_failed: ["rate<0.01"],     // FAIL if >1% errors
  },
};

export default function () {
  const res = http.post(
    "http://localhost:8000/messages",
    JSON.stringify({ channel_id: "general", text: "hi", idempotency_key: `${__VU}-${__ITER}` }),
    { headers: { Authorization: `Bearer ${__ENV.TOKEN}`, "Content-Type": "application/json" } },
  );
  check(res, { "status 201": r => r.status === 201 });
}
```

```python
# locust
from locust import HttpUser, task, between

class Sender(HttpUser):
    wait_time = between(0.5, 2)
    @task
    def send_message(self):
        self.client.post("/messages", json={"channel_id": "general", "text": "hi",
                                            "idempotency_key": f"{self.username}-{self.id}"})
```

## Architecture Example

```mermaid
flowchart LR
    subgraph LoadGen[k6 / locust]
        VU1[Virtual users]
        VU2[Virtual users]
    end
    LoadGen -->|ramped traffic| LB[API]
    LB --> API[app]
    API --> DB[(DB)]
    API --> CACHE[(Redis)]
    METRICS[p95 / errors / CPU / DB conns] -.observed.-> ASSESS[find the bottleneck]
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium–High | Tooling + real infra + careful prod runs. |
| Feedback | Good | Real, quantitative capacity signal. |
| Reliability | Medium | Needs a representative environment to mean anything. |
| Coverage | Whole-system under load | The only test that stresses orchestration. |
| Complexity | High | Modeling, ramping, instrumentation, interpreting. |
| Value | High | Without it, "will it scale?" is a guess. |

**Advantages:** quantifies real capacity, finds the actual bottleneck, validates [[Capacity Estimation]], predicts failure before a launch/spike. **Disadvantages:** cost/complexity; staging results can mislead (not representative); **bad prod load tests can degrade real users** — must be done cautiously with guardrails (see When NOT To Use / Security).

## Common Mistakes

- **Testing the happy path only** — no realistic read/write mix or think-times, so the model is wrong.
- **No ramp** — "all N at once" measures cold-start flake, not sustained capacity.
- **Ignoring percentiles** — reporting only average latency hides the tail that users feel (p99 is the user experience).
- **Not watching the bottleneck metrics** — you know it's slow but not *what*; you can't scale the right thing.
- **Staging ≠ prod** — testing against a toy DB/one replica gives numbers that don't transfer.
- **Running a big load test on prod during peak without guardrails** — you can degrade real users.
- **No baseline** — you can't compare "better/worse" without a stable reference run.

## When To Use

- **Before a launch or expected traffic spike** to validate the [[Capacity Estimation]] target.
- **When scaling / optimizing** — to know which bottleneck to fix and whether it moved.
- **Periodically** as a regression check ("still handles N req/s?").
- **In production, cautiously** — as the most representative environment, at low/off-peak, with watchdogs.

## When NOT To Use

- As a **one-off before every release** — that's [[Performance Testing]]; load tests are heavier, done on significant milestones or spikes.
- On a **non-representative staging** and then believing the numbers.
- **In production at full blast without** a review, low-time target, and rollback plan — that's how you take down live service.

## Related Concepts

- [[Capacity Estimation]]
- [[Performance Testing]]
- [[Testing Strategy]]
- [[Observability]]
- [[Scalability]]

## Case Study

**The Redis that was the real ceiling.** A chat team "knew" their API was the bottleneck, so they scaled out API pods before a launch. A careful load test with a proper **ramp** (50→100→200 VUs) revealed the actual bottleneck was the **Redis** backing the last-seen/unread store: at ~180 VUs, Redis connection saturation made p99 latency balloon to 3s and sent errors up, while the API pods were barely loaded. The ramp let them see *where the sag was* — a single bottleneck metric — not just that the system sagged. Fixing Redis (bigger cluster + connection pooling) pushed the real limit far past the target. Had they load-tested with a flat hammer, they'd have seen only "p99 is bad" and incorrectly scaled the API. The lesson: **the ramp + watching *which* metric breaks is what turns load testing from "is it slow?" into "what's the real bottleneck and limit?"**

## Explain It Yourself
> Without looking at the note, explain: "What is load testing, and how does it differ from performance testing?" Then explain why a ramp-up pattern reveals the real bottleneck.

## Common Wrong Mental Models
- **Wrong:** "Load testing just tells you if the system is slow."
  **Correct:** It measures whether the system sustains a defined load with acceptable latency and no errors — finding the bottleneck and the limit, not just 'slow or not'.
- **Wrong:** "A flat hammer of requests is the best way to load test."
  **Correct:** A **ramp** (0→50→100→200 VUs) reveals *where* latency/errors begin (the knee) and *which* component bends first. A flat blast only says 'slow'.
- **Wrong:** "The bottleneck is always the API."
  **Correct:** It can be any component — a load test with a ramp showed a chat team's real ceiling was Redis, not the API. Watch *which* metric breaks.
- **Wrong:** "Load testing is a one-time pre-launch activity."
  **Correct:** It's ongoing — re-test after changes, and use it to find the real limit, not just validate a guess.

## Scenarios

### Scenario 1: "The API was scaled but the system still sags"
**Situation:** A chat team scaled API pods, but p99 still balloons.

**Reasoning:** The real bottleneck was Redis (connection saturation), not the API.

**What you'd do:** Load test with a ramp and watch *which* metric breaks first. See the Case Study above.

### Scenario 2: "A flat load test only says 'p99 is bad'"
**Situation:** No clue which component is the limit.

**Reasoning:** A flat hammer doesn't reveal the knee or the component.

**What you'd do:** Use a ramp and observe where latency/errors begin and which component bends first.

### Scenario 3: "I need to find the system's real limit"
**Situation:** Capacity planning.

**Reasoning:** Load testing with a ramp finds the bottleneck and the limit.

**What you'd do:** Ramp up, watch the bottleneck metric, and fix the real ceiling.

## Progressive Exercises
1. **Beginner:** Explain the difference between load and performance testing.
2. **Intermediate:** Run a load test with a ramp and identify the knee.
3. **Advanced:** Identify the real bottleneck (not the assumed one) from the ramp.
4. **Engineering:** Design the load testing strategy for a chat app: ramp, bottleneck metrics, and capacity planning.

## Reasoning Quiz
<details>
<summary>1. What is load testing, and how does it differ from performance testing?</summary>
Load testing measures whether the system sustains a defined load (concurrent users / req/s) with acceptable latency and no errors — finding the bottleneck and the limit. Performance testing measures per-request latency/throughput characteristics on a given load.
</details>

<details>
<summary>2. Why is a ramp-up load pattern important, and what does it reveal?</summary>
Climbing 0→50→100→200 VUs reveals *where* latency/errors begin (the 'knee') and *which* component bends first, instead of a flat blast that only says 'slow'.
</details>

<details>
<summary>3. Why isn't the API always the bottleneck?</summary>
Any component can be the limit. A ramp showed a chat team's real ceiling was Redis connection saturation, not the API. Watch which metric breaks.
</details>

<details>
<summary>4. Why is load testing ongoing, not one-time?</summary>
The system changes; re-test after changes and use it to find the real limit, not just validate a guess.
</details>

## Quiz

<details>
<summary>1. What is load testing, and how does it differ from performance testing?</summary>
Load testing measures whether the system sustains a defined load (concurrent users / req/s) with acceptable latency and no errors — finding the bottleneck and the limit. Performance testing measures per-request latency/throughput characteristics on a given load.
</details>

<details>
<summary>2. Why is a ramp-up load pattern important, and what does it reveal?</summary>
Climbing 0→50→100→200 VUs reveals *where* latency/errors begin (the "knee") and *which* component bends first, instead of a flat blast that only says "slow."
</details>

<details>
<summary>3. What bottleneck metrics should you watch, and why not just response time?</summary>
Alongside p95/p99 and error rate, watch resource/limit metrics (CPU, memory, DB connections, connection pools, Redis) — because latency/error only say "it's slow," not *what* failed first and needs scaling.
</details>

<details>
<summary>4. Why can a staging load test mislead, and what does that push you toward?</summary>
Staging often has different data shapes, fewer instances, no real co-tenant traffic, so numbers don't transfer. It pushes you toward carefully testing in **production** at low/offload times, with guardrails, as the most representative.
</details>

<details>
<summary>5. Give two mistakes that make a load test meaningless or harmful.</summary>
(1) No realistic workload (all GET, no think-time, wrong mix) — the model is wrong. (2) Running it at prod peak without guardrails — you degrade real users. Also: reporting only average latency, and not instrumenting the bottleneck metrics.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app must support a 10× traffic spike for a launch (from [[Capacity Estimation]]: ~500 concurrent users, ~40 msg/s sustained, p95 < 500ms). You have one staging env (single pod, no Redis) and a real prod. You must know the real ceiling and the bottleneck before launch.
> - Design a **load-test plan** (k6 or locust): the realistic workload mix, the ramp, the thresholds, and the metrics you'll watch to *find the bottleneck*.
> - Explain **why and how** you'd run the decisive test **in production** — the guardrails (time, low VUs first, staging baseline first, labels/observability, auto-scaling watch, rollback plan) so real users are protected.
> - Interpret a sample result set: p95 jumps from 120ms→800ms at 160 VUs while DB connections hit the pool max; API CPU at 40%. What's the bottleneck, and what do you fix? How does this bind to [[Capacity Estimation]]?
>
> <details><summary>Reference approach</summary>
> Workload: mix 60% POST /messages, 30% GET /history, 10% WS connect with realistic think-times; ramps 0→50→100→160→220 with 1-min holds; thresholds p95<500ms, error<1%. Run the decisive one in prod: **after hours**, start low, label traffic (`loadtest=true`) for tracing, enable auto-scaling + a watchdog that aborts if p95 exceeds the threshold, alert team, and have a rollback (drop VU instantly) plan — never at peak. Sample per-stage p95, error rate, and per-resource metrics (DB connections, Redis, API CPU). Sample result: p95 blows out at 160 VUs but DB connections/CPU is idle → the bottleneck is **not the DB**; it's the **API → Redis** connection pool (or a single writer/sequence bottleneck). Fix: scale/optimize the Redis connection pool, not the DB or API pods. Feed the resulting "sustainable = ~130 VUs / ~30 msg/s at p95<500ms" back into the capacity estimate and auto-scaling triggers — the load test makes the estimate concrete and reveals the true limiting resource.
</details>

---
> [!info] Next
> [[Performance Testing]] · Back to [[Software Architecture Roadmap]]
