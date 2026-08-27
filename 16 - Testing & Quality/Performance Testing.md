---
title: "Performance Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Testing Strategy]]"
  - "[[Load Testing]]"
related:
  - "[[Load Testing]]"
  - "[[Capacity Estimation]]"
  - "[[Testing Strategy]]"
  - "[[Observability]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - performance-test
  - benchmarking
  - profiling
  - latency
---

# Performance Testing

> [!abstract] One-line summary
> Performance testing measures the **latency and throughput characteristics** of a system at a given workload — via **benchmarks** and the **p95/p99** percentiles that define user experience — and uses **profiling** to find *where time and allocations go*, so you optimize the real hot path instead of guessing.

## Definition

**Performance testing** quantifies how *fast* a system is: **latency** (how long a request takes), **throughput** (how many requests per second it sustains), and the **distribution of that latency** — the **percentiles** like **p50, p95, p99** that describe the user experience, not just the average. It produces **benchmarks** — a stable, reproducible baseline ("this endpoint serves 200 req/s at p99 < 300ms on this hardware") — used to compare versions and detect regressions.

It's closely tied to but distinct from [[Load Testing]]: load testing asks "**can it handle N users / req/s?**" (capacity and bottlenecks); performance testing asks "**how fast is each request?**" (latency/throughput characteristics). The two use overlapping tools and inform each other. **Profiling** — sampling CPU time, memory, and where each call spends its time — is the debugging companion that turns "it's slow" into "this function/query/alloc is the cost."

## Mental Model

Latency is a **distribution, not a single number**. Most requests are fast, but the ones that matter for user feel are the **tail** — the p99 that represents "the slowest 1 in 100 users." Averages hide the tail: an average of 100ms can hide a system where 90% are 50ms and 10% are 550ms (p99 = slow), and users feel the 550ms.

Think of the **percentile as the language of user experience**: p50 = the typical user; p95 = "almost everyone"; p99 = "the unluckiest regular user." Optimizing the median while ignoring p99 is optimizing the wrong user. Profiling is the **magnifying glass** — after a benchmark says "slow," you zoom in on where the milliseconds actually go (a query, a lock, a GC, a serialization) to fix the real cause.

## Why It Exists

Performance bugs — a single N+1 query, an unbounded cache, a serialized write, a leak — are emergent and invisible to correctness tests. A suite that verifies *what* the system does can't verify *how fast*. Performance testing exists to:

1. **Give a number** to "fast enough" (SLOs: p99 < 300ms) and check you meet it.
2. **Catch regressions** — a code change that slows an endpoint by 3× is a bug, caught by a benchmark.
3. **Support [[Capacity Estimation]] and [[Load Testing]]** — you need per-request latency to compute capacity.
4. **Find the real cost** via profiling, so optimization is targeted, not guesswork.

## How It Works

### 1. Define the SLO target
From [[Capacity Estimation]] / product: acceptable p50/p95/p99 latency for the user journey, e.g., `GET /history` p95 < 400ms, `POST /messages` p99 < 300ms.

### 2. Benchmark under a defined, representative load
Run the endpoint at a *fixed, realistic* workload (the same VUs/rate as load testing) and record the percentile latency + throughput. This is the **baseline**.

### 3. Compare baselines (regression test)
Re-run on code changes; a percentile that regresses past a threshold fails the build.

### 4. Profile to find the cost
When slow, profile (py-spy, cProfile, go tool pprof, a profiler in the app) to see *where* the time goes: query, allocation/GC, serialization, a lock, network, etc.

### 5. Optimize the real bottleneck, re-benchmark, repeat
Improve the measured cost, confirm the percentile improved, and re-baseline.

## Example

**Endpoint:** `GET /messages?channel=general`.

```
benchmark at 50 req/s: p50=40ms, p95=180ms, p99=900ms
target (SLO): p95 < 400ms → PASS, p99 < 500ms → FAIL
profile → finds 85% of p99 time is the N+1 author query (users fetched per message)
fix → batch the author lookup
re-benchmark: p99 900ms → 220ms → PASS
```

## Code Example

```python
# Benchmark p95/p99 with the same HTTP client (no heavy tool needed)
import time, statistics, httpx

def benchmark(url, n=200, conc=10):
    results = []
    # run n requests concurrently, collect latencies
    for _ in range(n):
        t0 = time.perf_counter()
        httpx.get(url)
        results.append((time.perf_counter() - t0) * 1000)
    results.sort()
    p95 = results[int(len(results)*0.95)]
    p99 = results[int(len(results)*0.99)]
    print(f"p50={statistics.median(results):.1f}ms p95={p95:.1f}ms p99={p99:.1f}ms")

run("http://localhost:8000/messages?channel=general")
```

```bash
# k6 thresholds treat the percentiles as a gate
http_req_duration: ["p(99)<300", "p(95)<200"]
```

```bash
# profiling a Python app for where time goes
py-spy record -o profile.svg --pid 1234
```

```typescript
// benchmark-ish in a test (rough, with a real load tool ideally)
const t = performance.now();
await fetch("/messages?channel=general");
const ms = performance.now() - t;   // assert ms < threshold
```

## Architecture Example

