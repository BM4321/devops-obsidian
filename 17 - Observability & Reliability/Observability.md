---
title: "Observability"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Backend Architecture]]"
  - "[[Logging]]"
  - "[[Error Handling]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Metrics]]"
  - "[[Logging]]"
  - "[[Distributed Tracing]]"
  - "[[SLO SLA SLI]]"
  - "[[Alerts]]"
tags:
  - concept
  - observability
  - monitoring
  - sre
---

# Observability

## Definition
**Observability** is the ability to ask *arbitrary* questions about a system's internal state from its **external outputs** (logs, metrics, traces), without shipping new code. If you can answer a question only by adding instrumentation and redeploying, you do not yet have observability — you have debugging. The three pillars are **logs** (events), **metrics** (numbers), and **traces** (request journeys). Observability is the *property*; the pillars are the *mechanisms* that deliver it.

## Why It Exists
Distributed systems fail in ways you cannot predict. A single request to the chat app touches the API, the real-time gateway, Redis, PostgreSQL, possibly an object store and a queue. When it misbehaves, you cannot guess where the problem is — you must **follow the request** and **ask new questions** about whatever changed. Monitoring tells you "something is down." Observability tells you *why*, *where*, and *for whom*, even for failures no one anticipated. Without it, incident response becomes guess-and-deploy, and reliability becomes unverifiable luck.

## Mental Model
Think of a **black box with gauges and a flight recorder**:

- **Monitoring** = the dashboards on the wall: "CPU is 90%, error rate rising." It answers *known questions* ("is it healthy?") with predefined checks. If you didn't instrument it, you can't monitor it.
- **Observability** = the ability to open the box and reconstruct *why*: pull the logs, replay the trace, correlate the metrics. It answers *unknown* questions ("why did this specific user's message get lost?") using data you already collected.

Rule of thumb: **monitoring asks "is it up?" Observability asks "why is it doing that?"** You need both. Monitoring is a subset of observability.

```mermaid
flowchart TB
    subgraph System[Your service - black box to humans]
        L[Logs] --> P[Pillars]
        M[Metrics] --> P
        T[Traces] --> P
    end
    P -->|correlation IDs| Join[Correlated picture]
    Join --> A[Why is this request slow / failing?]
    Join --> B[Is it up? Is it getting worse?]
```

## How It Works
The three pillars each answer a different question, and are most powerful **joined by correlation**:

| Pillar | Represents | Answers | Best for | Strengths | Weakness |
|--------|-----------|---------|----------|-----------|----------|
| **Logs** | Discrete **events** ("request started", "token invalid") | *What happened?* | Debugging, auditing | Rich, human-readable | High volume, expensive, no aggregation built-in |
| **Metrics** | Aggregated **numbers** over time (count, rate, latency) | *Is it healthy? Is it getting worse?* | Alerting, dashboards, autoscaling | Cheap, compact, trendable | Loses per-request detail |
| **Traces** | **Path** of one request through services | *Where did it go? Where did it spend time?* | Finding latency/failure across services | Follows a single user request end-to-end | Sampling cost, needs instrumented deps |

- **Instrument the code** at boundaries: every inbound request, every outbound call, every error, every dependency.
- **Emit logs** as structured events (JSON) with fields: timestamp, level, service, trace ID, span ID, user, latency, result.
- **Emit metrics** as counters/gauges/histograms scraped by Prometheus.
- **Emit trace spans** with parent-child relationships; propagate the **trace ID** in headers.
- **Correlate** pillars by the shared **correlation ID** — the glue that reconstructs a request from log, metric, and trace.

## Correlation ID
A **correlation ID** (or trace ID) is a unique ID assigned at the entrypoint of a request and **propagated** through every downstream call (HTTP header, message metadata, DB comment). Every log line and span from that request carries it. This lets you:

- Reconstruct the full journey of *one* user action across services.
- Filter all logs for that request: "show me everything for `req-9f2a...`".
- Tie a slow metric to the specific trace that was slow, and to the logs that explain *why*.

```mermaid
flowchart LR
    U[User] -->|X-Request-ID: 9f2a| G[Gateway]
    G -->|trace 9f2a| A[API]
    A -->|same trace| DB[(DB)]
    A -->|same trace| R[(Redis)]
    subgraph Logs[Centralized log store]
        L1[log 9f2a gateway]
        L2[log 9f2a api]
        L3[log 9f2a db slow]
    end
    A -.-> Logs
```
Without correlation, logs from different services are isolated islands. With it, they form a single story.

## Example
A user reports a chat message "never delivered." With only monitoring you see nothing. With observability: pull the trace for that message's delivery, see the span where Redis write took 8s and timed out, find the correlated logs showing the Redis connection pool exhausted, and the metric showing cache saturation — all in minutes, without a code change. You learned a *new* fact (pool exhaustion) from data already collected.

## Code Example
Emitting an observable request in Python (FastAPI) with logging and a metric, carrying a correlation/trace ID:

