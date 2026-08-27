---
title: "Logging"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Backend Architecture]]"
  - "[[Observability]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Observability]]"
  - "[[Metrics]]"
  - "[[Distributed Tracing]]"
  - "[[Error Handling]]"
  - "[[Alerts]]"
tags:
  - concept
  - logging
  - observability
  - sre
---

# Logging

## Definition
**Logging** is recording **discrete events** about a running system — what happened, when, with what inputs and outcomes. In production, the concern shifts from "write a log line in your app" (covered in [[Logging]] backend basics) to **production log engineering**: structured records, centralized aggregation, queryability, retention, and correlation. This note is the *operations-grade* view: how logs become a searchable, auditable, reliable record of the whole fleet, not just console output on one server.

## Why It Exists
A single instance's log file on disk is useless in a distributed system: requests hop across many services, errors happen at scale, and you cannot SSH into 50 boxes to grep. You need to **aggregate** logs from every service into one store, **structure** them so machines can parse and filter them, and **retain** them long enough to debug, audit, and reconstruct incidents. Logs are the richest pillar — they contain the *details* metrics throw away and traces sample out. Without production-grade logging, debugging is archaeology on a dying server.

## Mental Model
Think of **aircraft flight recorders collected at a central air-traffic center**:

- **Structured** = every record is a fixed form (fields, not prose) so the center can sort, filter, and search millions of records.
- **Centralized** = all flight data lands in one place regardless of which plane (service) it came from.
- **Correlated** = each record carries a flight/trace ID so you can reassemble a single journey.
- **Retention** = you keep records long enough to investigate a crash *after* it happens.
- **Leveled** = you record more detail during the busy or risky phases, less during routine cruise.

The rule: **log events (fields) that can be queried, not prose that can only be read.**

## How It Works
```mermaid
flowchart LR
    S1[Service A] -->|structured JSON| Agent[Log agent / sidecar]
    S2[Service B] -->|structured JSON| Agent
    S3[Service C] -->|structured JSON| Agent
    Agent -->|stream| Collector[Central collector / Kafka]
    Collector --> Store[(Log store: Loki / ELK / ClickHouse)]
    Store --> Q[Query: by trace_id, level, service, time]
    Q --> Dash[Dashboards / alerting]
```
- **Structure** at the source: emit JSON with reserved fields (`timestamp`, `level`, `logger`, `trace_id`, `service`, `message`, plus domain fields). Never free-form strings with embedded variables — embed them as fields.
- **Ship** with a lightweight agent/sidecar that tails stdout/stderr and streams to a collector; do **not** rely on the app to write the central store directly (app becomes I/O and failure point).
- **Aggregate** behind a buffer (Kafka) to absorb spikes and avoid losing logs when the store blips.
- **Query** in the store by time range, service, level, trace_id, arbitrary fields.
- **Retain** on a policy: hot tier (days), warm tier (weeks), archive (months/years), delete or archive to object storage.

## Structured vs unstructured
| Criterion | Unstructured ("grep") | Structured (JSON fields) |
|-----------|----------------------|--------------------------|
| Querying | Text search only | Filter/aggregate by field |
| Automation | Regex hacks | Native |
| Correlation | Manual | Via trace_id field |
| Cost | Similar | Slightly more bytes |
| Debugging | Human reading | Machine + human |

**Always structured.** Unstructured logs are the single most common logging antipattern.

## Log levels and what they mean
| Level | Use when | Typically |
|-------|----------|-----------|
| DEBUG | Diagnosing; high volume | Off in prod |
| INFO | Normal lifecycle, meaningful events | On |
| WARN | Recoverable but unusual | On, alertable if sustained |
| ERROR | Failed request / unhandled path | On, alertable |
| FATAL/CRIT | Process can't continue | On, pages |

**Design for levels**: so you can dial verbosity down (quiet) and up (debug) by config, without redeploy.

