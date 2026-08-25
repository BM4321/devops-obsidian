---
title: "Observability & Reliability"
type: index
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[Backend Architecture]]"
  - "[[Logging]]"
  - "[[Load Balancer]]"
  - "[[Error Handling]]"
related:
  - "[[Observability]]"
  - "[[Logging]]"
  - "[[Metrics]]"
  - "[[Distributed Tracing]]"
  - "[[Health Checks]]"
  - "[[SLO SLA SLI]]"
  - "[[Alerts]]"
  - "[[Incident Management]]"
  - "[[Graceful Degradation]]"
  - "[[Circuit Breaker]]"
  - "[[Failure Modes]]"
tags:
  - stage
  - observability
  - reliability
  - sre
---

# Observability & Reliability

> [!abstract] Purpose
> You can't fix what you can't see. This stage teaches you to **make system behavior visible** (logs, metrics, traces), to **define and defend reliability with numbers** (SLOs, SLIs, error budgets), and to **respond to failure gracefully** (alerts, incidents, circuit breakers, degraded modes). Reliability is not magic — it is a measurable, engineered property you design for, and the only way to design for it is to first observe reality.

## Goal
By the end of this stage you can: make a distributed system observable (the three pillars and how to correlate them), define **SLO/SLI/error budgets** and drive decisions from them, design **alerts and incident response** that don't burn out humans, and architect systems that **fail softly** instead of catastrophically (circuit breakers, graceful degradation, understood failure modes).

## Objectives
- Explain **observability vs monitoring** and name the three pillars (logs, metrics, traces) and how they interlock.
- Design **structured logging**, centralized aggregation, retention, and correlation IDs.
- Collect the **right metrics** (RED for user-facing, USE for resources) and build dashboards with Prometheus/Grafana.
- Use **distributed tracing** and **context propagation** to follow a request across services.
- Define **health checks** (liveness vs readiness) and wire them into load balancers/ingresses.
- Construct **SLI → SLO → SLA** with error budgets and burn rate, and tune them.
- Design **alerts** that page when they must and ticket when they can.
- Run an **incident** through detect → triage → mitigate → resolve → **blameless postmortem**.
- Architect **graceful degradation** with fallbacks and **circuit breakers**, and reason about **failure modes**.

## Progression (the core idea)
```mermaid
flowchart LR
    O[Observe] --> M[Measure]
    M --> D[Decide]
    D --> A[Alert]
    A --> I[Incident]
    I --> L[Learn]
    L --> R[Redesign for graceful failure]
    R --> O
```
Observability is the **first move**: you cannot measure what you cannot observe, you cannot decide what you cannot measure, and you cannot respond (or automate response) without decisions. Reliability work is a **feedback loop** that starts with seeing.

## Notes
- [[Observability]] — the three pillars, observability vs monitoring, correlation IDs.
- [[Logging]] — production aggregation, structured logs, retention, centralized logging.
- [[Metrics]] — counters/gauges/histograms, RED/USE, dashboards, Prometheus/Grafana.
- [[Distributed Tracing]] — spans, context propagation, sampling, when it is needed.
- [[Health Checks]] — liveness vs readiness, and how the load balancer/ingress uses them.
- [[SLO SLA SLI]] — SLI measurement, SLO target, SLA contract, error budgets, burn rate. **Critical.**
- [[Alerts]] — design, fatigue, on-call, severity, page vs ticket.
- [[Incident Management]] — lifecycle, severity, blameless postmortem.
- [[Graceful Degradation]] — fail softly, fallbacks, degraded modes, circuit breakers.
- [[Circuit Breaker]] — closed/open/half-open states, preventing cascade.
- [[Failure Modes]] — partial, cascading, correlated, silent.

## Labs
- **Lab — Structured Logging:** add structured logs with correlation IDs to the chat backend; aggregate them in a centralized log store (Loki/ELK) and write a query.
- **Lab — Metrics & Dashboards:** instrument the chat API with Prometheus counters/histograms; build a RED dashboard in Grafana.
- **Lab — SLOs & Alerts:** define an SLI/SLO for message delivery latency; set an alert with a sensible burn budget; validate it with synthetic load.
- **Lab — Failure Drill:** intentionally kill a dependency (DB, cache) and watch the circuit breaker and degraded mode engage; run an incident to a blameless postmortem.

## Project
**Project — Reliability for the Chat App.** Instrument the chat application so an on-call engineer can answer *any* question from a dashboard and a trace:
1. Structured logs with correlation IDs, centralized, with retention policy.
2. Prometheus metrics covering the RED method (rate, errors, duration) and USE method (resources).
3. Distributed tracing across API, DB, Redis, and the real-time gateway.
4. Health checks: liveness and readiness, wired to the load balancer/ingress.
5. A declared **SLO** (e.g. 99.5% of message POSTs < 400ms over 30 days) with an error budget and a burn-rate dashboard.
6. Alerts that page on budget burn, ticket on the rest.
7. Circuit breakers and graceful degradation around Redis and the DB; a documented failure-mode matrix.
8. A postmortem for one real or simulated incident.

## Final Assessment
- Draw the full request path for the chat app annotated with every observation point (log, metric, trace, health check).
- Given a partial-failure scenario, state the SLO, how you'd measure it, what alert fires, and how the system degrades.
- Justify your error budget and burn-rate threshold; explain the consequence (ticket vs page, rollback, feature freeze).
- "Design a system that fails softly" — walk through circuit breaker states and degraded modes for a real dependency failure.

## See also
[[Software Architecture Roadmap]] · [[Backend Architecture]] · [[Logging]] · [[Error Handling]] · [[Load Balancer]] · [[Reverse Proxy]] · [[Deployment Strategies]] · [[Observability]] · [[Distributed Systems Fundamentals]] · [[Observability & Reliability]]
