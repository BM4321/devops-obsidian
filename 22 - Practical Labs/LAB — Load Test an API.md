---
title: "LAB — Load Test an API"
type: lab
stage: "4 - API Design"
difficulty: medium
status: pending
prerequisites:
  - "[[Load Testing]]"
  - "[[HTTP]]"
  - "[[Backend Engineering]]"
  - "[[Observability]]"
related:
  - "[[Load Testing]]"
  - "[[HTTP]]"
  - "[[Observability]]"
  - "[[Rate Limiting]]"
tags:
  - lab
  - testing
  - load-testing
  - performance
---

# LAB — Load Test an API

> [!abstract] Objective
> Put real load on an API and measure how it behaves: throughput, latency percentiles, and error rate. You'll find the breaking point, identify the bottleneck, and learn to interpret results — not just run a tool and read a number.

## Prerequisites
- [[Load Testing]] — the methodology and metrics.
- [[HTTP]] — the requests you're generating.
- [[Backend Engineering]] — the app under test.
- [[Observability]] — correlating load with server metrics.

## Goal
Build: a load test for a FastAPI endpoint using a tool like `locust` or `hey`, with a clear report of throughput, latency percentiles, and the breaking point.

## Requirements
- [ ] A repeatable load test for at least one endpoint.
- [ ] Measure requests/sec, latency (p50/p95/p99), and error rate.
- [ ] Ramp load to find the breaking point.
- [ ] Identify the bottleneck (CPU, DB, connection pool, code).
- [ ] A written report with the numbers and conclusions.

## Step-by-Step

### Step 1: Setup
```bash
mkdir loadtest && cd loadtest
python -m venv .venv && source .venv/bin/activate
pip install locust
```

### Step 2: Write a locustfile
Create `locustfile.py`:
```python
from locust import HttpUser, task, between

class ApiUser(HttpUser):
    wait_time = between(0.5, 2)

    @task
    def get_notes(self):
        self.client.get("/notes")

    @task(3)
    def get_note(self):
        self.client.get("/notes/1")
```

### Step 3: Run a baseline
```bash
locust --headless -u 50 -r 5 --run-time 2m --host http://localhost:8000
```
Note the requests/sec, p50/p95/p99 latency, and error rate.

### Step 4: Ramp to find the breaking point
```bash
locust --headless -u 200 -r 20 --run-time 3m --host http://localhost:8000
```
Watch where latency spikes and errors appear.

### Step 5: Correlate with server metrics
While load runs, watch the app:
```bash
# CPU and memory
top
# app logs and /metrics (see LAB — Add Monitoring)
curl http://localhost:8000/metrics
```

### Step 6: Identify the bottleneck
- If CPU is saturated → the code is the limit.
- If the DB is slow → check queries and indexes.
- If connection pool is exhausted → raise pool size or add replicas.

### Step 7: Write the report
Record: test parameters, throughput, latency percentiles, error rate, the breaking point, and the bottleneck.

## Deliverables
- A repeatable locust test.
- A report with throughput, latency percentiles, error rate, and the breaking point.
- A stated bottleneck and a proposed fix.

## Verification
- [ ] The test runs headless and produces a summary.
- [ ] The report includes p50/p95/p99 latency and error rate.
- [ ] You can identify the load at which the app degrades.
- [ ] You can name the bottleneck and a fix.
- [ ] Re-running the test gives consistent results.

## Stretch Goals
- Test a write endpoint and a read endpoint separately.
- Add a soak test (sustained load for an hour) to find leaks.
- Compare results before and after an optimization.

## Common Pitfalls
- Testing only the happy path.
- Reporting the average latency instead of percentiles.
- Not ramping — you miss the breaking point.
- Load testing against a shared/production DB.
- Ignoring error rate — high latency with errors is a different problem.
- Not correlating with server metrics — you can't find the bottleneck.

## Reflection Questions
- Why is p99 more useful than the average?
- How do you distinguish a throughput limit from a latency problem?
- What would you optimize first based on your results?

---
> [!info] Related
> [[LAB — Add Monitoring]] · [[LAB — Build a REST API]] · [[Load Testing]]
