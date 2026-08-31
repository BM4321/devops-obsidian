---
title: "Metrics"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Observability]]"
  - "[[Backend Architecture]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Observability]]"
  - "[[Logging]]"
  - "[[Distributed Tracing]]"
  - "[[SLO SLA SLI]]"
  - "[[Alerts]]"
  - "[[Autoscaling]]"
tags:
  - concept
  - metrics
  - observability
  - prometheus
  - monitoring
---

# Metrics

## Definition
**Metrics** are **numerical measurements** of a system sampled over time — counts, rates, and distributions. Unlike logs (events) and traces (paths), metrics are **aggregated**: compact, cheap, and ideal for trends, dashboards, alerting, and autoscaling. The classic tooling is **Prometheus** (scrape + query language) with **Grafana** (dashboards). The two canonical instrumentation frameworks are **RED** (for user-facing services: Rate, Errors, Duration) and **USE** (for resources: Utilization, Saturation, Errors).

## Why It Exists
Metrics answer the questions you can't ask logs or traces cheaply: *Is the system healthy? Is it getting worse? Is my error budget being burned?* They are the **pulse** of a fleet — aggregated numbers you can trend, threshold, and alert on. Because they're compact (an aggregated number, not a log per request), you can afford to keep them for long periods and drive **autoscaling**, **capacity planning**, and **SLOs** from them. Without metrics, you fly blind to trends and can't detect a slowly degrading system until it's catastrophic.

## Mental Model
Think of a **car dashboard plus a tachometer graph**:

- A **counter** = an odometer — always goes up; you measure its *rate* (per second), never its value.
- A **gauge** = a speedometer — a current value that goes up and down.
- A **histogram** = a speed camera — captures the *distribution* of speeds so you can see p50, p95, p99, not just "average."
- A **dashboard** = the instrument panel — but the senior insight is you read the *trends and distributions*, not just the current needle.

The rule: **alert and decide on rates and percentiles (distribution), not raw instantaneous values and not averages.**

## How It Works
```mermaid
flowchart LR
    App[Your service] -->|export /metrics| Scraper[Prometheus pull]
    Scraper --> TS[(TSDB - time series)]
    TS --> Q[PromQL queries]
    Q --> Dash[Grafana dashboards]
    Q --> Alert[Alertmanager -> on-call]
    Q --> HPA[Autoscaling decisions]
```
- The app **exposes** metrics on an HTTP endpoint (`/metrics`) as text.
- **Prometheus** **pulls** (scrapes) that endpoint on an interval (e.g. 15–30s).
- Each metric is a **time series** identified by its **name** and **labels** (`{method="POST", path="/messages", status="500"}`).
- PromQL lets you compute **rates** (`rate(counter[5m])`), **percentiles** (`histogram_quantile(0.95, ...)`), and **aggregations** (`sum by (path)`).
- Dashboards (**Grafana**) and alerting rules consume the queries.

## Metric types
| Type | Meaning | Example | Typical use |
|------|---------|---------|-------------|
| **Counter** | Monotonic, only increases | requests served, errors, bytes | Compute *rate* over time |
| **Gauge** | Current value, up/down | queue depth, CPU, connected clients | Instantaneous snapshots |
| **Histogram** | Distribution of values (buckets) | latency, request size | Percentiles p50/p95/p99 |
| **Summary** | Client-side percentiles | latency | When you can't post-compute |

## RED method (user-facing services)
Watch the three numbers that describe every request:
- **Rate** — requests per second (`sum(rate(...[5m]))`).
- **Errors** — fraction/rate of failing requests (status >= 500, or a service-defined failure).
- **Duration** — latency distribution, especially **p95/p99** (`histogram_quantile`).

RED answers: "is the service fast, correct, and handling load?" for the *user experience*.

## USE method (resources / infra)
One metric per resource, three questions:
- **Utilization** — % of capacity in use (CPU, memory, connections).
- **Saturation** — how overloaded / how long the queue (not "how much used" but "how much it's waiting").
- **Errors** — device-level errors (retries, timeouts, refused).

USE answers: "is the *infrastructure* healthy and what is saturating?" (CPU busy, memory full, connection pool exhausted).

## Example
The chat API: a histogram of `chat_request_duration_seconds{method, path}` and a counter of `chat_requests_total{method, path, status}`. A Grafana panel shows `histogram_quantile(0.99, rate(chat_request_duration_seconds_bucket[5m]))` — the 99th percentile latency. When p99 spikes, that's the signal the p50 hiding nothing but the 1% tail is degrading — exactly what the SLO cares about.

## Code Example
Prometheus instrumentation in Python (FastAPI):

```python
from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
from fastapi import FastAPI, Response

REQUESTS = Counter(
    "chat_requests_total",
    "Total requests",
    ["method", "path", "status"],
)
DURATION = Histogram(
    "chat_request_duration_seconds",
    "Request latency",
    ["method", "path"],
    buckets=[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5],
)
app = FastAPI()

@app.middleware("http")
async def observe(request: Request, call_next):
    start = perf_counter()
    response = await call_next(request)
    DURATION.labels(request.method, request.url.path).observe(perf_counter() - start)
    REQUESTS.labels(request.method, request.url.path, response.status_code).inc()
    return response

@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type=CONTENTRY_LATEST)
```
PromQL to see p99 latency per path:
```promql
histogram_quantile(0.99,
  sum by (le) (rate(chat_request_duration_seconds_bucket[5m])))
```

