---
title: "API Design"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Backend Architecture]]"
  - "[[Error Handling]]"
related:
  - "[[REST]]"
  - "[[API Versioning]]"
  - "[[Idempotency]]"
  - "[[Pagination]]"
tags:
  - concept
  - api
---

# API Design

> [!abstract] One-line summary
> An API is a **contract** between a producer and its consumers — the discipline of designing that contract so it is predictable, unambiguous, hard to misuse, and safe to evolve.

## Definition

API design is the practice of defining the *external boundary* of a system: the shapes of the requests and responses, the semantics of each operation, the error model, and the rules for how the interface may change over time. It is about **consumers first**: an API succeeds when someone else can integrate against it correctly with minimal guesswork and without depending on the producer's internal implementation.

## Why It Exists

Before deliberate API design, integrating systems meant reading source, asking the author, and copy-pasting calls that worked "for that one case." That breaks the moment there is more than one consumer. The **pain it solves**: inconsistency (every endpoint shaped differently), ambiguity (does this return `null` or 404?), hidden coupling (clients depend on internals), and fear of change (you can't fix a bug without breaking someone). The cost of a bad contract is paid forever, by every future consumer — so it's worth getting right up front.

## Mental Model

Think of an API as a **bank's teller window** — or better, an **ATM protocol**. The consumer inserts a card and requests an operation (`Withdraw`). The machine responds with either a definite success, a definite failure, or *no answer at all* (timeout). A good API is like a good ATM protocol: the set of allowed operations is small and documented, each operation has a clear outcome, retrying is safe (you don't get double-withdrawn), and the machine never reveals its vault internals.

Another mental model: an API is a **promise**. "If you call me correctly, I will do exactly this and tell you the outcome." Design is the art of writing promises that are specific, honest, and few.

## How It Works

The design process decomposes into a few interlocking decisions:

### 1. Contract before code
Write the contract (OpenAPI/Swagger) first. It becomes the interface both sides build against. Producers and consumers agree on it, tests check it, mocks derive from it.

### 2. Resource-oriented model
Model the domain as **nouns/resources** (`conversation`, `message`, `membership`) and a fixed set of **verbs/actions** against them. Most mutations are "create/read/update/delete" of a resource. Odd actions (`send`, `leave`, `typing`) get modeled deliberately — see [[REST]].

### 3. Uniform conventions
Consistency beats cleverness:
- Consistent URL casing (`/messages` not `/Messages` or `/msgs`).
- Consistent error envelope.
- Consistent date format (RFC 3339/ISO-8601 UTC).
- Consistent pagination params.
- Consistent success shapes (`{data: ...}`) or bare resources — pick one and keep it.

### 4. Semantics of each operation
For every endpoint you must pin down:
- **Idempotency** — is retrying the same request safe? (see [[Idempotency]])
- **Status codes** — success `2xx`, client error `4xx`, server error `5xx`.
- **Side effects** — does `GET` mutate? (It must not.)
- **What "success" means** — created? accepted (async)? no content?

### 5. Error design
Errors are a first-class part of the contract. A good error gives the caller: a stable machine-readable code, a human message, and a way to fix it.

```json
{
  "error": {
    "code": "INSUFFICIENT_PERMISSION",
    "message": "You must be a member of this conversation to read messages.",
    "retryable": false
  }
}
```

### 6. Versioning
Because consumers depend on the contract, you must be able to change it. Decide additive-by-default and a versioning strategy — see [[API Versioning]].

### 7. The default is: more REST-y, fewer endpoints, first-class errors.

```mermaid
flowchart LR
    R[Requirement] --> M[Model resources & verbs]
    M --> N[Naming + conventions]
    N --> S[Specify semantics per op]
    S --> E[Error model]
    E --> V[Versioning policy]
    V --> D[OpenAPI doc]
    D --> C[Contract tests]
    C --> P[Publish & monitor]
```

## Example

**Chat app — "send a message" is the recurring case.**
Naive design:

```
POST /send   body: {text}   → {ok:true}
```

Bad: verb in URL, no resource identity, vague response, no idempotency, no status clarity.

Good design:

```
POST /conversations/{id}/messages
body: {text, client_msg_id}
→ 201 Created, Location: /conversations/{id}/messages/{mid}
```

The `client_msg_id` is the **idempotency key**: a client-generated UUID so a retry (network timeout) returns the same message instead of duplicating it. The semantics are unambiguous: created vs not, where the resource lives, and safe retries.

## Code Example

A contract-first slice in Python/FastAPI:

```python
from uuid import uuid4
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field

app = FastAPI()

class SendMessage(BaseModel):
    text: str = Field(..., min_length=1, max_length=4000)
    client_msg_id: uuid4.__class__ = Field(...)  # idempotency key

messages = {}

@app.post("/conversations/{cid}/messages", status_code=status.HTTP_201_CREATED)
def send(cid: str, body: SendMessage):
    if cid not in {"general", "random"}:
        raise HTTPException(404, "conversation not found")
    # idempotent: if this client_msg_id was already processed, return the same resource
    for mid, m in messages.items():
        if m["client_msg_id"] == body.client_msg_id and m["v_id"] == cid:
            return messages[mid]  # replayed → same resource
    mid = str(uuid4())
    messages[mid] = {"id": mid, "v_id": cid,
                     "client_msg_id": body.client_msg_id, "text": body.text}
    return messages[mid]
```

