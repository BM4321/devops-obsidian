---
title: "CDN"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[DNS]]"
  - "[[Internet Architecture]]"
related:
  - "[[Reverse Proxy]]"
  - "[[Load Balancer]]"
  - "[[HTTPS]]"
tags:
  - concept
  - networking
  - infrastructure
---

# CDN

## Definition
A **Content Delivery Network (CDN)** is a globally distributed network of **edge servers** (caches/proxies) that serve content from locations **geographically close to users**. It caches copies of your origin's content and answers user requests at the nearest edge, rather than making every user travel all the way to a single origin server. CDNs also terminate TLS, do load balancing, DDoS mitigation, and traffic routing at the edge.

## Why It Exists

**Latency is dominated by distance and network hops.** A user in Singapore asking a server in Frankfurt pays ~100–150ms of pure physics *per round trip* (speed-of-light + routing), before any server work. The origin also becomes a **hot spot** and a **single point of failure**: millions of users hammering one origin.

The CDN moves the answer **closer to the user**: an edge node in Singapore can serve a cached copy in <10ms, and it can absorb the bulk of traffic so the origin handles far fewer requests. The result is **lower latency**, **higher availability**, and **better origin offload** — the single biggest lever for "the site feels fast everywhere."

## Mental Model
Think of a **chain of fast-food stores instead of one central kitchen**:

- The **origin** is the central kitchen that makes everything.
- CDN **edge nodes** are the local stores stocked with the popular dishes (cached content).
- When you order, the **local store** usually has what you want (cache hit) — instant.
- If it doesn't (cache miss), the local store asks the central kitchen, serves you, and **keeps a copy for next time**.
- The origin only gets asked when a store is missing something.

### How a CDN speeds things up
1. **Caching**: popular content served from nearby edge → far fewer origin hits.
2. **Anycast / GeoDNS**: the CDN routes you to the *nearest* edge server automatically.
3. **TLS termination at the edge**: encryption done near you; the origin↔edge hop is separately secured.
4. **Connection reuse/offload**: the origin handles a much smaller request count.

## How It Works

### Request routing — how you reach the nearest edge

```mermaid
sequenceDiagram
    participant U as User
    participant D as DNS (CDN)
    participant E as Edge (CDN)
    participant O as Origin
    U->>D: resolve cdn.example.com
    D-->>U: IP of nearest edge (anycast/geo)
    U->>E: GET /image.png (cache headers)
    alt cache hit
        E-->>U: 200 from cache
    else cache miss
        E->>O: fetch from origin
        O-->>E: origin response
        E-->>U: 200 (cached per Cache-Control)
    end
```

- **Anycast**: the CDN advertises the same IP from many locations; BGP routes each user to the nearest one.
- **DNS geo/GSLB**: returns the edge IP closest to the resolver.

### Caching rules (Cache-Control / TTL)
- **Cacheable** content (static assets, images, JS/CSS) gets a long TTL → served at edge for days.
- **Non-cacheable** (HTML with session data, API responses) is either not cached or uses short TTL + validation.
- **Purge/invalidation**: force edge caches to drop a stale version (e.g., after a release).

### Modern CDN capabilities beyond caching
- **DDoS mitigation** — absorbs attacks at the edge.
- **WAF** — filters malicious requests at the edge.
- **Lambda@Edge / edge functions** — run logic close to users.
- **TLS/ACME** — automates certificates for your domains.
- **Load balancing / failover** — directs traffic away from a downed origin.

## Example
- Serving an image-heavy site: a user in Mumbai requests `https://cdn.site.com/logo.png`. The CDN routes to an edge in Mumbai, serves the cached image in ~5ms, and the origin only ever receives a handful of requests for it — not thousands.

## Code Example

```bash
# See where a CDN serves you from — check response headers / IP
curl -sI https://cdn.cloudflare.com  | grep -i "cf-\|server\|x-cache"

# Inspect caching headers that make content CDN-cacheable
curl -sI https://example.com/static/app.css | grep -i "cache-control\|etag\|age"
```

```python
import requests
r = requests.get("https://cdn.example.com/static/app.css")
print("Age (seconds cached):", r.headers.get("age"))          # CDN has it
print("Cache-Control:", r.headers.get("cache-control"))
print("Server:", r.headers.get("server"))                     # often the CDN name
```

Setting cache-control on your origin (Python/FastAPI):

```python
from fastapi import FastAPI
from fastapi.responses import Response

app = FastAPI()

@app.get("/static/app.js")
def static_js():
    return Response(
        content="console.log('hi')",
        headers={"Cache-Control": "public, max-age=31536000, immutable"},
    )
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Latency | Excellent | edge close to users |
| Origin load | Reduced | caching absorbs hits |
| Availability | High | edge + origin failover |
| Consistency | Stale risk | caching needs careful invalidation |
| Cost | Ongoing | CDN bandw/Monthly fee |
| Dynamic content | Not helpful | real-time/API doesn't cache well |
| Config complexity | Medium | routing, caching, invalidation |

## Common Mistakes
- **Caching personal/session data** at the edge → leaking users' data.
- **No invalidation strategy** → serving stale content after a release.
- **Caching everything** with long TTL → subtle bugs.
- **Not using a CDN for global audiences** → slow TTFB, hot-spotted origin.
- **Assuming the origin is still doing all the work** → check edge `Age` header.

## When To Use
- Global or multi-region audiences.
- Static assets, images, video, JS/CSS.
- When you want edge DDoS/WAF/TLS offload.
- When origin capacity is a bottleneck.

## When NOT To Use
- Real-time, personalized, authenticated API data (doesn't cache).
- Single-region apps with a local audience and low traffic — origin may be fine.
- When stale consistency cannot be tolerated and you can't purge reliably.

## Related Concepts
- [[Reverse Proxy]] — a single-node CDN.
- [[Load Balancer]] — distributes origin-side; CDN distributes edge-side.
- [[HTTP]] / [[HTTPS]] — cache headers, TLS at edge.
- [[DNS]] — routing to the nearest edge.

## Case Study
- **Netflix** ships a huge chunk of its catalog on AWS + a global CDN, placing caches close to ISPs; its origin handles only the misses.
- **Wikipedia** moved to Fastly CDN — static+dynamic assets, huge global read traffic, latency dropped massively.
- **TLS everywhere**: CDNs make HTTPS cheap by terminating TLS at the edge and doing ACME for your domain, so you don't even have to manage certs.

The architecture lesson: put a CDN in front of everything static/global, terminate TLS at the edge, and keep the origin lean with proper `Cache-Control`.

## Quiz
<details>
<summary>1. Why does a CDN reduce latency for a user on the other side of the world?</summary>
Because it serves content from an edge node near the user instead of traveling the whole way to the origin, cutting distance and hops. It also terminates TLS and offloads caching near the user.
</details>

<details>
<summary>2. What makes a response cacheable at the edge, and what's the risk if you cache the wrong thing?</summary>
The `Cache-Control` (e.g. `max-age`) tells edges how long to hold it. Caching session/personal data leaks users' data and shows stale state — so you must only cache cacheable, non-personal content and set correct invalidation.
</details>

<details>
<summary>3. How does your request know which edge server to use?</summary>
Via anycast routing (the CDN advertises the same IP globally and BGP routes you to the nearest) or via DNS geo that returns the nearest edge IP. Then the edge serves cached content or fetches from origin.
</details>

---
> [!info] Next
> [[NAT]] · Back to [[Software Architecture Roadmap]]
