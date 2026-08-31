---
title: "Distributed Tracing"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Observability]]"
  - "[[Distributed Systems Fundamentals]]"
  - "[[Metrics]]"
  - "[[Backend Architecture]]"
related:
  - "[[Observability]]"
  - "[[Metrics]]"
  - "[[Logging]]"
  - "[[SLO SLA SLI]]"
  - "[[Alerts]]"
tags:
  - concept
  - tracing
  - observability
  - distributed
---

# Distributed Tracing

## Definition
**Distributed tracing** is the mechanism for **following a single request** as it travels across many services, functions, and queues, reconstructing its full path and the time spent at each step. It records **traces**, which are trees of **spans** (a span = one unit of work: "call the DB", "parse the payload", "wait on Redis"). The key enabling technique is **context propagation**: passing a **trace ID** and **parent span ID** through every hop so the pieces can be reassembled into the correct tree. Because tracing is expensive at scale, it relies on **sampling**.

## Why It Exists
In a distributed system, a single user action fans out across the API, gateway, Redis, PostgreSQL, a queue, and more. When it's slow or fails, metrics tell you *it is* slow and logs tell you *what happened here*, but neither tells you **where in the chain the time actually went**. Tracing reconstructs the full journey so you can see the DB call took 8s, the cache was skipped, and the queue stalled — and pinpoint the *actual* bottleneck instead of guessing. It is the pillar that answers "**where** did the time go, and across which services."

## Mental Model
Think of a **chain of packages with a single waybill number**:

- **Trace** = one shipment's complete route, from origin to destination.
- **Span** = one stop on that route (origin, each warehouse, each leg, final delivery), with arrival/departure times.
- **Trace ID** = the waybill number, stamped on every package so all stops are known to be the same shipment.
- **Parent/child** = "this stop happened because of the one before it" — a warehouse sends out sub-shipments (child spans) under the same waybill.
- **Sampling** = you don't track every shipment in full detail — only a representative sample, or you'd drown in paperwork.

The rule: **propagate the trace ID everywhere, or the story gets torn apart.**

