---
title: "Nginx"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[TLS]]"
  - "[[Docker]]"
related:
  - "[[Docker Compose]]"
  - "[[CI-CD]]"
  - "[[Deployment Strategies]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - web-server
  - reverse-proxy
---

# Nginx

> [!abstract] One-line summary
> Nginx is a high-performance **web server and reverse proxy** that sits in front of your application to serve static files, terminate TLS, route requests, and load-balance — the front door of your deployment.

## Definition
**Nginx** (pronounced "engine-x") is an open-source web server and reverse proxy known for high concurrency and low memory use. It handles:

- **Static file serving:** HTML, CSS, JS, images, directly from disk.
- **Reverse proxy:** forwarding requests to backend apps (FastAPI, Node, etc.).
- **TLS termination:** decrypting HTTPS and passing plain HTTP to backends.
- **Load balancing:** distributing requests across multiple backend instances.
- **Caching, gzip, rate limiting, access control, redirects.**

It's event-driven and asynchronous, so a single Nginx process can handle tens of thousands of concurrent connections — far more than a typical app server.

## Why It Exists
Your app server (e.g., Uvicorn/FastAPI) is not great at every job:

- It's slow at serving static files and handling raw TLS.
- It's not designed to be the public edge — you want a hardened, battle-tested front door.
- You often have multiple backends (API, websocket, admin) that need routing to different places.
- You want to terminate TLS once, centrally, rather than in every app.

Nginx exists to be that **single, fast, secure entry point** in front of your app. It decouples the public edge from your application logic, so you can change, scale, or replace backends without touching the public interface.

## Mental Model
**A reception desk in a large office building.** Everyone enters through the front door (Nginx). The receptionist decides where each visitor goes: the mailroom (static files), the engineering floor (the API), or the executive suite (admin). The receptionist also checks IDs (TLS/auth), and if there are two engineering floors, sends visitors to whichever is less busy (load balancing). The building's internal floors (your app servers) don't need their own public doors — they're only reachable through the front desk.

## How It Works

### Core config structure
Nginx config is built from **directives** organized into **contexts**:

- **`events`:** connection handling.
- **`http`:** all web traffic; contains `server` blocks.
- **`server`:** a virtual host (domain + port); contains `location` blocks.
- **`location`:** how to handle specific URL paths.

```nginx
events {
    worker_connections 1024;
}

http {
    # MIME types, logging, gzip, upstreams, server blocks...
    include mime.types;
    sendfile on;

    # Define backend servers to load-balance across
    upstream chat_api {
        server api1:8000;
        server api2:8000;
    }

    server {
        listen 80;
        server_name chat.example.com;

        # Serve static files directly from disk
        location /static/ {
            alias /var/www/static/;
            expires 7d;
        }

        # Proxy everything else to the backend
        location / {
            proxy_pass http://chat_api;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### Reverse proxy flow
```mermaid
sequenceDiagram
    participant C as Client
    participant N as Nginx
    participant A as App (FastAPI)
    C->>N: GET /messages (TLS)
    N->>N: terminate TLS, check location
    N->>A: proxy_pass http://chat_api (plain HTTP)
    A-->>N: JSON response
    N-->>C: response (re-encrypted)
```

### TLS termination
```nginx
server {
    listen 443 ssl;
    server_name chat.example.com;

    ssl_certificate     /etc/letsencrypt/live/chat.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/chat.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://chat_api;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name chat.example.com;
    return 301 https://$host$request_uri;
}
```

### gzip compression
```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1024;
```

## Example
Serving the chat app's static frontend and proxying the API:

```nginx
server {
    listen 80;
    server_name chat.example.com;

    # Frontend static files
    root /var/www/chat;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # SPA fallback
    }

    # API goes to the backend
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # WebSocket upgrade for real-time chat
    location /ws/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Code Example
Nginx as a container in the compose stack:

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/nginx/certs:ro
      - ./static:/var/www/static:ro
    depends_on:
      - api
    networks:
      - chatnet