```python
import logging, time, uuid
from fastapi import FastAPI
from prometheus_client import Counter, Histogram

REQUESTS = Counter("chat_requests_total", "Total requests", ["endpoint", "result"])
LATENCY = Histogram("chat_request_duration_seconds", "Request latency", ["endpoint"])

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("chat.api")

app = FastAPI()

@app.middleware("http")
async def observe(request, call_next):
    trace_id = request.headers.get("x-request-id") or str(uuid.uuid4())
    start = time.perf_counter()
    try:
        response = await call_next(request)
        REQUESTS.labels(request.url.path, "ok").inc()
        LATENCY.labels(request.url.path).observe(time.perf_counter() - start)
        log.info("request_ok", extra={"trace_id": trace_id, "path": request.url.path})
        return response
    except Exception:
        REQUESTS.labels(request.url.path, "error").inc()
        log.error("request_failed", extra={"trace_id": trace_id, "path": request.url.path})
        raise
```
Every log line carries `trace_id`; the counter and histogram give trends; the ID lets an operator pull *all* pillars for one request.

## Architecture Example
```mermaid
flowchart TB
    subgraph App[Chat backend]
        GW[Gateway]
        API[API service]
        WS[WebSocket gateway]
    end
    GW --> API
    API --> DB[(DB)]
    API --> Redis[(Redis)]
    Log[Structured logs with trace_id] --> Collect[Collector]
    Metrics[Prometheus exporters] --> Prom[Prometheus]
    Spans[Trace exporter] --> TraceB[Trace backend e.g. Jaeger]
    Collect --> Loki[(Loki / ELK)]
    Prom --> Grafana[Grafana dashboards]
    TraceB --> Grafana
    Loki --> Grafana
    Prom -.-> Alert[Alertmanager -> on-call]
```
Each pillar flows to its store; the trace ID and common labels connect them so an operator pivots between dashboard, log, and trace for a single request.

## Tradeoffs
| Criterion | Metrics | Logs | Traces |
|-----------|---------|------|--------|
| Storage cost | Lowest | Highest | Medium |
| Alerting | Excellent | Poor | Poor |
| Debugging depth | Low | High | High |
| Correlation power | Via labels | Via trace_id | Native |
| Cardinality risk | High (many labels) | Volume/cost | Sampling loss |

The real tradeoff is **cost vs completeness**: capturing everything is prohibitively expensive at scale, so you sample traces, aggregate metrics, and keep logs on a retention budget. You must decide where to spend.

## Common Mistakes
- **Treating monitoring as observability** — dashboards only cover the cases you predicted; they can't answer unknown questions. Add logs and traces.
- **No correlation ID** — each pillar is an island; you can't reconstruct a request. Always propagate a trace/request ID.
- **Everything-and-logging / whitebox over-instrumentation** — noise and cost drown signal. Log meaningful events, not every variable.
- **Logs as free-form strings** — grep-only unstructured logs defeat automation. Log structured fields.
- **Sampling traces after the fact** — sample at the head, consistently, or you lose correlated multi-service traces.
- **Zero retention budget** — logs and traces expire before you need them for a postmortem. Align retention with SLO and audit needs.

## When To Use
- **Distributed / microservice systems** — you cannot hold the whole system in your head; observability is your substitute for intuition.
- **Any service with a customer contract** (SLO) — you must be able to explain *why* a target was missed.
- **Systems with many dependencies** (DB, cache, queue, gateway) — each is a failure-correlation point.
- **Debugging production without reproducing** — observability is how you diagnose reality instead of staging.

## When NOT To Use
- **A trivially small single-purpose script** — full instrumentation is overkill; logs alone may suffice.
- **When you need real-time ultra-low-latency** — heavy tracing on every hot path costs too much; sample and measure.
- **Teams without the capacity to act on it** — collecting data no one reads is false confidence; observability must end in alerts and action.

## Related Concepts
- [[Logging]] — the event pillar, structured and centralized.
- [[Metrics]] — the numeric pillar; RED/USE methods.
- [[Distributed Tracing]] — the request-path pillar.
- [[SLO SLA SLI]] — how you define what "good" means, so you know what to observe.
- [[Alerts]] — turning observations into human or automated action.
- [[Incident Management]] — what observability feeds when things go wrong.

## Case Study
The chat app shipped with per-service dashboards but no logs-trace correlation. During an incident, a flood of errors appeared but nothing told the team *which* users or *which* code path. The fix: emit a **trace ID at the gateway**, propagate it through API, DB, Redis, and the real-time gateway, add **structured JSON logging** to every path with that ID, and build a single **Grafana dashboard** that links the error-rate metric to the underlying trace and its logs. The first postmortem answered *why* in minutes instead of a day. The lesson: each pillar alone is weak; **correlation** is what turns data into observability, and it must be designed in from the start.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between monitoring and observability, and what are the three pillars?" Then explain why correlation is what turns data into observability.

## Common Wrong Mental Models
- **Wrong:** "Monitoring and observability are the same thing."
  **Correct:** Monitoring asks 'is it up/healthy?' with predefined checks — it only catches what you thought to instrument. Observability lets you answer arbitrary (including unknown) questions from collected outputs without shipping new code. Monitoring is a subset of observability.
- **Wrong:** "One pillar is enough."
  **Correct:** Logs, metrics, and traces each answer a different question. Each alone is weak; **correlation** (a shared trace/correlation ID) is what turns data into observability.
