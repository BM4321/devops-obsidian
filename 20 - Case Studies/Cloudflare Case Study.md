---
title: "Case Study — Cloudflare"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[CDN]]"
  - "[[DNS]]"
  - "[[Load Balancer]]"
  - "[[Reverse Proxy]]"
  - "[[Firewalls]]"
tags:
  - case-study
  - edge
  - cdn
  - security
  - infrastructure
---

# Case Study — Cloudflare

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Cloudflare's internals.

**Primary pattern it teaches:** **the edge network — serving, protecting, and computing as close to users as possible.** Cloudflare is the case study for "what does it mean to run the infrastructure *at* the edge: anycast routing, global caches, DDoS absorption, and edge compute?" It's the natural capstone for the [[CDN]], [[DNS]], [[Load Balancer]], and [[Reverse Proxy]] concepts.

## Known Facts
- Operates one of the **largest global edge networks**, serving a large share of the internet's traffic — documented and observable.
- Uses **anycast**: the same IP is advertised from many locations and BGP routes each user to the nearest edge — documented.
- Offers **DNS** (authoritative, anycast), **CDN caching**, **WAF**, **DDoS protection**, and **edge compute (Workers)** — documented products.
- **Terminates TLS** at the edge for millions of domains (the world's largest certificate authority for TLS certs) — documented.
- Runs a **global network of edge nodes** with a control plane for config — documented.

## Inferred Architecture
> [!note] Inference
> Reconstruction from public engineering posts, papers, and observable behavior.

- **Edge nodes** run a reverse-proxy/HTTP server stack that handles TLS termination, caching, routing, and security filtering before traffic reaches an origin.
- **Anycast + BGP** routes each user to the nearest edge; any edge can serve any domain because **configuration is replicated** to all edges.
- A **control plane** pushes config (DNS records, WAF rules, cache rules, Worker scripts) to every edge — edges are stateless *executors* of a centralized, replicated configuration.
- **DDoS** is absorbed at the edge by dropping/mitigating malicious traffic before it hits origins.

## Educational Simplification
> [!note] Simplification
> Model Cloudflare as: **a global mesh of stateless edge servers. Your DNS points at Cloudflare; anycast routes each user to the nearest edge. The edge terminates TLS, serves cached content, applies WAF/DDoS rules, and can run small functions (Workers). A central control plane replicates configuration to every edge so any node can serve any site.** The real system has enormous nuance, but edge-executes-central-config + anycast is the transferable idea.

## Problem
Build infrastructure that:
- makes **every website faster** (cache/TLS close to users) and more **available**;
- **protects** sites from attacks (DDoS, WAF) without the site owner building defenses;
- works **globally with no single point of failure**;
- lets logic run **at the edge**, near the user.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Global reach** | Edges everywhere; low latency everywhere |
| **Anycast routing** | Route users to the nearest edge automatically |
| **Offload** | Cache + TLS + security at the edge, not origin |
| **DDoS absorption** | Absorb attacks at the edge, at scale |
| **Config propagation** | Push config to all edges, consistently |
| **Availability** | No single point of failure |

## Architecture
```mermaid
flowchart LR
    U[User] -->|DNS| DNS[Anycast DNS]
    U -->|anycast route| E1[Edge Node - nearest]
    E1 --> C[Config Replicated to All Edges]
    E1 --> R[Reverse Proxy / TLS Term]
    R --> Cache[(Edge Cache)]
    R --> Sec[WAF / DDoS / Rules]
    Sec --> O[(Origin Server)]
    Sec --> W[Edge Functions / Workers]
    CP[Control Plane] --> C
```
*Simplified.* Users reach the nearest edge via anycast; the edge terminates TLS, caches, filters, and can run functions; a control plane replicates config everywhere; origins see only validated/offloaded traffic.

## Data
- **Cache** holds hot content (static assets, HTML) at the edge with TTLs/invalidation (see [[CDN]]).
- **Config** (DNS, WAF rules, Workers, cache rules) is the system's source of truth, **replicated** to all edges from a control plane.
- **Edge is stateless** about users/domains except its replicated config + cache — this is why any edge can serve anything.
- **Edge compute (Workers)** keeps some transient state, but durable state stays in the origin/backing services.

## Communication
- **Anycast + BGP** is the routing mechanism — the same IP from everywhere; the network picks the nearest (see [[DNS]] and [[Load Balancer]]).
- **Reverse proxy at the edge:** TLS termination, then forward to origin, caching and filtering in between (see [[Reverse Proxy]]).
- **Control plane → edge:** config is **pushed/replicated**, not pulled per request; edges poll or receive updates.
- **Edge → origin:** only non-cacheable or cache-miss traffic reaches the origin.

## Scaling
- **Horizontal edges, anycast routing:** add edge nodes anywhere; BGP naturally balances and routes users to them — no per-user coordination.
- **Stateless executors:** because edges only hold config + cache, scaling is adding identical nodes.
- **Cache offloads origin:** the origin only handles misses, so origin scale is decoupled from total traffic (see [[CDN]]).
- **Control plane scales separately** from the data plane; edges can serve from stale config during control-plane issues.

## Reliability
- **Anycast redundancy:** if one edge fails, BGP reroutes to another — no SPOF.
- **Replicated config + cache:** any edge can serve any site because config is everywhere.
- **DDoS absorption:** attacks are stopped at the edge, protecting origins from collapse.
- **Statelessness:** edge failures don't lose state (cache is reconstructible from origin).

## Security
- **DDoS mitigation at the edge:** absorb volumetric attacks by dropping/rate-limiting malicious traffic before it reaches origins — the core security value.
- **WAF** filters malicious requests (SQLi, XSS) at the edge.
- **TLS everywhere:** Cloudflare is a massive CA, terminating and issuing certs for millions of domains.
- **Edge is a trust boundary:** security rules run before anything hits the origin.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Latency | Excellent | edge near users |
| Availability | Excellent | anycast redundancy |
| Security | Excellent | edge absorbs/filters |
| Origin offload | High | cache + TLS + security |
| Config consistency | Eventually | config replication |
| Vendor dependency | High | you rely on the edge |

## Lessons
- **Anycast + stateless edges is the cleanest scaling model for global serving** — add capacity by adding nodes; BGP handles routing and failover.
- **Move work to the edge (TLS, cache, security, small functions)** so the origin only handles what only it can do.
- **Central config replicated everywhere lets any node serve any request** — decouple "what to do" (config) from "who does it" (edges).
- **Stop attacks at the edge, not at the origin** — DDoS/WAF are far cheaper and more effective close to the user.
- **Design edges to be stateless executors** so failure is trivially recoverable (see [[CDN]] and [[Reverse Proxy]]).

---
> [!info] Related
> [[Case Studies Index]] · [[Netflix Case Study]] · [[YouTube Case Study]] · [[GitHub Case Study]]
