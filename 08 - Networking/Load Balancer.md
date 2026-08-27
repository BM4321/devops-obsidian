---
title: "Load Balancer"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[TCP]]"
  - "[[Reverse Proxy]]"
related:
  - "[[CDN]]"
  - "[[Reverse Proxy]]"
  - "[[NAT]]"
  - "[[Health Checks]]"
tags:
  - concept
  - networking
  - infrastructure
---

# Load Balancer

## Definition
A **load balancer (LB)** sits in front of a pool of backend servers and **distributes incoming traffic** across them so that no single server is overwhelmed. It presents a **single virtual IP/hostname** to clients while hiding the pool behind it, and it **detects and routes around** unhealthy backends via **health checks**. It's the primary mechanism for scaling horizontally and adding fault tolerance.

## Why It Exists

A single server has a hard capacity ceiling (CPU, memory, connections, bandwidth). To serve more and to survive failures you **scale out**: run *N* identical backends and spread the work. But clients can't know about or coordinate across N servers. A load balancer solves this by:

1. **Distribution** — spreading traffic fairly across backends.
2. **Fault tolerance** — taking failed backends out of rotation (health checks).
3. **Scalability** — adding/removing backends without client changes.
4. **Single entry** — clients hit one stable address; topology changes internally.

This is the foundation of **horizontal scaling**: add instances, not a bigger machine.

## Mental Model
A load balancer is a **dispatcher at a help desk with many agents**. You (the client) only ever talk to the dispatcher. It decides **which agent to send you to** — maybe round-robin (each gets a turn), maybe the agent least busy, maybe always the same agent that helped you before (sticky). If an agent goes home (crashes), the dispatcher stops sending anyone to them.

## How It Works

### L4 vs L7
| Layer | Works at | Sees | Uses |
|-------|----------|------|------|
| **L4** (transport) | TCP/UDP | IP + port only | Fast, low overhead; spreads TCP connections |
| **L7** (application) | HTTP | full request: path, host, headers, cookies | Content-aware routing, can cache, rewrite, read cookies |

- **L4** balances at the connection level (a whole TCP connection to one backend).
- **L7** balances at the request level (each request can go to a different backend), enabling path/host-based routing and WebSocket/caching logic. L7 is smarter but costs a bit more CPU.

### Balancing algorithms
| Algorithm | How | Pros | Cons |
|-----------|-----|------|------|
| **Round-robin** | next backend in a fixed cycle | simple, fair when identical | ignores actual load |
| **Least-connections** | send to backend with fewest active connections | adapts to real load | needs active conn tracking |
| **IP hash** | hash client IP → backend | consistent, enables session affinity | uneven if IPs skew; no health awareness by default |
| **Least response time** | pick fastest responder | good for mixed speed | more probing |
| **Random** | pick uniformly | simple, near-round-robin | — |

### Health checks
- The LB periodically probes each backend (TCP connect, or HTTP `GET /health` expecting 2xx).
- Healthy → keep in rotation; failing → **mark down** and stop routing; recovered → back in.
- Health checks are what make scaling-out *safe*: you never route to a dying server.

### Sticky sessions (session affinity)
- Ensures a given client is sent to the **same backend** across requests (via cookie or client IP hash).
- Useful when server-side session state isn't shared, but it *reduces* resilience: if that backend dies, the session breaks.
- Modern systems prefer **stateless backends** (shared Redis session store) so they can drop stickiness entirely and fail over freely.

### Scalability of the LB itself
- LBs are often **HA pairs** (active/active or active/standby, often with **VRRP/keepalived** for a virtual IP).
- A single LB is a SPOF; production runs at least two, and DNS/CDN sits in front.

## Example
Three FastAPI replicas behind HAProxy; clients hit `api.example.com` → HAProxy distributes round-robin with health checks:

```mermaid
flowchart LR
    C[Client] -->|HTTPS| LB[Load balancer]
    LB -->|HTTP| A[App 1]
    LB -->|HTTP| B[App 2]
    LB -->|HTTP| C[App 3]
    LB -.health check.- A
    LB -.health check.- B
    LB -.health check.- C
```

## Code Example

HAProxy `haproxy.cfg` (L7, round-robin + health check):

```cfg
global
    maxconn 4096

defaults
    mode http
    timeout connect 5s
    timeout client  30s
    timeout server  30s

frontend web
    bind *:80
    default_backend apps

backend apps
    balance roundrobin
    option httpchk GET /health   # health check
    server app1 10.0.0.11:8000 check
    server app2 10.0.0.12:8000 check
    server app3 10.0.0.13:8000 check
```

Nginx as an HTTP load balancer with weighted least-conn:

```nginx
upstream backend {
    least_conn;
    server 10.0.0.11:8000 weight=3;
    server 10.0.0.12:8000;
    server 10.0.0.13:8000;
}
server {
    listen 80;
    location / {
        proxy_pass http://backend;
    }
}
```

```python
# Just a client — no special code needed; balancing is transparent
import requests
for _ in range(6):
    print(requests.get("http://api.example.com/health").json())
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Scalability | Excellent | Enables horizontal scale |
| Reliability | High | Health checks, failover |
| Complexity | Added | LB is an extra moving part (SPOF if un-HA) |
| Cost | Medium | Hardware/software + extra hop latency |
| Consistency | Risk with sticky sessions | Sticky breaks failover |

## Common Mistakes
- **Forgetting health checks** — LB routes to dead servers.
- **Single LB** — the LB itself becomes a single point of failure.
- **Sticky sessions everywhere** — kills resilience; prefer stateless backends.
- **L4 vs L7 mismatch** — using L4 when you need request routing/caching.
- **Not handling WebSocket upgrades** — L7 proxies must pass upgrades.

## When To Use
- Multiple instances of a service, any real scale or reliability need.
- When you need to take servers in/out without downtime.

## When NOT To Use
- Single instance, trivial traffic — a load balancer is overkill.
- When you can rely on a CDN or reverse proxy to do simple distribution.

## Related Concepts
- [[Reverse Proxy]] — often combined; proxy is L7 routing, LB is distribution.
- [[CDN]] — a globally distributed "load balancer" for static/edge.
- [[NAT]] — both translate/redirect network addresses.
- [[Health Checks]] — the heartbeat that keeps pools healthy.
- [[TCP]] / [[HTTP]] — the layers L4/L7 operate at.

## Case Study
A web app behind HAProxy: on a Black Friday spike, admins add three more backend instances; HAProxy's **weighted round-robin + health checks** immediately routes traffic to them, and a crashing instance is drained automatically. The front end is **stateless** (sessions in shared Redis), so **no sticky sessions** are needed — any instance can serve any client, making both scale-out and failure completely transparent.

## Quiz
<details>
<summary>1. What is the difference between L4 and L7 load balancing?</summary>
L4 balances at the transport (TCP/IP) layer by IP+port, whole connections at a time — fast, no HTTP awareness. L7 balances at the HTTP layer, reading paths/host/cookies for content-aware routing, caching, and WebSocket handling — more flexible, slightly more CPU.
</details>

<details>
<summary>2. Why are health checks essential to a load balancer?</summary>
They detect dead/unhealthy backends so the LB stops routing to them (or only routes after recovery). Without them the LB would send traffic to failing servers, causing errors and piling load onto the rest.
</details>

<details>
<summary>3. Why do stateless backends make sticky sessions unnecessary?</summary>
If each backend holds no session state (state lives in a shared store like Redis), any request can go to any backend, so you don't need to bind a client to one server — improving failover and resilience.
</details>

---
> [!info] Next
> [[CDN]] · Back to [[Software Architecture Roadmap]]
