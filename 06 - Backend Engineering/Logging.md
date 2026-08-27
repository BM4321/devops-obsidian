---
title: "Logging"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Error Handling]]"
  - "[[Request Lifecycle]]"
related:
  - "[[Observability]]"
  - "[[Error Handling]]"
tags:
  - concept
  - observability
---

# Logging

## Definition
The practice of recording structured, timestamped events about what a system did — so operators can debug, audit, and understand behavior in production. Good logging is **structured** (machine-parseable), **leveled**, and **correlated** across services.

## Why It Exists
You cannot debug what you cannot see. When a request fails in production, the log is the only record of what happened. Without structured, correlated logs, you're guessing. Logging is the foundation of [[Observability]] — the ability to understand a system's internal state from its outputs.

## Mental Model
Logging is a **flight recorder**. It doesn't prevent problems; it records enough detail to reconstruct what happened after the fact. Each log line is a timestamped fact. A **correlation ID** is the flight number that ties all the events of one request together across services.

## How It Works

### What to log
- Request method, path, status, duration.
- User/actor ID (for audit).
- Correlation ID.
- Errors with stack traces (server-side).
- Key business events (message sent, user joined).

### Structured logging (JSON)
- Log as **key-value pairs** (JSON), not free-form strings. This lets tools (ELK, Loki, Datadog) filter and aggregate.
- `{"level":"error","ts":...,"correlation_id":"abc","path":"/messages","status":500}`

### Levels
- `DEBUG` (verbose, dev), `INFO` (normal events), `WARN` (suspicious but handled), `ERROR` (failures), `CRITICAL` (system down).

### Correlation IDs
- Generate an ID at the request boundary; pass it through middleware, services, and downstream calls. All logs for one request share the ID, so you can trace the full path.

### Avoid PII and secrets
- Never log passwords, tokens, full credit cards, or personal data. Redact or omit. Logging secrets is a data breach waiting to happen.

### Centralized logs
- Ship logs from all instances to a central store so you can search across the fleet, not just one server.

## Example
A `POST /messages` request fails. The log line: `{"level":"error","ts":"2026-08-25T10:00:00Z","correlation_id":"req_123","user_id":"42","path":"/messages","status":500,"error":"DB connection timeout"}`. The operator searches for `correlation_id=req_123` and sees every step of that request across services.

## Code Example
```python
import logging, json, uuid
from fastapi import FastAPI, Request

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("chat")

app = FastAPI()

@app.middleware("http")
async def add_correlation_id(request: Request, call_next):
    request.state.correlation_id = request.headers.get("X-Correlation-ID", uuid.uuid4().hex)
    response = await call_next(request)
    response.headers["X-Correlation-ID"] = request.state.correlation_id
    return response

@app.post("/messages")
async def send_message(request: Request, body: SendMessage):
    logger.info("message_send_started",
                extra={"correlation_id": request.state.correlation_id,
                       "user_id": body.user_id, "conversation_id": body.conversation_id})
    try:
        result = conversation_service.send(body)
    except Exception:
        logger.exception("message_send_failed",
                         extra={"correlation_id": request.state.correlation_id})
        raise
    return result
```

## Architecture Example
A chat app runs many API instances behind a load balancer. Each instance logs JSON to stdout; a collector (Fluentd/Vector) ships logs to a central store (Loki/Elasticsearch). Every request carries a correlation ID generated at the edge and propagated to the DB and background workers. Operators can trace a single message send from API → queue → worker → DB by searching the correlation ID.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| Structured JSON | Machine-parseable, filterable | Slightly more verbose |
| Free-form text | Human-readable | Hard to search/aggregate |
| Log everything | Full picture | Noise, cost, PII risk |
| Log minimally | Cheap, safe | Missing context when debugging |

## Common Mistakes
- **Logging secrets/PII** (passwords, tokens, emails).
- **Unstructured logs** that can't be filtered.
- **No correlation IDs** — can't trace a request across services.
- **Logging at the wrong level** (everything at INFO, or errors at DEBUG).
- **Logging in a hot loop** — massive volume, cost, and noise.
- **Not centralizing** — logs scattered on individual instances.

## When To Use
- Log every request (method, path, status, duration) at INFO.
- Log errors with stack traces at ERROR.
- Log key business events for audit.
- Use correlation IDs on every request.

## When NOT To Use
- Don't log full request/response bodies (PII, secrets, huge payloads).
- Don't log in tight loops or per-row in a batch.
- Don't log at DEBUG in production unless you have a reason and a way to turn it off.

## Related Concepts
[[Observability]] · [[Error Handling]] · [[Request Lifecycle]] · [[Configuration Management]]

## Case Study
A chat app had a production incident: messages intermittently failed. Logs were free-form text on individual instances, so operators couldn't correlate. Fix: (1) switched to structured JSON logging, (2) added a correlation ID propagated through the whole request path, (3) centralized logs in Loki. The next incident was traced in minutes: a specific DB connection pool exhaustion, visible as a cluster of `ERROR` lines sharing a pattern.

## Quiz
<details>
<summary>Why is a correlation ID essential for debugging a request that spans multiple services?</summary>
Because each service logs independently. Without a shared ID, you can't tell which log lines belong to the same request. The correlation ID ties all events of one request together, letting you trace it end-to-end across services.
</details>

> [!challenge]
> Senior Engineer Challenge: Design a logging strategy for a chat app that must (a) trace a single message send across API, queue, worker, and DB, (b) avoid logging PII, and (c) keep log volume and cost manageable at scale. Specify the fields, levels, correlation ID propagation, redaction rules, and centralization approach.

---
> [!info] Next
> [[Configuration Management]] · Back to [[Software Architecture Roadmap]]