```mermaid
flowchart LR
    BENCH[Benchmark<br/>fixed load] --> PERC[Percentiles p50/p95/p99]
    PERC -->|compare to SLO| GATE{PASS / FAIL}
    PERC -->|slow| PROF[Profile: where does time go?]
    PROF --> FIX[Fix hot path: query / alloc / lock]
    FIX --> BENCH   # re-baseline, close the loop
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Tooling, stable env, bench harness. |
| Feedback | Medium–High | p95/p99 catches tail regressions. |
| Reliability | Medium | Numbers only meaningful on stable, representative env. |
| Coverage | Latency/throughput, not correctness | Complements, not replaces, other tests. |
| Complexity | Medium | Reproducible load + profiling. |

**Advantages:** gives a concrete "is it fast enough?" answer (SLO), catches regressions, targets optimization at the real cost via profiling, feeds capacity. **Disadvantages:** environment-sensitive (numbers vary across machines); a flaky benchmark is noise, not signal; measuring alone doesn't *find* the cause — you need profiling; meaningless if the load isn't representative.

## Common Mistakes

- **Reporting average only** — the median hides the tail; the p99 is what users feel, and what SLOs target.
- **Benchmarking on an unstable/unrepresentative env** — numbers that don't reproduce or transfer.
- **No SLO** — you measure, but "how fast is fast enough?" is undefined, so the number means nothing.
- **Optimizing the wrong thing** — "it's slow" without a profile; you guess and fix a non-bottleneck.
- **Forgetting warm-up** — cold cache vs warm cache benchmarks differ wildly; benchmark the representative (warm) state.
- **Not re-benchmarking on changes** — performance drifts silently without a regression baseline.

## When To Use

- **When you have a latency SLO** to meet (or want one) — gives the number to hold.
- **On significant changes** — refactors, new endpoints, query changes — to catch regressions.
- **Alongside [[Load Testing]]** for a full capacity + latency picture.

## When NOT To Use

- As a **substitute for [[Load Testing]]** — performance tests don't find the capacity bottleneck; you need both.
- On a **non-representative environment** and treating the result as production truth.
- When a **correctness suite is missing** — no point measuring fast-but-broken.

## Related Concepts

- [[Load Testing]]
- [[Capacity Estimation]]
- [[Observability]]

## Case Study

**The p99 that the average hid.** A chat app's `GET /history` reported "average 60ms" in a benchmark and everyone was happy. A p99 check against the SLO (p99 < 500ms) showed **p99 = 1.2s**. The tail was a real, common situation: an **N+1 query** — the endpoint fetched each author's profile per message — fine for a small history, catastrophic when a long channel history loaded many messages. The **profile** (py-spy) showed ~85% of time in the repeated author queries, and the fix — a single `IN` query batching all authors — took p99 from 1.2s to ~200ms. Lesson: **the percentile is the user experience, and the profile is the fix.** Average hid the bug; p99 surfaced it; profiling located it; re-benchmarking confirmed it. Performance testing is a loop — benchmark → profile → fix → re-benchmark — not a single measurement.

## Quiz

<details>
<summary>1. What are the core measurements of performance testing?</summary>
Latency (time per request), throughput (requests per second), and the latency distribution — especially the percentiles p50/p95/p99 that describe real user experience better than an average.
</details>

<details>
<summary>2. Why is p99 more meaningful than average latency?</summary>
The average hides the tail: a system that's 50ms for 90% of users but 600ms for 10% has a bad p99, and those slowest users feel it. p99 (and p95) directly represent what most users, and the unluckiest, actually experience.
</details>

<details>
<summary>3. What is profiling, and why does a benchmark alone not tell you what to fix?</summary>
Profiling (py-spy, cProfile, pprof) samples where runtime time and memory go. A benchmark only says "it's slow"; profiling pinpoints the real hot path (a query, an allocation, a lock, serialization) so you fix the cause, not guess.
</details>

<details>
<summary>4. How do you turn performance into a regression gate?</summary>
Run a reproducible baseline benchmark (fixed load, warm cache, stable env) on changes; compare p95/p99 to a stored baseline and to your SLO; fail the build if a percentile regresses.
</details>

<details>
<summary>5. How does performance testing relate to load testing?</summary>
Performance measures latency/throughput characteristics at a given load (the "how fast is each request?"); load testing asks whether it sustains a target load and finds the capacity bottleneck. They inform each other — you need latency to compute capacity.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app's `GET /history` shows an average latency of 45ms in staging, but real users on long, busy channels report lag and your SLO (p99 < 400ms) is not defensible. The suite has no benchmark or profile to prove it.
> - Design a **performance-test** plan: the benchmark (fixed, representative load), the SLO percentiles you'll measure, and how you'll make it a regression gate in CI.
> - Walk the **profiling loop**: how you'd find the real cost (hypothesize: an N+1 query on authors, or JSON serialization of large arrays, or a connection-pool lock) and fix the actual hot path.
> - Explain the difference between this and [[Load Testing]], and what the two together tell you about capacity.
>
> <details><summary>Reference approach</summary>
> Benchmark at a fixed, reproducible rate (e.g., 50 req/s of realistic GET /history on a channel with N=200 messages), on a stable env, warm-cached; record and gate on p99 < 200ms and p95 < 120ms as thresholds that fail CI. Profile with py-spy / cProfile on a large channel: look for the hot function — if repeated per-message DB calls, batch into one `IN`; if serialization, stream or use a faster encoder; if a pool lock, review connection reuse. Re-benchmark to confirm the p99 moved below the SLO; commit the benchmark as a regression gate. Relation to load: this benchmark gives latency-per-request to feed the capacity estimate (throughput = max under target p99 from load test). Load answers "how much can I sustain?", performance answers "how fast is the experience?" — together they tell you both the comfort and the ceiling.
</details>

---
> [!info] Next
> [[Security Testing]] · Back to [[Software Architecture Roadmap]]
