---
title: "Prometheus"
type: concept
stage: "14 - Observability & Reliability"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Metrics]]"
related:
  - "[[Metrics]]"
  - "[[LAB — Add Monitoring]]"
tags:
  - concept
---

# Prometheus

## Definition
A time-series database and monitoring system that scrapes metrics from targets via HTTP and lets you query them with PromQL to build dashboards and alerts.

## Why It Exists
Metrics are useless if you can't collect and query them over time. Prometheus is the de-facto open-source standard for pulling metrics from services and alerting on them.

## How It Works
- **Scrape model:** Prometheus pulls metrics from `/metrics` endpoints on a schedule (pull, not push).
- **Metric types:** counter (only increases), gauge (up/down), histogram/summary (distributions).
- **PromQL:** the query language for aggregations and thresholds.
- Alerts route through Alertmanager.

```promql
# Request rate (per second, last 5 min)
rate(http_requests_total[5m])
# P99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

## Common Mistakes
- Scraping too infrequently or too often (cost/overhead).
- Not labeling metrics for useful grouping.
- Alerting on raw rates without trend/window logic (flapping).

## When To Use
Metrics collection + alerting for most systems. Pair with [[Grafana]] for dashboards.

## Related Concepts
[[Metrics]] · [[Grafana]] · [[Alerts]] · [[LAB — Add Monitoring]]

## Quiz
<details>
<summary>Why does Prometheus pull metrics instead of receiving pushes?</summary>
Pulling lets Prometheus control its own scrape schedule and immediately detect a dead target (scrape failure), whereas push-based systems can't distinguish "slow" from "down" and may be overwhelmed by flurries of pushes.
</details>

---
> [!info] Next
> [[Metrics]] · Back to [[Software Architecture Roadmap]]