## How It Works
```mermaid
flowchart LR
    U[User request] -->|trace_id T| GW[Gateway]
    GW -->|span T/1| API[API]
    API -->|span T/1.1| DB[(DB)]
    API -->|span T/1.2| Redis[(Redis)]
    API -->|span T/1.3| Q[(Queue)]
    GW & API -->|export spans| Collector[Trace collector]
    Collector --> Store[(Trace store e.g. Jaeger / Tempo)]
    Store --> UI[Trace explorer - waterfall]
```
- At the **entrypoint**, a root span is created and a **trace ID** assigned.
- Each **downstream call** (HTTP, RPC, queue, DB) creates a **child span**, capturing the parent ID, timestamp, duration, and metadata.
- The **trace ID and parent span ID** are carried in headers (`X-B3-TraceId`, `X-B3-SpanId`, `traceparent` W3C) and message metadata.
- Spans are **reported** to a collector as they complete (asynchronously, so tracing doesn't block the request).
- The store **reassembles** spans sharing a trace ID into a tree using the parent links.
- The UI renders a **waterfall**: the total request time, and each span's share, highlighting the slow path.

## Spans and context propagation
A span has: **name**, **trace ID**, **span ID**, **parent span ID**, **start/end**, **duration**, **attributes** (service, host, http.method, status), and optional **events** (logs within a span).

| Field | Purpose |
|-------|---------|
| trace_id | The whole shipment — identical across all spans of the request |
| span_id | This unit of work |
| parent_id | Links to the span that caused this one |
| service | Which service did this span |
| duration | Time this step took — the key value |

**Propagation**: headers/message fields carry `trace_id` and `parent_id`. If you drop propagation at any hop, the trace **splits** into orphan spans that can't be joined — a common bug.

## Sampling
Tracing every request is too expensive (all those spans, all that storage). Strategies:
- **Head-based**: decide at the entrypoint whether to trace; same decision applies to all child spans — simplest, gives coherent full traces.
- **Tail-based**: trace everything briefly, decide what to keep after seeing the outcome (keep slow/failed ones) — better signal, more complex.
- **Rate/dynamic**: percentage of traffic, or raise the rate when an SLO is at risk.

The tension: **full traces are expensive; sampled traces miss the rare case**. Sample enough to catch outliers (often keep slow traces even at low base rate).

## Example
A user's message takes 9s to post. A trace shows: gateway 2s, API 3s, **DB write 8s** (the culprit), Redis 1s. The API is fine; the database write is the bottleneck — a fact a per-service dashboard cannot show, because no *single* service looks slow on its own; only the *aggregate* reveals the DB is the shared bottleneck.

## Code Example
Python with OpenTelemetry: instrument the app and propagate context.

```python
from fastapi import FastAPI
from opentelemetry import trace, propagate
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer("chat.api")

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)  # auto-creates root span, propagates W3C

@app.get("/messages/{room_id}")
def get_messages(room_id: str):
    with tracer.start_as_current_span("messages.query"):
        # DB call inside this span
        rows = db.query(room_id)
    return {"messages": rows}
```
The trace ID is picked up from the `traceparent` header and propagated into DB/client calls automatically, so spans across API, DB, and Redis join into one tree.

## Architecture Example
```mermaid
flowchart TB
    subgraph Runtime[Instrumented runtimes]
        GW[Gateway - auto-instrumented]
        API[API - auto-instrumented]
        WS[WebSocket - manual spans]
    end
    GW --> Collector[OTel Collector]
    API --> Collector
    WS --> Collector
    Collector --> Tempo[(Tempo / Jaeger trace store)]
    Tempo --> Grafana[Grafana - waterfall view]
    Collector -. high error/low latency ->Sampling[Adaptive sampler]
```
A collector receives spans; the store indexes by trace ID; Grafana renders waterfalls and can pivot from a dashboard's slow p99 into the specific trace behind it.

## Tradeoffs
| Criterion | Trace everything | Sample |
|-----------|------------------|--------|
| Completeness | 100% | A fraction |
| Cost (storage/CPU) | High | Bounded |
| Rare-case capture | Yes | May miss |
| Correlation | Coherent trees | Full only for sampled |

The tradeoff is **completeness vs cost**, resolved by sampling and by keeping *slow/failed* traces preferentially.

## Common Mistakes
- **Not propagating the trace ID** at a hop — the trace splits and the back half is orphaned.
- **Auto-instrumentation without checking the collector works** — spans are lost silently if exporter misconfigured.
- **Tracing 100% at high volume** — cost explodes. Sample.
- **Saving only happy-path traces** — you want the failures; keep slow/error traces preferentially.
- **No attribute discipline** — too many span attributes inflate cardinality and storage.
- **Confusing a trace with a metric** — a trace tells you the *where/time* of one request; it is not an aggregate trend.

## When To Use
- **Multi-service / microservice request flows** — where no single service can explain latency.
- **Slow-path / tail-latency debugging** — percentiles show the *that*, traces the *where*.
- **Distributed error attribution** — which dependency failed.
- **Correlating with logs** — span/request ID joins logs to traces.

## When NOT To Use
- **Single-process monolith with no external hops** — a profiler or logs suffice; no distributed story to tell.
- **Tiny apps** — the instrumentation and collector overhead outweighs the benefit.
- **When the cost is unacceptable and sampling hides your failure** — if you need certainty per request, logs may be the cheaper certainty.

## Related Concepts
- [[Observability]] — tracing is one of the three pillars.
- [[Metrics]] — the aggregate trend complement.
- [[Logging]] — the event detail, joined to traces via the request ID.
- [[SLO SLA SLI]] — tracing explains *why* an SLO latency target is missed.
- [[Alerts]] — trace insights inform what to alert on.

## Case Study
The chat app had per-service RED dashboards but a "slow message send" complaint stumped the team — no single service's metric looked bad. Adding **OpenTelemetry** instrumentation with the **traceparent** header propagated through the gateway, API, Redis, and the real-time gateway, plus a **collector sampling 100% of error traces and 10% of success** revealed the truth: message *delivery* did **two sequential Redis round trips** and a **synchronous webhook**, neither of which showed up as a per-service latency anomaly. Removing the synchronous webhook and making delivery fire-and-forget cut p99 in half. The lesson: **a service that "looks fine" can hide a cross-service bottleneck that only a trace across the whole flow can reveal** — and preferential sampling of slow/error traces is what makes tracing affordable enough to keep.

## Explain It Yourself
> Without looking at the note, explain: "What is a trace, a span, and what does context propagation do?" Then explain why tracing is sampled and the difference between head-based and tail-based sampling.

## Common Wrong Mental Models
- **Wrong:** "Per-service metrics are enough to find a slow request."
  **Correct:** A cross-service bottleneck can hide when no single service's metric looks bad. Only a trace across the whole flow reveals it.
- **Wrong:** "A span is the same as a trace."
  **Correct:** A trace is the full record of one request across all services; a span is a single unit of work within it (a DB call, a queue send) with its own duration. Spans are reassembled into a tree via context propagation.
- **Wrong:** "Tracing every request is fine."
  **Correct:** It costs too much storage and CPU. Tracing is **sampled** — and preferential sampling of slow/error traces is what makes it affordable to keep.
- **Wrong:** "Context propagation is optional."
  **Correct:** Without it, spans are orphaned and can't be joined into a tree. The trace ID must be carried through every hop (HTTP headers, message metadata).

## Scenarios

### Scenario 1: "A 'slow message send' with no service looking bad"
**Situation:** Per-service RED dashboards look fine, but the user experience is slow.

**Reasoning:** A cross-service bottleneck (e.g., two sequential Redis round trips + a synchronous webhook) hides from per-service metrics.

**What you'd do:** Add OpenTelemetry tracing with context propagation across the whole flow. See the Case Study above.

### Scenario 2: "Tracing is too expensive"
**Situation:** Tracing every request costs too much.

**Reasoning:** Full tracing is unaffordable.

**What you'd do:** Sample — e.g., 100% of error traces and 10% of success. See the Quiz above.

### Scenario 3: "Spans are orphaned and can't be joined"
**Situation:** Traces are incomplete.

**Reasoning:** No context propagation — the trace ID isn't carried through every hop.

**What you'd do:** Propagate the traceparent header through the gateway, API, Redis, and real-time gateway.

## Progressive Exercises
1. **Beginner:** Explain trace vs span vs context propagation.
2. **Intermediate:** Add OpenTelemetry instrumentation and propagate the trace ID through a request path.
3. **Advanced:** Set up preferential sampling (100% errors, 10% success).
4. **Engineering:** Design the tracing for a chat app: context propagation, sampling, and a collector.

## Reasoning Quiz
<details>
<summary>1. What is a trace, a span, and what does context propagation do?</summary>
A trace is the full record of one request across all services. A span is a single unit of work within that trace (a DB call, a queue send) with its own duration. Context propagation carries the trace ID and parent span ID through every hop (HTTP headers, message metadata) so spans from different services can be reassembled into the correct parent-child tree. Without it, spans are orphaned and can't be joined.
</details>

<details>
<summary>2. Why is tracing sampled, and what are head-based vs tail-based sampling?</summary>
Tracing every request costs too much storage and CPU. Head-based sampling decides at the entrypoint whether to trace, keeping full coherent trees for the sampled set. Tail-based sampling records everything then discards after the outcome, keeping e.g. slow/error traces — better coverage of outliers but more expensive and complex. You trade completeness against cost; keeping the rare/expensive traces preferentially is often the best value.
</details>

<details>
<summary>3. Why can a service 'look fine' yet hide a bottleneck?</summary>
A cross-service bottleneck (e.g., two sequential Redis round trips + a synchronous webhook) doesn't show up as a per-service latency anomaly. Only a trace across the whole flow reveals it.
</details>

<details>
<summary>4. Why is context propagation essential?</summary>
Without it, spans are orphaned and can't be joined into a tree. The trace ID must be carried through every hop so spans from different services reassemble correctly.
</details>

## Quiz
<details>
<summary>1. What is a trace, a span, and what does context propagation do?</summary>
A trace is the full record of one request across all services. A span is a single unit of work within that trace (a DB call, a queue send) with its own duration. Context propagation carries the trace ID and parent span ID through every hop (HTTP headers, message metadata) so that spans reported from different services can be reassembled into the correct parent-child tree. Without it, spans are orphaned and can't be joined.
</details>

<details>
<summary>2. Why is tracing sampled, and what are head-based vs tail-based sampling?</summary>
Tracing every request costs too much storage and CPU. Head-based sampling decides at the entrypoint whether to trace, keeping full coherent trees for the sampled set. Tail-based sampling records everything then discards after the outcome, keeping e.g. slow/error traces — better coverage of outliers but more expensive and complex. You trade completeness against cost; keeping the rare/expensive traces preferentially is often the best value.
</details>

<details>
<summary>3. How is tracing different from metrics, and when is it the right tool?</summary>
Metrics are aggregate trends (rates, percentiles) — they say "it is slow," not "where." Tracing reconstructs one request's path and the time at each step, answering "where did the time go across services." It's the right tool when a request spans services and you must find the *actual* bottleneck, or when the failure doesn't show up in any single service's metric. Logs give event detail for one request; traces give the whole journey.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat message delivery is intermittent: about 0.5% of messages take 30+ seconds or never deliver, and only in bursts correlated with peer message volume. Metrics look fine on average. Design a tracing + sampling strategy that will catch these rare events, pinpoint the offending service, and explain how you'd join the trace to logs and metrics to root-cause it.

<details>
<summary>Reference approach</summary>
The 0.5% rare event with normal averages is exactly the case aggregates hide. A senior design:
1. **Full context propagation** of the trace ID through gateway, API, Redis, queue, and real-time gateway (a dropped propagation would orphan exactly these rare cases).
2. **Tail-based / error-and-slow preferential sampling**: keep 100% of traces flagged slow (>5s) or error, ~1% of the rest — so the rare expensive path is always captured even though the ordinary path is cheap. Do this in the OTel Collector, not per-service.
3. **Correlate with logs**: each retained trace carries its trace ID, so join the trace's slow span to the service's structured logs (Redis pool exhaustion, queue retry, backpressure) for that ID.
4. **Add high-cardinality-aware span attributes** (message_id, room_id, peer_events) so you can group "which rooms/types" correlate with the slow ones.
5. **Diagnose the burst**: because it clusters with peer events, compare a slow trace vs a fast trace for the same room; the difference reveals whether the queue depth, the Redis write under fanout, or the gateway flush is the shared cost. The senior move: rare failures require **targeted sampling of the tail**, full propagation, and **joining trace-to-log** — averages and 100%-or-0% sampling will miss exactly this incident.
</details>

---
> [!info] Next
> [[Health Checks]] · Back to [[Software Architecture Roadmap]]
