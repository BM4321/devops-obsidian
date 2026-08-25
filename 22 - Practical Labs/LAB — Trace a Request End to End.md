---
title: "LAB — Trace a Request End to End"
type: lab
stage: "2 - Networking"
difficulty: easy
status: pending
prerequisites:
  - "[[HTTP]]"
  - "[[TCP]]"
  - "[[DNS]]"
  - "[[Command Line]]"
related:
  - "[[HTTP]]"
  - "[[TCP]]"
  - "[[DNS]]"
  - "[[Observability]]"
tags:
  - lab
  - networking
  - debugging
---

# LAB — Trace a Request End to End

> [!abstract] Objective
> Follow a single HTTP request from your keyboard to the server and back: DNS resolution, TCP handshake, TLS, the HTTP request/response, and the server's processing. You'll use `curl`, `dig`, `tcpdump`, and `curl -v` to see every layer, so you can debug any request that "just doesn't work."

## Prerequisites
- [[HTTP]] — the request/response you're tracing.
- [[TCP]] — the transport and handshake.
- [[DNS]] — how the hostname becomes an IP.
- [[Command Line]] — the tools you'll drive.

## Goal
Build: a mental model of the full request path, backed by real tool output for each layer, and a reusable debugging checklist.

## Requirements
- [ ] Resolve a hostname to an IP with `dig`.
- [ ] Observe the TCP handshake with `tcpdump`.
- [ ] Observe the TLS handshake with `curl -v`.
- [ ] See the raw HTTP request and response headers.
- [ ] Measure timing for each phase (DNS, connect, TLS, total).
- [ ] Write a debugging checklist for a failing request.

## Step-by-Step

### Step 1: DNS resolution
```bash
dig +short example.com
dig example.com A
```
Note the IP(s) returned and the TTL.

### Step 2: TCP handshake
```bash
sudo tcpdump -i any 'tcp port 443' -c 20
curl -s https://example.com > /dev/null
```
You should see the SYN, SYN-ACK, ACK three-way handshake.

### Step 3: TLS and HTTP with verbose output
```bash
curl -v https://example.com -o /dev/null
```
Look for `TLSv1.3`, the certificate, and the HTTP/2 or HTTP/1.1 request line.

### Step 4: Timing breakdown
```bash
curl -w "dns: %{time_namelookup}s\nconnect: %{time_connect}s\ntls: %{time_appconnect}s\ntotal: %{time_total}s\n" -o /dev/null -s https://example.com
```

### Step 5: Trace against your own server
Start a local FastAPI app and trace it:
```bash
uvicorn app:app --port 8000
curl -v http://localhost:8000/
```
Add a logging middleware to see the request arrive server-side:
```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    print(f"{request.method} {request.url.path} -> {response.status_code} in {time.time()-start:.3f}s")
    return response
```

### Step 6: Write a debugging checklist
Document the order to check: DNS → TCP → TLS → HTTP → app → database.

## Deliverables
- Captured output for DNS, TCP, TLS, and HTTP layers.
- A timing breakdown for one request.
- A one-page debugging checklist.

## Verification
- [ ] `dig` returns the expected IP(s).
- [ ] `tcpdump` shows a SYN/SYN-ACK/ACK sequence.
- [ ] `curl -v` shows the TLS handshake and HTTP request line.
- [ ] The timing breakdown shows distinct DNS/connect/TLS phases.
- [ ] Your local server logs the request with a duration.

## Stretch Goals
- Trace a request that fails (bad hostname, refused port) and identify the failing layer.
- Add request IDs and propagate them through your app.
- Use `traceroute` to see the network path.

## Common Pitfalls
- Confusing DNS failure with connection failure — check the layer.
- Forgetting `sudo` for `tcpdump`.
- Reading only the HTTP layer when the problem is TCP or TLS.
- Not checking whether the server even received the request.

## Reflection Questions
- Which layer is hardest to debug, and why?
- How would you tell a DNS problem from a TLS problem?
- What does the timing breakdown tell you about where time goes?

---
> [!info] Related
> [[LAB — Add HTTPS]] · [[LAB — Add Monitoring]] · [[HTTP]]
