---
title: "Grafana"
type: concept
stage: "14 - Observability & Reliability"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Metrics]]"
related:
  - "[[Prometheus]]"
  - "[[LAB — Add Monitoring]]"
tags:
  - concept
---

# Grafana

## Definition
An open-source dashboarding and visualization platform that queries time-series data sources (Prometheus, InfluxDB, etc.) to build dashboards, explore metrics, and power alerts.

## Why It Exists
Prometheus stores metrics and answers queries, but humans need readable dashboards. Grafana turns PromQL queries into interactive panels and dashboards for observing system health.

## How It Works
- **Data sources:** connects to Prometheus (and many others).
- **Panels/dashboards:** query → visualization (graph, gauge, table).
- **Variables/templating:** dashboards that adapt to selected service/label.
- **Alerting:** evaluate queries, notify via channels.

```json
// A dashboard is JSON: panel with a PromQL query and a visual type
```

## Common Mistakes
- Dashboards that show everything (no focus) — a "wall of graphs" obscures signal.
- Panels with no alerting attached — watching doesn't page.
- Not using annotations/templating to make dashboards reusable.

## When To Use
Visualizing metrics, incident triage, sharing operational health. The standard companion to [[Prometheus]].

## Related Concepts
[[Prometheus]] · [[Metrics]] · [[Alerts]] · [[LAB — Add Monitoring]]

## Quiz
<details>
<summary>Why does Grafana pair with a query engine like Prometheus rather than store its own data?</summary>
Separation of concerns: the time-series DB (Prometheus) owns storage and querying, while Grafana owns presentation and alerting. This lets you swap visualization or data sources independently.
</details>

---
> [!info] Next
> [[Metrics]] · Back to [[Software Architecture Roadmap]]