**TypeScript** consumer view — the contract as a typed client:

```ts
type SendMessageInput = { text: string; client_msg_id: string };

const send = async (conversationId: string, input: SendMessageInput) => {
  const res = await fetch(`/api/v1/conversations/${conversationId}/messages`, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify(input),
  });
  if (res.status === 201) return await res.json();
  const err = await res.json();
  throw new ApiError(err.error.code, err.error.message, err.error.retryable);
};
```

## Architecture Example

The API sits as the **only entrance** to the system. Everything internal (services, DB) is invisible; the contract is the surface. Consumers (mobile app, web, a webhook integration, internal microservices) all speak to the same boundary.

```mermaid
flowchart LR
    subgraph Consumers
        Mobile[Mobile client]
        Web[Web client]
        Partner[Partner integration]
    end
    Gateway[API Gateway / Contract]
    SVC[Service layer]
    DB[(DB)]
    Mobile & Web & Partner --> Gateway --> SVC --> DB
    Gateway -. OpenAPI contract -> Consumers
```

## Tradeoffs

- **Designing for consumers vs ease of implementation:** consumers-first often means more endpoints and richer semantics, costing producer effort.
- **Specific semantics vs generic endpoints:** generic `POST /execute` is easy to build but impossible to reason about; specific is safer.
- **Few, powerful verbs vs many narrow verbs:** the middle road is a small verb set with clear semantics.
- **Consistency vs flexibility:** conventions constrain you but remove surprise.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Upfront design pays down integration cost later |
| Complexity | Medium | Naming and semantics are hard to get right |
| Performance | Neutral | Design can be fast; perf is separate |
| Scalability | Neutral | Depends on implementation |
| Reliability | High | A clear contract reduces failure modes |
| Security | Medium | Well-scoped endpoints are easier to secure |
| Operational burden | Medium | OpenAPI + tests are ongoing upkeep |
| Dev experience | High | Good contracts are a joy to consume |

## Common Mistakes

- **The database is the API** — exposing tables/columns directly; clients couple to internals.
- **Verb-in-URL** (`/getUser`, `/updateStatus`) instead of HTTP verbs + resources.
- **2xx for everything** — returning 200 with `{error:...}` bodies; clients can't branch correctly.
- **Changing behavior silently** — returning different shapes in the same version.
- **Inconsistent error envelope** — every endpoint a different shape.
- **No idempotency on payment/message-ish mutations** — retries duplicate side effects.
- **Designing in a vacuum** — never asking the actual consumer.
- **Big-Bang contract** — designing for every hypothetical need instead of today's.

## When To Use

- Any time software exposes capabilities to another program (or front-end).
- When you need a stable boundary between teams/units/services.
- When you want the contract to be testable, mockable, and versioned.

## When NOT To Use

- For **internal implementation details** (layer-to-layer calls) — model internally differently, not as HTTP APIs.
- When an **event-driven push** (webhook/stream) is genuinely more natural — see [[Event-Driven APIs]].
- For low-latency internal RPC where a framework like gRPC fits — see [[gRPC Concepts]].
- When a real-time connection (WebSocket) is required for chatty live updates — see [[WebSockets API]].

## Related Concepts
[[REST]] · [[API Versioning]] · [[Idempotency]] · [[Pagination]] · [[Rate Limiting]] · [[API Security]] · [[Error Handling]] · [[Contract Testing]]

## Case Study

The chat app's `POST /conversations/{id}/messages` endpoint is the litmus test of the whole API design philosophy. Early versions returned `200 {"ok":true}` and let mobile clients duplicate messages when a timeout caused a blind retry. The redesign:

1. Modeled messages as **resources** (`POST .../messages` → `201` + `Location`).
2. Added a **client-generated idempotency key** (`client_msg_id`) so retries are safe.
3. Defined a **stable error envelope** so clients could distinguish "not a member" (403) from "conversation gone" (404) from "try again" (503 retryable).
4. Put the whole thing behind **cursor pagination** so reading a busy channel doesn't break.

The mobile team could integrate against the OpenAPI doc without talking to the backend team. That is the win.

## Explain It Yourself
> Without looking at the note, explain: "Why is an API called a contract, and what two obligations does it create?" Then explain why a documented, versioned API is a team multiplier.

## Common Wrong Mental Models
- **Wrong:** "An API is just the endpoints I expose."
  **Correct:** An API is a **contract** — a binding agreement between producer and consumers. It creates obligations on both sides, not just a list of routes.