## Retention
Retention is a **budget** (cost) vs **need** (postmortems, audits, SLO). Common tiers:
- **Hot** (last 24–72h): fast queries, dashboards, live debugging.
- **Warm** (weeks): incidents and trend queries.
- **Cold** (months–years): audit, compliance, deep postmortem; stored cheaply (object storage) and queryable on demand.

Retention must **at least exceed** the window of any SLO/audit you must prove. Set it, size the storage, and enforce it automatically (it's the top log-cost killer).

## Example
The chat app's real-time gateway and API both log every request as a structured event. When a user's message "disappears," the operator queries the store for `trace_id="9f2a..."` and sees the API's log record `level=ERROR, message="redis write failed", error=pool_exhausted, db=redis` alongside the gateway's `level=INFO, message=delivered_to_gateway`. Two records, one trace, a completed story.

## Code Example
Python structured logging emitted as JSON, carrying a trace ID:

```python
import json, logging

class JSONFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "timestamp": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        for key, val in getattr(record, "fields", {}).items():
            payload[key] = val
        return json.dumps(payload)

logger = logging.getLogger("chat.api")
logger.setLevel(logging.INFO)
h = logging.StreamHandler()
h.setFormatter(JSONFormatter())
logger.addHandler(h)

def handle_message(msg, trace_id):
    logger.info("message_received", extra={"fields": {
        "trace_id": trace_id, "user_id": msg.user_id, "room_id": msg.room_id}})
    # ... processing ...
    logger.info("message_sent", extra={"fields": {
        "trace_id": trace_id, "latency_ms": 12}})
```
Every record is a parseable object with `trace_id` so the central store can filter the entire request in one query.

## Architecture Example
```mermaid
flowchart TB
    subgraph Fleet[Microservices]
        GW[Gateway]
        API[API]
        WS[WebSocket gateway]
    end
    GW -->|stdout| Ag1[Agent]
    API -->|stdout| Ag2[Agent]
    WS -->|stdout| Ag3[Agent]
    Ag1 & Ag2 & Ag3 --> Buf[Log buffer / Kafka]
    Buf --> Loki[(Loki / ELK)]
    Loki --> Grafana[Grafana]
    Loki --> Alert[Alerting on error rate]
    Loki -. archive .-> S3[(Object storage - cold tier)]
```
Agents on every node ship structured logs; a buffer absorbs load; the store indexes; cold data rolls to object storage for long retention.

## Tradeoffs
| Criterion | Structured+centralized | Naive console logs |
|-----------|------------------------|--------------------|
| Debugging speed | High (field query) | Low (grep host) |
| Correlating across services | Yes (trace_id) | No |
| Cost | Storage+query cost | Cheap but useless |
| Latency to query | Seconds | Instant only on host |
| Complexity | Buffer/agent/retention | Minimal |

The tension is **volume vs cost**: logs are the most expensive pillar to keep. Sample, prioritize levels, set retention — log *value*, not everything.

## Common Mistakes
- **Logging free-form strings** with variables embedded (`f"user {id} failed"`) — unsearchable, uncorrelatable. Log fields.
- **Logging inside hot loops / per-connection** at INFO — noise and cost. Use counters for high-frequency events, logs for meaningful ones.
- **Storing logs on the instance disk only** — lost on restart, unscalable, unqueryable fleet-wide. Centralize.
- **App writing directly to the log store** — couples app to infra; a store outage blocks the app. Use an agent/buffer.
- **No trace_id / correlation** — logs from each service are unrelated islands.
- **No retention policy** — storage grows unbounded, cost explodes, or logs expire too early.
- **Logging secrets, PII, full payloads** — a security and compliance liability.

## When To Use
- **Every production service** — logs are the baseline of observability; you almost always need them.
- **Audit and compliance** — immutable, retained records of who did what.
- **Debugging / postmortem reconstruction** — the primary forensic source.
- **Sustained error detection** — alert on *rate* of ERROR/WARN logs, not single events.

## When NOT To Use
- **For high-cardinality numeric trends** — use [[Metrics]], not logs; logs can't be aggregated cheaply.
- **For latency analysis across services** — use [[Distributed Tracing]]; traces are purpose-built for that.
- **When an event is better expressed as a counter** (every request) — don't log it; increment a metric.

## Related Concepts
- [[Observability]] — logging is one of the three pillars.
- [[Metrics]] — the numeric complement; logs can't trend cheaply.
- [[Distributed Tracing]] — uses trace_id to join with logs.
- [[Error Handling]] — where the ERROR log lines come from.
- [[Alerts]] — sustained-error logs can feed alerting.
- [[SLO SLA SLI]] — logs prove why an SLI missed.

## Case Study
The chat app originally wrote free-form text to each container's stdout and never shipped it anywhere. During the first production incident, no one could see past their own host, and the team resorted to `kubectl logs` on every pod. The fix: switch to **structured JSON** logs with `trace_id`, add a **log agent** (sidecar) on each pod, buffer through a queue, and land them in **Loki** with a **7-day hot / 90-day cold (object storage)** retention. Now an operator queries `{trace_id="9f2a..."}` and sees the full request across services in seconds, and a Grafana panel alerts on a sustained ERROR rate. The lesson: **logs are only as good as their structure, centralization, and retention** — three properties you must design, not happen upon.

## Quiz
<details>
<summary>1. Why is structured logging preferred over free-form text logging?</summary>
Structured logs are records with fields (timestamp, level, service, trace_id, domain fields) that a central store can index, filter, and aggregate deterministically. Free-form text can only be grepped with regex, cannot be correlated by trace_id, and cannot drive automated alerting/aggregation. Structured logs turn logging from archaeology into database query.
</details>

<details>
<summary>2. How do logs relate to the other observability pillars, and how do you join them?</summary>
Logs (events) complement metrics (numbers) and traces (request paths). You join them with a shared **correlation/trace ID**: each log carries it, and the trace/span ID links to the trace, letting you pivot from a log line to a trace and back. Metrics are kept separate because they're cheap numeric trends, not events.
</details>

<details>
<summary>3. How do you decide what to log, and why is retention policy important?</summary>
Log meaningful events (request boundaries, errors, dependency calls, side effects) with levels — DEBUG/INFO/WARN/ERROR — and avoid logging in hot loops or per-request noise. Retention is a cost/need budget: keep hot data for fast queries, warm for weeks, cold for audit/postmortem, and align it with your SLO and audit obligations. It must exceed what a postmortem or audit needs, and it must be enforced automatically.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your log store is costing 40% of your infra budget, and engineers complain that the signal is drowned in noise. Propose a concrete logging strategy (levels, fields, sampling, retention, and where metrics/traces absorb the load) that preserves debuggability while cutting cost. Justify each choice.

<details>
<summary>Reference approach</summary>
A senior answer recognizes logging is a *budget* where you spend on value:
1. **Reduce volume at source** — strip low-value INFO from hot loops; drop to DEBUG and keep DEBUG off in prod (or sampled). Every request needs a counter (metric) not a log.
2. **Structure strictly** — fields not prose; a whitelist of high-value fields (trace_id, service, error, latency) so the store indexes less and compresses better.
3. **Tiered retention** — hot 24–72h, warm 1–4 weeks, cold to object storage for postmortem/audit. Delete data you never query (and cost savings).
4. **Level routing** — ship ERROR always; WARN/INFO throttled by rate; DEBUG only on-demand (dynamic verbosity).
5. **Sample the rest** — high-volume INFO logged at a fraction (e.g. 1%).
6. **Offload numeric** — any trend that is a number belongs in [[Metrics]], which is far cheaper than logs.
7. **Compress & archive** — cold tier uses object storage; querying cold is rare.
8. **Alert only on sustained rates**, not single lines. The senior move: define the **value per byte** — you keep only logs that answer a question, and you make metrics and traces absorb what they're cheap at.
</details>

---
> [!info] Next
> [[Metrics]] · Back to [[Software Architecture Roadmap]]
