---
title: "LAB — Add Monitoring"
type: lab
stage: "7 - Observability"
difficulty: medium
status: pending
prerequisites:
  - "[[Observability]]"
  - "[[Metrics]]"
  - "[[Logging]]"
  - "[[Prometheus]]"
  - "[[Grafana]]"
related:
  - "[[Observability]]"
  - "[[Metrics]]"
  - "[[Logging]]"
  - "[[Prometheus]]"
  - "[[Grafana]]"
tags:
  - lab
  - observability
  - monitoring
  - metrics
---

# LAB — Add Monitoring

> [!abstract] Objective
> Add observability to a deployed app: structured logs, request metrics, a Prometheus scrape endpoint, and a Grafana dashboard. You'll learn the three pillars — logs, metrics, traces — and how to answer "is the app healthy and fast?"

## Prerequisites
- [[Observability]] — the three pillars.
- [[Metrics]] — counters, gauges, histograms.
- [[Logging]] — structured, searchable logs.
- [[Prometheus]] — scraping and querying.
- [[Grafana]] — dashboards.

## Goal
Build: a FastAPI app that emits structured logs and Prometheus metrics, scraped by Prometheus and visualized in Grafana.

## Requirements
- [ ] Structured JSON logs with request IDs.
- [ ] A `/metrics` endpoint exposing request count, latency, and error rate.
- [ ] Prometheus configured to scrape the app.
- [ ] A Grafana dashboard showing the metrics.
- [ ] An alert on high error rate or latency.

## Step-by-Step

### Step 1: Setup
```bash
mkdir monitoring && cd monitoring
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" prometheus-client
```

### Step 2: Structured logging
```python
import logging, json, time, uuid
from fastapi import FastAPI, Request

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("app")

app = FastAPI()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    rid = str(uuid.uuid4())
    start = time.time()
    response = await call_next(request)
    log.info(json.dumps({
        "request_id": rid,
        "method": request.method,
        "path": request.url.path,
        "status": response.status_code,
        "duration_ms": round((time.time() - start) * 1000, 2),
    }))
    return response
```

### Step 3: Prometheus metrics
```python
from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
from fastapi import Response

REQUESTS = Counter("http_requests_total", "Total requests", ["method", "path", "status"])
LATENCY = Histogram("http_request_duration_seconds", "Request latency", ["method", "path"])

@app.middleware("http")
async def metrics(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    LATENCY.labels(request.method, request.url.path).observe(time.time() - start)
    REQUESTS.labels(request.method, request.url.path, response.status_code).inc()
    return response

@app.get("/metrics")
def metrics_endpoint():
    return Response(generate_latest(), media_type=CONTENT_TYPE_LATEST)
```

### Step 4: Prometheus config
Create `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: "app"
    static_configs:
      - targets: ["app:8000"]
```

### Step 5: Docker Compose with Prometheus and Grafana
```yaml
services:
  app:
    build: .
    ports: ["8000:8000"]
  prometheus:
    image: prom/prometheus
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml"]
    ports: ["9090:9090"]
  grafana:
    image: grafana/grafana
    ports: ["3000:3000"]
```

### Step 6: Build a dashboard
In Grafana, add Prometheus as a data source and build a dashboard with panels for request rate, latency (p95), and error rate:
```promql
# request rate
rate(http_requests_total[5m])
# p95 latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
# error rate
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

### Step 7: Add an alert
Add a Prometheus alert rule for high error rate:
```yaml
groups:
  - name: app
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels: { severity: critical }
```

## Deliverables
- Structured JSON logs with request IDs.
- A `/metrics` endpoint with request count, latency, and error rate.
- Prometheus scraping the app.
- A Grafana dashboard with request rate, latency, and error panels.
- An alert rule.

## Verification
- [ ] `curl /metrics` returns Prometheus-format metrics.
- [ ] Prometheus shows the app as a healthy target.
- [ ] Grafana displays live request rate and latency.
- [ ] Generating 5xx errors raises the error-rate panel.
- [ ] The alert fires when the error rate exceeds the threshold.

## Stretch Goals
- Add tracing (OpenTelemetry) for request spans.
- Add a latency SLO and burn-rate alert.
- Add log aggregation with Loki.

## Common Pitfalls
- Unstructured logs — impossible to search.
- No request IDs — can't correlate logs to a request.
- Not labeling metrics — can't slice by path/status.
- No histogram — can't compute percentiles.
- Alerts with no `for` duration — flapping.

## Reflection Questions
- What's the difference between a counter and a gauge?
- Why use a histogram for latency instead of an average?
- How do logs, metrics, and traces fit together?

---
> [!info] Related
> [[LAB — Deploy to a VPS]] · [[LAB — Load Test an API]] · [[Observability]]
