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

## Explain It Yourself
> Without looking at the note, explain: "What happens from the moment a client sends an HTTP request to the moment it renders the response — including how caching and status codes fit in?" Then explain why HTTP is *stateless* and what that forces you to do for stateful features.

## Common Wrong Mental Models
- **Wrong:** "HTTP is a connection."
  **Correct:** HTTP is a *request/response protocol* that rides on a transport (TCP, or QUIC for HTTP/3). The connection is the transport's job; HTTP defines the messages.
- **Wrong:** "A 404 means 'the server is broken'."
  **Correct:** 4xx are *client* errors (the request was wrong); 5xx are *server* errors. 404 = resource not found; 500 = server fault. Confusing them misleads debugging.
- **Wrong:** "POST is fine for everything."
  **Correct:** POST is non-idempotent and uncacheable. Using it for reads loses caching and retry safety. Choose the method that matches intent.
- **Wrong:** "HTTP/2 and HTTP/3 are the same thing."
  **Correct:** HTTP/2 runs over TCP (multiplexed streams, but TCP head-of-line blocking remains); HTTP/3 runs over QUIC/UDP, eliminating TCP head-of-line blocking entirely.

## Scenarios

### Scenario 1: "A page loads slowly — is it the server or the network?"
**Situation:** A web page with 200 sub-resources is slow.

**Reasoning:** HTTP/1.1 opens many connections (browser limits ~6 per host) → connection overhead. HTTP/2 multiplexes all streams over one connection. Also check caching: are assets re-fetched every time (no `Cache-Control`/`ETag`)?

**What you'd do:**
```bash
curl -sI -L https://example.com   # inspect caching headers per resource
# Look for: Cache-Control, ETag, and whether 304s are being used
```
**Why it matters:** The fix is often *caching headers* (add `Cache-Control: max-age`), not a bigger server.

### Scenario 2: "The API returns 200 for an error"
**Situation:** A client sends bad data; the server returns `200 OK` with `{"error": "..."}` in the body.

**Reasoning:** This breaks HTTP semantics — clients, proxies, and monitoring can't detect failure from the status code. Correct behavior: return `400 Bad Request` (client error) with an error body.

**What you'd do:** Return the correct 4xx/5xx status and a structured error body. This is a core API-design discipline (see [[REST]]).

### Scenario 3: "A retry caused a duplicate order"
**Situation:** A client retried a `POST /orders` after a timeout, and two orders were created.

**Reasoning:** POST is non-idempotent — retrying repeats the side effect. The fix is **idempotency keys** (client sends a unique key; server dedupes) or using PUT for replace semantics. See [[Idempotency]].

## Progressive Exercises
1. **Beginner:** Use `curl -v` to observe the request line, headers, and status of a real site. Identify the method, status family, and caching headers.
2. **Intermediate:** Set up a tiny HTTP server (Python `http.server` or a framework) and add `Cache-Control` + `ETag`; verify a second request returns `304`.
3. **Advanced:** Reproduce the "200 for an error" anti-pattern, then fix it to return proper 4xx/5xx with a structured body.
4. **Engineering:** Design the caching strategy for a public API (which endpoints cacheable, what `max-age`, how `ETag` validation works) and justify it.

## Reasoning Quiz
<details>
<summary>1. A client sends `If-None-Match: "abc"` and gets `304 Not Modified`. What did the server do, and what does the client do next?</summary>
The server compared the client's ETag to the current resource's ETag; they matched, so the server returned 304 with no body. The client uses its cached copy. This saves bandwidth and round-trips.
</details>

<details>
<summary>2. Why is GET idempotent but POST not, and why does that matter for retries?</summary>
GET only reads (no side effects), so repeating it is safe. POST creates/triggers, so repeating it repeats the side effect. Idempotency lets clients/proxies retry safely; non-idempotent methods need idempotency keys.
</details>

<details>
<summary>3. You see `502 Bad Gateway` from your reverse proxy. What does it mean and where do you look?</summary>
The proxy couldn't get a valid response from the upstream (app) server. Look at the upstream's health/logs, not the proxy — the app is likely down, crashing, or timing out.
</details>

<details>
<summary>4. Why does HTTP/3 eliminate head-of-line blocking that HTTP/2 still has?</summary>
HTTP/2 multiplexes streams over one TCP connection, but a single lost TCP segment stalls the whole connection (TCP head-of-line blocking). HTTP/3 runs over QUIC/UDP, where each stream is independent, so one loss doesn't stall others.
</details>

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
