---
title: "Reverse Proxy"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[HTTPS]]"
  - "[[Internet Architecture]]"
related:
  - "[[Load Balancer]]"
  - "[[CDN]]"
  - "[[Firewalls]]"
  - "[[Nginx]]"
tags:
  - concept
  - networking
  - infrastructure
---

# Reverse Proxy

## Definition
A **reverse proxy** is a server that sits **in front of** one or more backend servers and **receives client requests on their behalf**, forwarding them to the appropriate backend and returning the response to the client. To the client, the proxy *is* the origin; to the backend, the proxy *is* the client. It's the opposite of a **forward proxy**, which sits on the client side to relay that client's outbound traffic.

## Why It Exists

Applications need a single, stable entry point and a place to put shared edge concerns so they aren't duplicated in every app. A reverse proxy centralizes:

- **Routing / virtual hosting** — send each request to the right backend by hostname/path.
- **TLS termination** — offload HTTPS handshake and cert management.
- **Caching** — serve cached responses, reducing backend load.
- **Compression** — gzip/brotli the response once.
- **Security** — hide backend topology, filter traffic, rate-limit, WAF rules.
- **Load balancing** — distribute across several backends (or the proxy *feeds* a dedicated load balancer).
- **Logging / observability** — a single place to capture request telemetry.

Clients must never know or reach backend internals directly; the reverse proxy is the public face.

## Mental Model
Think of a **receptionist / switchboard** at the front of a building:

- The public only sees the **front desk (proxy)**; they never wander the building (backends are hidden).
- The receptionist answers every call, checks who you are (TLS, auth), and routes you to the right department (backend) by what you asked for (hostname/path).
- The receptionist also handles common work (greeting/caching/compression) so the departments stay focused.

Contrast **forward proxy**: that's the **receptionist on the client's own side**, who makes outbound calls *for* the client (like a corporate gateway that fetches external sites on employees' behalf).

## How It Works
```mermaid
sequenceDiagram
    participant C as Client
    participant RP as Reverse proxy
    participant B as Backend app
    C->>RP: HTTPS request (host: app.example.com)
    RP->>B: HTTP request (TLS terminated, X-Forwarded-* headers added)
    B-->>RP: response
    RP-->>C: response (compressed/cached, HTTPS)
```

Key mechanics:
- **Virtual hosting / routing:** the proxy reads `Host`/SNI and `path` to choose the upstream.
- **Forwarding headers:** it injects `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Real-IP` so the backend knows the true client.
- **TLS termination:** proxy holds the cert; backends may be plaintext internally.
- **Buffering/streaming:** the proxy may buffer the whole response or stream it.
- **WebSocket/upgrade:** proxies must support HTTP upgrade and pass through (or tunnel) WebSockets without buffering the frame stream.

The proxy is effectively an **L7 device** because it understands HTTP semantics (paths, hostnames, headers, cookies) — unlike a pure L4 device (see [[Load Balancer]]).

## Example
- `nginx` as reverse proxy in front of a FastAPI app:
  - Client → `https://app.example.com` (TLS on Nginx) → Nginx → `http://127.0.0.1:8000` (FastAPI).
  - Nginx also serves static files and caches responses, keeping the Python process free for API work.

## Code Example

Nginx reverse proxy + TLS termination + static caching:

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;   # FastAPI/Uvicorn
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (upgrade)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location /static/ {
        # serve and cache static assets, offloading the app
        alias /srv/app/static/;
        expires 7d;
    }
}
```

Python-side note: the app sees `X-Forwarded-*` headers and must set `trusted_hosts`/`proxy_headers` so it logs real client IPs.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Security | Better | Hides backends, centralizes TLS, WAF |
| Simplicity | Improved edge | One place for shared concerns |
| Performance | Usually better | Caching/compression at edge |
| Single point of failure | Risk | Proxy must be HA (paired/LB) |
| Debugging | Extra hop | X-Forwarded headers, internal vs external IP |
| Config complexity | Medium | Routing rules, timeouts, upgrades |

## Common Mistakes
- **Exposing backends directly** instead of routing everything through the proxy.
- **Not forwarding `X-Forwarded-*`** — the app thinks all traffic is from localhost, breaking rate limits and logging.
- **Forgetting WebSocket/SSE upgrade headers** — real-time breaks through a naive proxy.
- **Buffering large uploads/downloads** — proxies default to buffering, causing timeouts or memory spikes.
- **Not configuring timeouts** — slow backends cause proxy 504s you can't explain.

## When To Use
- Almost every production web service. It's the standard entry gate.
- Any place you need TLS termination, caching, static serving, or to hide internals.

## When NOT To Use
- For internal high-performance RPC (gRPC) you may skip a proxied edge if backends are directly load-balanced.
- If you have a single backend and no shared edge needs, a minimal proxy is still common but not mandatory.

## Related Concepts
- [[HTTPS]] — TLS termination typically lives here.
- [[Load Balancer]] — often a sibling or combined role.
- [[CDN]] — a globally-distributed reverse proxy.
- [[Nginx]] — the reference implementation.
- [[Firewalls]] — the network-layer complement.
- [[HTTP]] — the protocol the proxy understands.

## Case Study
Deploying a FastAPI app on a VPS: clients connect to **Nginx on port 443**, which terminates TLS (Let's Encrypt), routes `/api/*` to Uvicorn on `127.0.0.1:8000`, serves `/static/*` from disk with long `Cache-Control`, and handles WebSocket upgrades for a chat feature. Backend never binds to the public interface. One Nginx config replaced hundreds of lines of app-layer TLS/static handling — a canonical reverse-proxy use case.

## Quiz
<details>
<summary>1. What's the core difference between a reverse proxy and a forward proxy?</summary>
A reverse proxy sits in front of backends and represents them to clients (clients reach it as "the origin"). A forward proxy sits in front of clients and represents them to the internet (it fetches resources on their behalf).
</details>

<details>
<summary>2. Why does the backend usually need X-Forwarded-For/X-Forwarded-Proto headers?</summary>
Because the app only sees the proxy's connection, not the real client. These headers carry the original client IP and scheme so the app can log/rate-limit/auth by the true client.
</details>

<details>
<summary>3. What must a reverse proxy do specially for WebSockets, and why?</summary>
It must forward the HTTP `Upgrade`/`Connection` headers and switch to a persistent tunnel rather than buffering a normal HTTP response. Otherwise the full-duplex stream breaks.
</details>

---
> [!info] Next
> [[Load Balancer]] · Back to [[Software Architecture Roadmap]]