```

## Architecture Example
Nginx as the single entry point in front of the chat app:

```mermaid
flowchart TB
    Internet[Internet] -->|HTTPS :443| Nginx[Nginx]
    Nginx -->|/static/| Static[Static files on disk]
    Nginx -->|/api/| API[API container :8000]
    Nginx -->|/ws/| WS[WebSocket :8000]
    API --> DB[(Postgres)]
    API --> Redis[(Redis)]
```

## Tradeoffs
- **One more moving part:** Nginx adds a layer to learn, configure, and debug.
- **Config complexity:** `server`/`location` matching rules can be subtle; misconfigs cause confusing 404s or 502s.
- **Proxy overhead:** a tiny latency cost per request (usually negligible).
- **Single point of failure:** if Nginx dies, the whole app is unreachable — you need it to be reliable or redundant.
- **Powerful but opinionated:** its config language is unlike app code; there's a learning curve.

## Common Mistakes
- **Forgetting `proxy_set_header Host`** — the backend sees the wrong host and may misbehave.
- **Not forwarding `X-Forwarded-For`/`X-Forwarded-Proto`** — the app can't see the real client IP or scheme, breaking logging, rate limiting, and redirects.
- **Wrong `location` matching** — `location /api` vs `location /api/` behave differently; prefix vs regex precedence confuses people.
- **Serving the app for static files** — let Nginx serve static content; don't route it through the app server.
- **No TLS redirect** — leaving port 80 serving plain HTTP.
- **Not enabling gzip** — larger payloads, slower pages.
- **Hardcoding backend IPs** instead of using service names/upstreams.

## When To Use
- Any web app that needs a public entry point, TLS, or static file serving.
- Multiple backends or services behind one domain.
- Load balancing across several app instances.
- Serving a single-page app (SPA) with an API.

## When NOT To Use
- A pure internal API with no public edge and no static content — the app server may suffice.
- When you need a full application-layer gateway with complex routing logic — a dedicated API gateway may be better.
- When you already have a managed load balancer/CDN doing this job.

## Related Concepts
- [[Docker Compose]] — running Nginx as a container in the stack.
- [[TLS]] — the encryption Nginx terminates.
- [[HTTP]] — the protocol Nginx speaks.
- [[Deployment Strategies]] — Nginx fronts the new/old versions during a deploy.
- [[DevOps]] — the edge of your deployment.

## Case Study
The chat app runs Nginx as the front door on a VPS. It terminates TLS (Let's Encrypt), serves the Flutter web build as static files, proxies `/api/` to the FastAPI container, and upgrades `/ws/` to WebSocket for real-time messaging. It sets `X-Forwarded-For` so the API sees real client IPs for rate limiting, and enables gzip for JSON responses. During a blue/green deploy, Nginx's `upstream` is switched from the old to the new API container, giving zero-downtime releases.

## Explain It Yourself
> Without looking at the note, explain: "What is a reverse proxy, and what does Nginx do in front of backend servers?" Then explain why `X-Forwarded-For` and `X-Forwarded-Proto` matter.

## Common Wrong Mental Models
- **Wrong:** "Nginx is just a web server."
  **Correct:** Nginx is also a **reverse proxy**, load balancer, TLS terminator, and static file server. In front of backends, it forwards requests, hides the backends, and terminates TLS.
- **Wrong:** "The backend sees the real client IP automatically."
  **Correct:** The backend only sees Nginx's IP. `X-Forwarded-For` carries the real client IP; without it, the app can't log real IPs or rate-limit correctly.
- **Wrong:** "A reverse proxy and a load balancer are the same thing."
  **Correct:** A reverse proxy forwards requests to backends (and can do much more); a load balancer specifically distributes traffic across multiple backends. Nginx can be both.
- **Wrong:** "WebSockets work through a proxy automatically."
  **Correct:** The proxy must forward the `Upgrade`/`Connection` headers and not buffer the response, or WebSockets break.

## Scenarios

### Scenario 1: "The app logs the proxy's IP, not the client's"
**Situation:** All requests show the same IP.

**Reasoning:** The backend sees Nginx's IP; `X-Forwarded-For` isn't set/trusted.

**What you'd do:** Set `X-Forwarded-For` (and `X-Forwarded-Proto`) in the proxy and trust it in the app. See the Quiz above.

### Scenario 2: "WebSockets fail through the proxy"
**Situation:** Real-time connections break behind Nginx.

**Reasoning:** The proxy isn't forwarding the `Upgrade` headers or is buffering.

**What you'd do:** Configure the proxy to forward `Upgrade`/`Connection` and disable response buffering for the `/ws/` path.

### Scenario 3: "I need zero-downtime deploys"
**Situation:** Deploys cause downtime.

**Reasoning:** The proxy points at a single backend.

**What you'd do:** Use an `upstream` block and switch it between old/new API containers (blue/green) for zero-downtime releases. See the Case Study above.

## Progressive Exercises
1. **Beginner:** Set up Nginx as a reverse proxy in front of a simple app.
2. **Intermediate:** Add TLS termination and `X-Forwarded-For`/`X-Forwarded-Proto`.
3. **Advanced:** Configure WebSocket proxying and a blue/green upstream switch.
4. **Engineering:** Design the Nginx setup for a chat app: TLS, static files, `/api/` proxy, `/ws/` upgrade, and zero-downtime deploys.

## Reasoning Quiz
<details>
<summary>1. What is a reverse proxy, and what does Nginx do in front of backends?</summary>
It sits in front of backend servers and forwards client requests to them, hiding the backends. Nginx terminates TLS, routes by URL path, load-balances, and serves static files — the client only talks to Nginx.
</details>

<details>
<summary>2. Why do X-Forwarded-For and X-Forwarded-Proto matter?</summary>
The backend only sees Nginx's IP. X-Forwarded-For carries the real client IP; X-Forwarded-Proto tells the backend if the original request was HTTP or HTTPS. Without them, the app can't log real IPs, build correct redirects, or know if the connection was secure.
</details>

<details>
<summary>3. Why do WebSockets need special proxy handling?</summary>
The proxy must forward the Upgrade/Connection headers and not buffer the response, or the WebSocket handshake/stream breaks.
</details>

<details>
<summary>4. How does Nginx enable zero-downtime deploys?</summary>
Via an upstream block — switch it from the old to the new API container (blue/green) so traffic moves without downtime.
</details>

## Quiz
<details>
<summary>Answer</summary>
A reverse proxy sits in front of backend servers and forwards client requests to them, hiding the backends from the client. Nginx terminates TLS, routes by URL path, load-balances across backends, and serves static files — the client only ever talks to Nginx, not to the app servers directly.
</details>

<details>
<summary>Answer</summary>
`proxy_set_header Host $host` passes the original hostname to the backend so it sees the real host. `X-Forwarded-For` carries the real client IP (since the backend only sees Nginx's IP), and `X-Forwarded-Proto` tells the backend whether the original request was HTTP or HTTPS. Without these, the app can't log real IPs, build correct redirects, or know if the connection was secure.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app is behind Nginx, but you notice: (1) the API logs show every request coming from Nginx's IP, so per-user rate limiting is broken; (2) HTTPS redirects inside the app generate `http://` URLs; (3) WebSocket connections drop after a few seconds; (4) JSON responses are uncompressed. Diagnose each symptom and write the Nginx config that fixes all four.

<details>
<summary>Answer</summary>
(1) Add `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` so the API sees the real client IP (and configure the app to trust the proxy). (2) Add `proxy_set_header X-Forwarded-Proto $scheme;` so the app knows the original scheme was HTTPS and generates `https://` redirects. (3) For WebSockets, set `proxy_http_version 1.1;` and `proxy_set_header Upgrade $http_upgrade;` and `proxy_set_header Connection "upgrade";` so the connection is upgraded and kept alive. (4) Enable `gzip on;` with `gzip_types` including `application/json` and `application/javascript`. All four are fixed in the `location`/`http` blocks of the Nginx config.
</details>

## Further Reading
- Nginx official docs — *Beginner's Guide* and *Reverse Proxy*.
- Nginx docs — *Module ngx_http_proxy_module*.
- *Nginx Cookbook* (O'Reilly).

---
> [!info] Next
> [[CI-CD]] · Back to [[Software Architecture Roadmap]]
