---
title: "HTTP"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[TCP]]"
  - "[[Internet Architecture]]"
related:
  - "[[HTTPS]]"
  - "[[Reverse Proxy]]"
  - "[[Load Balancer]]"
  - "[[CDN]]"
  - "[[WebSockets]]"
tags:
  - concept
  - networking
  - protocol
  - api
---

# HTTP

## Definition
The **Hypertext Transfer Protocol (HTTP)** is the application-layer request/response protocol of the web. A client sends a **request** (method, target, headers, optional body) to a server; the server returns a **response** (status line, headers, optional body). HTTP is a **stateless** text (or binary, in HTTP/2) protocol built on a reliable transport (TCP, or QUIC for HTTP/3). It is the foundation on which **APIs (REST, GraphQL)** are built.

## Why It Exists

The web needed a simple, universal, open contract for requesting resources. HTTP standardized:

- A **uniform request/response** model — any client, any server, any OS.
- **Methods** that express *what* you want (read, create, modify, delete).
- **Status codes** that express *outcome*.
- **Headers** for metadata (content type, caching, auth, language).
- A basis for **caching**, **proxying**, and **load balancing** because requests are self-contained.

Because it's so simple and open, HTTP became the substrate for not just documents but **APIs** — nearly all modern services expose an HTTP interface. Understanding HTTP deeply is understanding the foundation of API design.

## Mental Model
HTTP is like **ordering at a counter**:

- You walk up (a connection), say **"GET me the menu"** (request: method + path + headers).
- The server replies **"Here it is, 200 OK"** (response: status + headers + body).
- If you want the salad, you **POST** it (method carries intent). If the kitchen is out, you get **404** or **410** (status conveys outcome).
- Each order is independent — **stateless** — the server doesn't remember your previous order. Anything that *must* be remembered is carried in the headers/cookies or a session store.

## How It Works

### Request/Response model

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request line: GET /api/users HTTP/1.1<br/>Headers: Host, Accept, Cookie...
    S-->>C: Status: 200 OK
    S-->>C: Headers: Content-Type, Content-Length, Cache-Control
    S-->>C: Body: JSON/users
```

### Methods
| Method | Intent | Idempotent? |
|--------|--------|-------------|
| GET | Read a resource | Yes |
| POST | Create / trigger | No |
| PUT | Replace entirely | Yes |
| PATCH | Partial update | No |
| DELETE | Remove | Yes |
| HEAD | GET but no body | Yes |
| OPTIONS | Describe capabilities | Yes |

*Idempotent* means the server state is the same whether you send it once or many times — crucial for retries.

### Status codes (families)
| Code | Meaning | Example |
|------|---------|---------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved, 304 Not Modified (cache) |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many |
| 5xx | Server error | 500 Internal, 502 Bad Gateway, 503 Unavailable, 504 Timeout |

### Headers — the metadata
- **Request:** `Host`, `Accept`, `Authorization`, `User-Agent`, `Content-Type`, `If-Modified-Since`, `Cookie`.
- **Response:** `Content-Type`, `Content-Length`, `Cache-Control`, `ETag`, `Set-Cookie`, `Location`, `Retry-After`.

### Caching
- **Expiration:** `Cache-Control: max-age=600` / `Expires` — client may reuse the cached copy.
- **Validation:** `ETag` / `Last-Modified` — client sends `If-None-Match`; server returns **304 Not Modified** if unchanged, avoiding a body transfer.
- Caches exist at the **browser**, at **CDN/edge**, and at **reverse proxies**.

### HTTP/2
- **Binary framing**, not text lines.
- **Multiplexing:** many concurrent streams over **one TCP connection** — no head-of-line blocking *between* streams at the app layer.
- **Header compression** (HPACK).
- **Server push** (deprecated in practice).
- Requires **TLS 1.2+** for browsers (HTTP/2 over TLS via ALPN).

### HTTP/3
- Runs over **QUIC (UDP)**, eliminating TCP head-of-line blocking entirely (a single lost TCP segment doesn't stall unrelated streams).

## Code Example

```bash
# GET with headers shown
curl -v https://example.com