- **Wrong:** "Observability is just dashboards."
  **Correct:** Dashboards are the display; observability is the ability to investigate *why* and for a *specific* request, not just see aggregates.
- **Wrong:** "Observability can be added at the end."
  **Correct:** Correlation must be designed in from the start — retrofitting trace IDs and structured logs is expensive and leaky.

## Scenarios

### Scenario 1: "A flood of errors but no idea which users or path"
**Situation:** Per-service dashboards, no logs-trace correlation.

**Reasoning:** No shared trace ID to link errors to users/code paths.

**What you'd do:** Emit a trace ID at the gateway, propagate it through every service, add structured JSON logging with that ID, and build a dashboard linking error rate to trace and logs. See the Case Study above.

### Scenario 2: "A service 'looks fine' but the user experience is bad"
**Situation:** No single service's metric looks wrong.

**Reasoning:** A cross-service bottleneck hides from per-service metrics.

**What you'd do:** Add distributed tracing across the whole flow to reveal it. See [[Distributed Tracing]].

### Scenario 3: "I can't answer 'why' after an incident"
**Situation:** Postmortem takes a day.

**Reasoning:** No correlation between metrics, logs, and traces.

**What you'd do:** Design correlation in from the start so the first postmortem answers why in minutes.

## Progressive Exercises
1. **Beginner:** Explain the difference between monitoring and observability.
2. **Intermediate:** Add a correlation ID and structured logs to a request path.
3. **Advanced:** Build a dashboard linking error rate to trace and logs.
4. **Engineering:** Design the observability for a chat app: trace ID propagation, structured logs, metrics, and correlation.

## Reasoning Quiz
<details>
<summary>1. What is the difference between monitoring and observability?</summary>
Monitoring asks 'is it up/healthy?' with predefined checks and thresholds — it only catches what you thought to instrument. Observability lets you answer arbitrary (including unknown) questions about internal state from collected outputs (logs, metrics, traces) without shipping new code. Monitoring is a subset of observability; observability adds the ability to investigate why and for a specific request.
</details>

<details>
<summary>2. What are the three pillars and which question does each answer?</summary>
Logs (discrete events — 'what happened?'), metrics (aggregated numbers over time — 'how healthy / is it getting worse?'), and traces (the end path of one request across services — 'where did it go and how long did each step take?'). They are strongest when correlated by a shared trace/correlation ID.
</details>

<details>
<summary>3. Why is correlation what turns data into observability?</summary>
Each pillar alone is weak. A shared trace/correlation ID links an error-rate metric to the underlying trace and its logs, letting you answer why for a specific request — that's what makes it observability, not just data.
</details>

<details>
<summary>4. Why must observability be designed in from the start?</summary>
Correlation (trace IDs, structured logs) is hard to retrofit. Adding it after the fact is expensive and leaky, and incidents before it exists are hard to diagnose.
</details>

## Quiz
<details>
<summary>1. What is the difference between monitoring and observability?</summary>
Monitoring asks "is it up / healthy?" with a predefined set of checks and thresholds — it only catches what you thought to instrument. Observability lets you answer arbitrary (including unknown) questions about internal state from collected outputs (logs, metrics, traces) without shipping new code. Monitoring is a subset of observability; observability adds the ability to investigate *why* and for a *specific* request.
</details>

<details>
<summary>2. What are the three pillars and which question does each answer?</summary>
Logs (discrete events — "what happened?"), metrics (aggregated numbers over time — "how healthy / is it getting worse?"), and traces (the end path of one request across services — "where did it go and how long did each step take?"). They are strongest when correlated by a shared trace/correlation ID.
</details>

<details>
<summary>3. Why is a correlation ID the "glue" of observability?</summary>
It is a single ID assigned at a request's entrypoint and propagated through every downstream service, attached to every log, metric label, and span for that request. It lets you reconstruct the full journey of one request across services, filter all its logs, and connect a slow metric to the exact trace and logs that explain it — turning three isolated pillars into one coherent picture.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A senior says "metrics alone are not observability." A colleague counters that dashboards have always worked for them. You must defend the claim with a concrete scenario from the chat app where metrics failed to explain a production problem, then sketch the smallest set of pillars + correlation that would have explained it.

<details>
<summary>Reference approach</summary>
Pick a scenario metrics *by definition* cannot answer: e.g. a single user's message that appears to be lost, or a 99th-percentile latency spike with steady averages. Dashboards show the average latency healthy and no red alert — but "average hides the 1%." Metrics can say "something is slow" but not *which user, which code path, which dependency*. With a **correlation ID**, you pull the trace for one affected message, see the DB span took 8s, and the correlated log shows a Redis pool-exhaustion exception. That is unknown question ("why this specific one?") answered only by observability, not by a predefined dashboard. The minimal instrumentation is: one trace ID propagated at the boundary, structured JSON logs carrying it, and a latency histogram + error counter. That combination explains in minutes what a dashboard of aggregates cannot.
</details>

---
> [!info] Next
> [[Logging]] · Back to [[Software Architecture Roadmap]]