## Architecture Example
```mermaid
flowchart TB
    subgraph Services[Instrumented apps]
        GW[Gateway /metrics]
        API[API /metrics]
        WS[WebSocket /metrics]
    end
    GW -->|scrape 30s| Prom
    API -->|scrape| Prom
    WS -->|scrape| Prom
    Prom[(Prometheus TSDB)]
    Prom --> Grafana[Grafana]
    Prom --> Rules[Alert rules]
    Rules --> AM[Alertmanager]
    AM --> OnCall[On-call / Slack]
    Grafana --> SLOBoard[SLI / error-budget board]
```
Prometheus scrapes each service; Grafana visualizes; rules drive alerting; the SLO board shows error-budget burn.

## Tradeoffs
| Criterion | Metrics | Logs/Traces |
|-----------|---------|-------------|
| Storage cost | Lowest | Higher |
| Alerting | Excellent | Poor |
| Detail per request | None (aggregated) | Rich |
| Retention | Long | Short/costly |
| Trend/capacity | Excellent | Poor |

Metrics **lose per-request detail by design** — that's the trade for being cheap and scalable. Use them for "is it getting worse", logs/traces for "why, exactly."

## Common Mistakes
- **Alerting on raw counter values** — you want `rate()`, not the ever-increasing total.
- **Alerting on averages** — the average hides the 1% tail; use **p99/percentiles**.
- **No histogram** — without one you can't know p99; only the mean, which lies.
- **Too many label values (high cardinality)** — each unique label set is a new time series; `user_id` as a label explodes storage. Keep label cardinality bounded.
- **Wrong RED vs USE** — alerting on CPU (USE) for a user-facing SLO; use RED for user impact.
- **Dashboards without thresholds/context** — a wall of greens is not observability; tie numbers to SLO targets.

## When To Use
- **Everything that trends and alerts** — RED for any service users touch, USE for any infrastructure.
- **Autoscaling input** — CPU, request rate, queue depth (see [[Autoscaling]]).
- **SLO/error-budget tracking** — a board that shows burn over the window.
- **Capacity planning** — historic trends to predict the next size.

## When NOT To Use
- **Investigating one specific request** — that's [[Logging]] and [[Distributed Tracing]], not metrics.
- **Getting the full per-request picture** — metrics are aggregates; you cannot see individual requests.

## Related Concepts
- [[Observability]] — metrics are one of three pillars.
- [[Logging]] — the event-level complement.
- [[Distributed Tracing]] — per-request path; metrics are its aggregate.
- [[SLO SLA SLI]] — metrics measure the SLI that defines the SLO.
- [[Alerts]] — metric thresholds drive paging.
- [[Autoscaling]] — metrics drive scale decisions.

## Case Study
The chat app monitored only CPU and memory (USE) and missed a real user outage: p99 latency climbed to 4s while averages looked fine, so no alert fired. The fix: add **RED** metrics — `chat_requests_total` counter and a `chat_request_duration_seconds` **histogram** — and a Grafana panel showing **p99**, plus an alert on p99 > 400ms for 5 minutes. The next degradation fired the alert minutes before users noticed, and the error-budget dashboard showed burn, so the team could respond proactively. The lesson: **the right metrics (RED for users, with percentiles) are what turn telemetry into a usable early-warning system** — and raw averages hide the failures that matter.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between a counter, a gauge, and a histogram?" Then explain the RED and USE methods and when to use each.

## Common Wrong Mental Models
- **Wrong:** "Averages are enough to detect problems."
  **Correct:** Averages hide the tail. p99 latency can climb to 4s while averages look fine — you need **percentiles** (from a histogram) to reveal the failures that matter.
- **Wrong:** "CPU and memory monitoring is enough."
  **Correct:** That's USE (infrastructure health). It misses user-facing problems — you also need **RED** metrics (rate, errors, duration) to know if the user is being served.
- **Wrong:** "A counter and a gauge are interchangeable."
  **Correct:** A counter only increases (read via its rate); a gauge is a current value that can go up and down. Choose by whether the number is a running total or a snapshot.
- **Wrong:** "More metrics is always better."
  **Correct:** The right metrics (RED for users, USE for infrastructure, with percentiles) are what turn telemetry into a usable early-warning system. Raw averages hide the failures that matter.

## Scenarios

### Scenario 1: "A real user outage with no alert"
**Situation:** p99 latency climbed to 4s but averages looked fine, so no alert fired.

**Reasoning:** Only CPU/memory (USE) monitored; no RED metrics or percentiles.

**What you'd do:** Add RED metrics (requests counter, duration histogram) and alert on p99. See the Case Study above.

### Scenario 2: "I need to know if the user is being served"
**Situation:** User-facing service health.

**Reasoning:** RED measures the user experience.