- **Wrong:** "API design is only about the backend team."
  **Correct:** A good API is designed for its **consumers** (mobile, web, other services). It's a product with a UX, not an internal implementation detail.
- **Wrong:** "Breaking changes are fine if I tell the team."
  **Correct:** Consumers depend on the contract. Breaking changes need **versioning** and a migration path (see [[API Versioning]]).
- **Wrong:** "Documentation is optional."
  **Correct:** A documented contract (e.g., OpenAPI) lets consumers integrate without talking to the backend team — a huge multiplier.

## Scenarios

### Scenario 1: "A consumer depends on an internal field"
**Situation:** A client reads a field that's an implementation detail.

**Reasoning:** The consumer violated the contract (depending on internals), which couples them to your implementation.

**What you'd do:** Document the public contract clearly; don't expose internals; version changes. Consumers should depend only on the documented interface.

### Scenario 2: "I need to change an endpoint's behavior"
**Situation:** A breaking change is needed.

**Reasoning:** Consumers depend on the current contract.

**What you'd do:** Add a **versioned** endpoint (or additive change) and a migration path, rather than breaking existing consumers. See [[API Versioning]].

### Scenario 3: "The mobile team can't integrate without asking questions"
**Situation:** Integration requires back-and-forth.

**Reasoning:** The API isn't documented as a contract.

**What you'd do:** Provide an OpenAPI spec so consumers can integrate against the doc independently.

## Progressive Exercises
1. **Beginner:** Write an OpenAPI spec for a simple resource (users).
2. **Intermediate:** Design an API contract for a chat app (messages, rooms) with clear semantics.
3. **Advanced:** Introduce a versioned breaking change and design the migration path.
4. **Engineering:** Design an API as a product: contract, versioning, error model, pagination, and documentation — for external consumers.

## Reasoning Quiz
<details>
<summary>1. Why is an API called a contract, and what two obligations does it create?</summary>
It's a binding agreement between producer and consumers. The producer owes stability + predictable semantics; consumers owe not to depend on internal implementation details. Both honor the documented interface.
</details>

<details>
<summary>2. Why is API design a product concern, not just backend?</summary>
Because the API is the interface consumers (mobile, web, other services) build against. Its UX — naming, semantics, errors, docs — determines how easily others integrate.
</details>

<details>
<summary>3. What's the risk of a consumer depending on an internal field?</summary>
It couples them to your implementation, so any internal change breaks them. Consumers should depend only on the documented public contract.
</details>

<details>
<summary>4. Why does a documented contract multiply a team?</summary>
Consumers can integrate against the doc (e.g., OpenAPI) without talking to the backend team, enabling parallel work and self-service integration.
</details>

## Quiz

<details>
<summary>1. Why is an API called a "contract"? What two obligations does it create?</summary>

Because it's a binding agreement between producer and consumers. The producer owes **stability + predictable semantics**; consumers owe **not to depend on internal implementation details**. Both sides honor the same, documented interface.

</details>

<details>
<summary>2. Your mobile chat app sends a message, the request times out, and the client blindly retries. What's the risk, and how do you fix it?</summary>

The risk is a **duplicate message**. Fix it with an **idempotency key** — a client-generated `client_msg_id` — that the server dedupes on; the retry returns the same resource (same message id) instead of creating a new one.

</details>

<details>
<summary>3. Which is better and why: `POST /getMessages` or `GET /conversations/{id}/messages`?</summary>

The second. It uses the standard HTTP verb `GET` (safe, cacheable, no side effects) on a **resource**, keeping URLs noun-based and semantics discoverable. `POST /getMessages` is a verb-in-URL anti-pattern that breaks consistency and tooling (caching, proxies).

</details>

<details>
<summary>4. Your endpoint returns `200` for a failed request with `{"ok":false}` in the body. Why is this a problem?</summary>

The client can't branch on **status code**. It has to parse every body to detect errors, and proxies/monitoring can't see failures. Use real 4xx/5xx codes and keep success/failure visible in the transport layer.

</details>

<details>
<summary>5. Why "design with consumers first" rather than "design from my tables"?</summary>

The tables are **implementation**; consumers need **behavior and shapes**. Exposing tables couples clients to internals, so internal refactors break them. Consumers-first design yields an interface that stays stable while internals evolve freely.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The product wants `POST /conversations/{id}/messages` to also support **scheduled send**, **edit**, **delete-for-everyone**, and **reply-to** — and a partner wants to push messages into a conversation *from their system*. 
> Design the minimal set of endpoints, verbs, status codes, idempotency and error-model rules for all of these, as a written contract. State explicitly what is a resource vs an action, what is idempotent, what is additive-safe, and what breaks the existing version. Consider: editing is not idempotent in the natural language sense — how do you make concurrent edits safe? How do you represent "delete-for-everyone" vs "edit" when they collide? What does the partner's inbound push look like — is it a different contract (webhook-in / API-out)? Write the reasoning, not just the endpoints.

---
> [!info] Next
> [[REST]] · Back to [[Software Architecture Roadmap]]
