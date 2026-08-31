---
title: "REST"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[API Design]]"
related:
  - "[[API Versioning]]"
  - "[[Pagination]]"
  - "[[Idempotency]]"
  - "[[API Security]]"
tags:
  - concept
  - api
  - rest
---

# REST

> [!abstract] One-line summary
> REST (Representational State Transfer) is an architectural style that models a system as a set of **named resources**, manipulated through a **uniform interface** of HTTP verbs, with stateless, cacheable, layered interactions.

## Definition

REST is not a standard or a library — it's a **set of architectural constraints** that, when applied, make a distributed system scale, be resilient, be cacheable, and be understood through a uniform interface. In practice, "RESTful API" usually means: **resources identified by URLs**, **HTTP verbs** (`GET/POST/PUT/PATCH/DELETE`) with well-defined semantics, **representations** (JSON) that travel between client and server, **stateless** requests, and **hypermedia/self-describing** responses.

## Why It Exists

REST was born (Roy Fielding, 2000) from the pain of systems where every client used a different, ad-hoc RPC call — nothing cacheable, nothing uniform, tight coupling. REST's value: **one uniform interface** means generic infrastructure (proxies, caches, load balancers) "just works," clients only need to understand a small verb set, and URLs become a stable address space. It made the **Web itself** scale to billions of clients.

## Mental Model

REST is like a **library catalog + a fixed set of library rules**. Books (resources) have stable shelf locations (URLs). The rules (`GET` = look, `POST` = add, `PUT` = replace, `PATCH` = adjust, `DELETE` = remove) are fixed and shared. Anyone who knows the rules can use *any* library. You never say "do the book thing"; you say the verb + the resource. And asking "look at this book" never changes anything (safe), while repeat "add this copy" does exactly one thing (idempotent for PUT).

## How It Works

### Constraints
1. **Client–server separation** — client and server evolve independently.
2. **Stateless** — each request carries all info to process it; no session state on the server. This enables scale-out (any node can handle any request).
3. **Cacheable** — responses declare cacheability (`Cache-Control`), so intermediaries can store them.
4. **Uniform interface** — a small, standard set of operations applied to resources.
5. **Layered system** — intermediaries (LB, cache, proxy) can sit between client and server.
6. **Representation** — client and server exchange *representations* (JSON), not the resource itself or server internals.

### Resource model

```mermaid
flowchart LR
    C[Client] -->|"GET /conversations/42"| S[Server]
    S -->|"200 application/json"| C
    C -->|"DELETE /conversations/42"| S
    S -->|"204"| C
```

**Resource:** `/conversations/{id}` — a named thing with an identity (URL).
**Representation:** `{"id":42, "name":"general", "members":[...]}` — JSON body.
**Verb semantics:**
- `GET` — safe (no side effects), idempotent, cacheable.
- `PUT` — replace the resource; **idempotent**.
- `PATCH` — partial update; **not necessarily idempotent**.
- `POST` — create (or a general action); **not idempotent** (without a key).
- `DELETE` — remove; idempotent.

### Status codes as part of the contract
- `200` OK · `201` Created (+ `Location`) · `204` No Content
- `400` bad request · `401` unauthenticated · `403` forbidden · `404` not found · `409` conflict · `429` too many requests
- `500` server error · `503` unavailable (often with `Retry-After`)

## Example

Chat app resources:

```
GET    /conversations                     → list (paginated)
POST   /conversations                     → create
GET    /conversations/{id}                → fetch one
PATCH  /conversations/{id}                → rename
DELETE /conversations/{id}                → archive
GET    /conversations/{id}/messages       → paginated messages
POST   /conversations/{id}/messages       → send (idempotency key)
DELETE /messages/{mid}                    → delete one
```

Non-resource *actions* (e.g. "mark as read") need deliberate design — often a sub-resource or a POST action. `POST /conversations/{id}/read` (an action) is acceptable where a pure resource model forces awkward contortions.

## Code Example

Python/FastAPI — resourceful routes:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

conversations = {1: {"id": 1, "name": "general"}}

class CreateConversation(BaseModel):
    name: str

@app.get("/conversations/{cid}")
def get(cid: int):
    if cid not in conversations:
        raise HTTPException(404, "conversation not found")
    return conversations[cid]

@app.post("/conversations", status_code=201)
def create(body: CreateConversation, response: Response):
    new_id = max(conversations) + 1
    conversations[new_id] = {"id": new_id, "name": body.name}
    response.headers["Location"] = f"/conversations/{new_id}"
    return conversations[new_id]

@app.patch("/conversations/{cid}")
def patch(cid: int, body: dict):
    if cid not in conversations:
        raise HTTPException(404)
    conversations[cid].update(body)
    return conversations[cid]