# POST JSON
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","role":"admin"}'

# See response headers and status
curl -sI https://example.com

# Follow redirects, show caching headers
curl -sI -L https://www.example.com
```

```python
import requests

# GET
r = requests.get("https://example.com")
print(r.status_code, r.headers.get("cache-control"))

# POST JSON
r = requests.post("https://api.example.com/users", json={"name": "Ada"})
print(r.status_code, r.json())

# Conditional GET using ETag for caching
r = requests.get("https://api.example.com/users",
                 headers={"If-None-Match": '"abc"'})
print(r.status_code)  # 304 if unchanged
```

## Architecture Example

HTTP rides through many hops:

```mermaid
flowchart LR
    C[Browser] -->|HTTP/2| P[Reverse proxy / CDN]
    P -->|HTTP/1.1| LB[Load balancer]
    LB -->|HTTP/1.1| W[App server]
    W -->|SQL| DB[(Database)]
```
The client→proxy hop is HTTP/2 (multiplexed); the internal hops are often HTTP/1.1. Each hop can cache and terminate TLS.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Simplicity | Very high | Readable, ubiquitous |
| Statelessness | Both good and bad | Scales easily; needs sessions/cookies for state |
| Performance | Good with HTTP/2 | Multiplexing, compression |
| Human-readable | Clear | text debug-friendly |
| Verbose | Somewhat | headers are duplicated (though compressed in h2) |
| Binary payloads | Awkward | needs base64/encoding |

## Common Mistakes
- **Ignoring caching** headers — results in round-trips you could have cached.
- **Using POST for everything** — loses idempotency and caching semantics.
- **Wrong status codes** — e.g., 200 for errors, 404 for "no permission".
- **Not setting `Content-Type`/`Accept`** — ambiguous semantics.
- **Confusing `Cache-Control` with `Expires`/`ETag`.**

## When To Use
- Almost every service/API surface. It is the lingua franca.
- Request/response workflows, REST, GraphQL.

## When NOT To Use
- Real-time push (use WebSockets/SSE).
- High-throughput binary RPC where framing/compression matters (gRPC) — though HTTP/2 often underlies it.

## Related Concepts
- [[HTTPS]] — HTTP over TLS.
- [[Reverse Proxy]] · [[Load Balancer]] · [[CDN]] — HTTP-aware middleboxes.
- [[WebSockets]] — full-duplex alternative for real-time.
- [[TCP]] — the transport HTTP rides.
- [[REST]] — the dominant HTTP API design style.

## Case Study
- **Content negotiation and caching** are how a CDN serves billions of requests: `Cache-Control` and `ETag` make edge caching correct.
- **502/504** on API servers usually means the reverse proxy couldn't get (or in time) a response from upstream — the basis of "it's a gateway error."
- **HTTP/2 multiplexing** is why a busy page with hundreds of sub-resources loads over few TCP connections, dramatically cutting handshake overhead.

## Quiz
<details>
<summary>1. Which HTTP methods are idempotent, and why does that matter?</summary>
GET, PUT, DELETE (and HEAD). Idempotency means repeating the request has the same effect, so clients/proxies can safely retry without causing duplicate side effects. POST and PATCH are not idempotent.
</details>

<details>
<summary>2. What does a 304 Not Modified mean and how is it produced?</summary>
The client sent `If-None-Match` (ETag) or `If-Modified-Since`; the server determined content didn't change, so it returns 304 with no body. The client uses its cached copy. Saves bandwidth.
</details>

<details>
<summary>3. How does HTTP/2 improve on HTTP/1.1?</summary>
Binary framing, single-connection multiplexing of many streams, header compression, and it rides over TLS (ALPN). Reduces the connection count and overlapping latency of HTTP/1.1.
</details>

---
> [!info] Next
> [[HTTPS]] · Back to [[Software Architecture Roadmap]]