**What you'd do:** Track rate, errors, and duration percentiles for user-facing endpoints.

### Scenario 3: "I need to know if infrastructure is healthy"
**Situation:** Resource bottleneck.

**Reasoning:** USE measures resource health.

**What you'd do:** Track utilization, saturation, and errors per resource (CPU, memory).

## Progressive Exercises
1. **Beginner:** Explain counter vs gauge vs histogram.
2. **Intermediate:** Add RED metrics (counter + histogram) and a p99 panel.
3. **Advanced:** Add an alert on p99 and an error-budget dashboard.
4. **Engineering:** Design the metrics for a chat app: RED for user endpoints, USE for infrastructure, with percentiles.

## Reasoning Quiz
<details>
<summary>1. What is the difference between a counter, a gauge, and a histogram?</summary>
A counter only increases and is read via its rate (requests served, errors). A gauge is a current value that can go up and down (CPU, queue depth). A histogram records the distribution of values into buckets so you can compute percentiles (p95, p99) that reveal the tail latency averages hide.
</details>

<details>
<summary>2. What are the RED and USE methods, and when do you use each?</summary>
RED: Rate, Errors, Duration — for user-facing services, measures the user experience (requests/sec, error fraction, latency percentiles). USE: Utilization, Saturation, Errors — for each system resource (CPU, memory), measures how much is used, how overloaded/queued it is, and device errors. Use RED for user-facing endpoints, USE for infrastructure/components.
</details>

<details>
<summary>3. Why are averages dangerous for monitoring?</summary>
Averages hide the tail. p99 can climb to 4s while averages look fine, so no alert fires. Percentiles (from a histogram) reveal the failures that matter.
</details>

<details>
<summary>4. Why is 'more metrics' not the goal?</summary>
The right metrics (RED for users, USE for infrastructure, with percentiles) are what turn telemetry into a usable early-warning system. Raw averages hide the failures that matter.
</details>

## Quiz
<details>
<summary>1. What is the difference between a counter, a gauge, and a histogram?</summary>
A counter only increases and is read via its rate (requests served, errors). A gauge is a current value that can go up and down (CPU, queue depth). A histogram records the distribution of values into buckets so you can compute percentiles (p95, p99) that reveal the tail latency averages hide. Which type you choose depends on whether the number is a running total, a snapshot, or a distribution you need to query.
</details>

<details>
<summary>2. What are the RED and USE methods, and when do you use each?</summary>
RED: Rate, Errors, Duration — for user-facing services, measures the user experience (requests/sec, error fraction, latency percentiles). USE: Utilization, Saturation, Errors — for each system resource (CPU, memory), measures how much is used, how overloaded/queued it is, and device errors. RED tells you if the user is being served; USE tells you if the infrastructure is healthy and what is the bottleneck. Use RED for user-facing endpoints, USE for infrastructure/components.
</details>

<details>
<summary>3. Why is it dangerous to alert on an average or a raw counter value?</summary>
The average hides the long tail: 99% of requests at 50ms with 1% at 10s yields an "average" of ~150ms that looks fine — exactly the user experience that's broken. Alert on **percentiles** (p99) which expose the bad tail. A raw counter only increases forever; you must compute the **rate** (`rate(counter[5m])`) to see change, and thresholds on rates not totals. The metric must match the question ("is it slow?" → p99; "is it failing?" → error rate) not a number that's convenient to plot.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You must build a Grafana dashboard + alerts so an on-call engineer can diagnose the chat app within 5 minutes, and the team can see if it's burning its SLO. Design the minimal set of metrics (types, labels, cardinality), the dashboards (RED + USE + SLO burn), and the alerts that fire on budget burn. Justify label choices to avoid cardinality blowup.

<details>
<summary>Reference approach</summary>
A senior answer focuses on *bounded cardinality* and *actionability*:
1. **RED on the API/gateway**: counter `chat_requests_total{method,path,status_class}`, histogram `chat_request_duration_seconds{method,path}`. Labels limited to method, path (bounded set of endpoints), and status class (2xx/4xx/5xx) — never `user_id` or arbitrary values (cardinality blowup). path can still be many; bucket it or keep it to ~a few dozen.
2. **USE on infra**: `cpu_util`, `memory_used`, `connection_saturation`, `queue_depth`, with host/instance label.
3. **SLO board**: compute error rate = `sum(rate(status_class="5xx"))/sum(rate(total))`, and a **burn-rate panel** showing how fast the error budget is consumed this window.
4. **Dashboards**: one RED panel per service (rate, error %, p50/p95/p99), one USE infra panel, one SLO/error-budget panel. All charts annotated with SLO threshold lines.
5. **Alerts**: page on **error-budget burn** (burn rate crossing a threshold for the window) — not on every CPU blip; ticket on sustained p99 > SLO or USE saturation. The senior point: dashboards are for diagnosis, **the SLO error budget decides whether a human gets paged**, and cardinality is controlled by choosing a bounded, low-cardinality label set.
</details>

---
> [!info] Next
> [[Distributed Tracing]] · Back to [[Software Architecture Roadmap]]