@app.delete("/conversations/{cid}", status_code=204)
def delete(cid: int):
    conversations.pop(cid, None)
    return Response(status_code=204)
```

TypeScript consumer:

```ts
const fetchConversation = async (id: number) => {
  const res = await fetch(`/conversations/${id}`);
  if (res.status === 404) throw new Error("not found");
  return res.json();
};
```

## Architecture Example

The REST boundary is stateless, so it sits behind any number of replicas and intermediaries:

```mermaid
flowchart LR
    Client[Client] --> LB[Load balancer]
    LB --> Cache[(HTTP Cache)]
    Cache --> S1[API node 1]
    Cache --> S2[API node 2]
    S1 & S2 --> DB[(DB)]
    S1 & S2 --> Redis[(Redis / cache)]
```

Statelessness is what makes `S1` and `S2` interchangeable — the load balancer can send any request anywhere.

## Tradeoffs

- **Uniform verbs vs action-oriented needs:** pure REST fights awkward non-CRUD actions.
- **Statelessness vs convenience:** you must move session state to client or store explicitly.
- **Representation overhead vs efficiency:** full representations can be heavy; partial/filtering needed.
- **HTTP semantics vs richer RPC:** REST exposes less expressiveness than gRPC/event-streams for some cases.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Standards and tooling are everywhere |
| Complexity | Low-Medium | Simple model; nuance in edges |
| Performance | Medium | JSON overhead, N+1 patterns possible |
| Scalability | High | Stateless + cacheable = great |
| Reliability | High | Clear semantics, standard status codes |
| Security | Medium | Depends on auth + validation design |
| Operational burden | Low-Medium | OpenAPI + docs |
| Dev experience | High | Familiar to almost everyone |

## Common Mistakes

- **Verb-in-URL** (`/getMessages`) instead of `GET /messages`.
- **Using POST for everything** — hides semantics and breaks caching/idempotency reasoning.
- **Returning 200 for errors** — see [[API Design]].
- **GET that mutates state** — violates safety and breaks caching/retries.
- **Semantically wrong status codes** — 400 for auth failure (should be 401/403), 200 for create.
- **Exposing DB fields directly** in the representation.
- **Not sending `Location` on 201**, not sending `Retry-After` on 429.
- **Treating REST as a verb + "json over http"** — that's RPC in a REST costume.

## When To Use

- Public/external APIs where broad interoperability and tooling matter.
- CRUD-heavy, resource-shaped domains.
- Stateless request/response with caching needs.
- When the client is a browser/mobile app fetching resources.

## When NOT To Use

- Real-time, low-latency, high-frequency chatty updates → [[WebSockets API]].
- Event push / server-initiated → [[Event-Driven APIs]].
- Strongly typed, high-throughput service-to-service RPC → [[gRPC Concepts]].
- Extremely complex action-rich domains with no resource identity.

## Related Concepts
[[API Design]] · [[HTTP]] · [[API Versioning]] · [[Pagination]] · [[Idempotency]] · [[API Security]] · [[Contract Testing]]

## Case Study

The chat app's message API is the canonical REST exercise. Early version used `POST /send-message` with a free-form body — an RPC in REST clothing. The rework modeled messages as **resources under a conversation**:

```
POST   /conversations/{cid}/messages   → 201 + Location + idempotency key
GET    /conversations/{cid}/messages    → 200, cursor paginated
DELETE /conversations/{cid}/messages/{mid} → 204
```

Because the endpoints were uniform and stateless, the app could add a read replica and an HTTP cache in front without touching clients. The 403/404/409 split let the mobile app render precise states ("not a member" vs "conversation gone" vs "duplicate"). That uniformity is the entire point of REST.

## Explain It Yourself
> Without looking at the note, explain: "What are the six REST constraints, and why does statelessness matter most for scale?" Then explain why a uniform interface (resources + methods + status codes) is the entire point of REST.

## Common Wrong Mental Models
- **Wrong:** "REST means 'JSON over HTTP'."
  **Correct:** REST is a set of **architectural constraints** (client-server, stateless, cacheable, uniform interface, layered, resource representation). JSON over HTTP is a common *implementation*, not the definition.
- **Wrong:** "REST is a protocol."
  **Correct:** REST is an *architectural style* built on HTTP. It's a set of design constraints, not a wire protocol.
- **Wrong:** "Every endpoint should be a verb (getUser, createOrder)."
  **Correct:** REST uses **resources** (nouns) + HTTP methods (verbs). `GET /users/1`, `POST /orders`. Verb-in-URL is an RPC-style anti-pattern.
- **Wrong:** "Statelessness means the server stores no state at all."
  **Correct:** It means **no per-client session state on the server** — each request is self-contained. The server can still store resources; it just doesn't remember the client between requests.

## Scenarios

### Scenario 1: "The API uses verbs in URLs and POST for everything"
**Situation:** Endpoints like `POST /getUser`, `POST /createOrder`.

**Reasoning:** This is RPC-style, not REST. It loses the uniform interface (methods + status codes) that makes caching, retries, and client logic predictable.

**What you'd do:** Model resources (nouns) and use HTTP methods: `GET /users/1`, `POST /orders`. Use status codes to convey outcome.

### Scenario 2: "I need to scale the API horizontally"
**Situation:** The API needs to scale out.

**Reasoning:** Statelessness is what enables it — any node can serve any request without sticky sessions.

**What you'd do:** Keep the API stateless (no server-side session); put state in the client (tokens) or a shared store. This is why statelessness matters most for scale.

### Scenario 3: "Clients can't tell what went wrong"
**Situation:** The API returns 200 with an error in the body.

**Reasoning:** This breaks the uniform interface — clients/proxies/monitoring can't detect failure from the status code.

**What you'd do:** Return the correct 4xx/5xx status with a structured error body. See [[API Design]].

## Progressive Exercises
1. **Beginner:** Design a REST resource model for a chat app (users, rooms, messages) with correct methods and status codes.
2. **Intermediate:** Refactor a verb-in-URL RPC-style API into REST resources.
3. **Advanced:** Add caching (ETag/304) to a REST endpoint and verify clients use it.
4. **Engineering:** Design a REST API that can scale horizontally (stateless) and be cached, justifying each constraint.

## Reasoning Quiz
<details>
<summary>1. Why does statelessness matter most for scale?</summary>
No per-client server session means any node can serve any request, enabling horizontal scale-out and load balancing without sticky sessions.
</details>

<details>
<summary>2. Why is 'verb in URL' an anti-pattern?</summary>
It's RPC-style, not REST. REST uses resources (nouns) + HTTP methods (verbs), which gives a uniform interface that makes caching, retries, and client logic predictable.
</details>

<details>
<summary>3. What does 'stateless' actually mean in REST?</summary>
No per-client session state on the server — each request is self-contained. The server can still store resources; it just doesn't remember the client between requests.
</details>

<details>
<summary>4. Why is returning 200 with an error body a problem?</summary>
It breaks the uniform interface — clients, proxies, and monitoring can't detect failure from the status code. Return the correct 4xx/5xx with a structured error body.
</details>

## Quiz

<details>
<summary>1. What are the six REST constraints? Why does statelessness matter most for scale?</summary>

Client–server, stateless, cacheable, uniform interface, layered system, resource representation. Statelessness means **no per-client server session**, so any node can serve any request — enabling horizontal scale-out and load balancing without sticky sessions.

</details>

<details>
<summary>2. Is `PATCH` idempotent? Is `PUT`? Why does it matter?</summary>
`PUT` replaces the whole resource, so applying the same request twice leaves the resource identical → **idempotent**. `PATCH` applies a partial update (e.g. `increment` or `append`), which may not be idempotent. It matters for safe retries: you can retry `PUT` blindly, but `PATCH` with a non-idempotent patch needs care (see [[Idempotency]]).

</details>

<details>
<summary>3. Why is `GET /conversations/42` cacheable and `POST /conversations/42/messages` not?</summary>
`GET` is **safe** (no side effects), so a cache can serve repeated identical responses. `POST` mutates, so it can't be cached/retried safely without an idempotency key.

</details>

<details>
<summary>4. Give the correct status code for each: auth failed, not found, duplicate conflict, validation error, temporary overload, created.</summary>
Auth failed = `401` (or 403 if authenticated but forbidden); not found = `404`; duplicate conflict = `409`; validation = `400`; temporary overload = `429` (rate) or `503`; created = `201` (+ `Location`).

</details>

<details>
<summary>5. You need a non-CRUD action like "send typing indicator" — how do you model it under REST?</summary>
Keep it as a small resource or an action-style `POST`. Example: `POST /conversations/{id}/typing` with a body, or model a `typing` sub-resource with a TTL. The principle is: prefer resources/verbs; allow an explicit action-`POST` when a resource mapping would be contrived — and document it as a deliberate exception.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A product manager asks for an endpoint that returns **"the full conversation with all messages, all members, and read receipts"** in one call, because the client wants to render a screen in a single request. 
> Analyze the tradeoffs: is this a resource or a composite/aggregation? What happens to caching, pagination, bandwidth, and N+1 as conversations grow to 10k messages? Propose a contract that keeps REST uniform while serving the client's need — consider a `GET /conversations/{id}` with embedded cursor-paginated messages + `members` reference, or a purpose-built "renders" endpoint (`GET /conversations/{id}/view`). Justify which and when. Address: consistency of member/message data, payload size, and how versioning would treat such an endpoint.

---
> [!info] Next
> [[API Versioning]] · Back to [[Software Architecture Roadmap]]
