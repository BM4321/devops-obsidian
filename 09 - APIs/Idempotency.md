---
title: "Idempotency"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[HTTP]]"
  - "[[Transactions]]"
related:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[Distributed Systems Fundamentals]]"
tags:
  - concept
  - api
---

# Idempotency

> [!abstract] One-line summary
> Idempotency is the guarantee that applying an operation **once or many times has the same result** — the property that makes network retries safe, which is the single most important correctness concern in a distributed system.

## Definition

An operation is **idempotent** if performing it multiple times produces the same effect as performing it once. In APIs: a `DELETE` is naturally idempotent (deleting a missing resource is fine); `GET` and `PUT` are idempotent; `POST` (create) and `PATCH` (partial/opaque updates) are **not** by default. For non-idempotent operations, you add an **idempotency key** — a client-supplied token that lets the server recognize a retry and return the original result instead of repeating the effect.

## Why It Exists

Networks are unreliable: requests time out, connections drop, load balancers retry, mobile apps resend on a flaky signal. The client often **cannot tell** whether a request reached the server and was processed, or never arrived. Without idempotency, a blind retry of `POST /pay` or `POST /messages` causes **double charges** and **duplicate messages**. Idempotency converts "I don't know if it happened" into "I can safely ask again and get the same answer."

## Mental Model

Think of a **room light switch and a "submit order" button**:
- A light switch is idempotent: flip it on three times, the light is still on — same result.
- A "submit order" button is not: click it three times and you might get three orders.

Idempotency keys are like a **receipt number**: you hand the cashier your key; if your retry brings the same receipt, the cashier says "you already paid, here's your receipt" rather than charging you again.

## How It Works

### Safe vs idempotent (distinct!)
- **Safe:** no side effects (read-only). `GET`, `HEAD`, `OPTIONS`.
- **Idempotent:** same effect if repeated. `GET`, `PUT`, `DELETE` (deleting something already gone is still "deleted").
- **Neither:** `POST` (create) and `PATCH` (partial update) — can duplicate or double-apply unless guarded.

### The idempotency-key pattern
1. Client generates a unique key (UUID) per *logical* operation and sends it in a header (`Idempotency-Key`) or in the body (`client_msg_id`).
2. Server checks: has this key been seen? 
   - **No** → perform the operation, store `key → response`, return it.
   - **Yes** → don't redo; return the **stored response**.
3. Storage must be **atomic/transactional** with the effect (same transaction) so a crash between "did the work" and "stored the key" can't cause a duplicate.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as KeyStore
    C->>A: POST /messages {client_msg_id: "abc-123"}
    A->>DB: INSERT key abc-123 (atomic with message row)
    A-->>C: 201 {id: 7, text}
    C->>A: retry POST same key (timeout was ambiguous)
    A->>DB: SELECT key abc-123 → found
    A-->>C: 201 {id: 7, text}  (same response, no duplicate)
```

### Concurrency
Two simultaneous requests with the same key must yield one result, not two. Solve with a **unique constraint** on the key and catch the conflict, or use a lock/atomic `INSERT`. The window is narrow but real — this is what turns idempotency from "a nice header" into "hard."

## Example

Chat app: `POST /conversations/{id}/messages` is **not** idempotent (creates). We make it idempotent with a `client_msg_id`:

```
Client sends:  POST /conversations/42/messages  {text:"hi", client_msg_id:"uuid-1"}
→ 201 {message_id: 77}

Network drop → client retries the SAME payload.
Server sees client_msg_id="uuid-1" already stored → returns {message_id: 77}, does NOT insert again.
```

The user never sees "hi" twice.

## Code Example

Python/FastAPI — idempotent message send with atomic dedupe:

```python
from uuid import uuid4
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()
sent = {}  # key -> message_id  (in production: DB unique index + atomic insert)

class SendMessage(BaseModel):
    text: str
    client_msg_id: str  # idempotency key

@app.post("/conversations/{cid}/messages", status_code=201)
def send(cid: str, body: SendMessage):
    key = body.client_msg_id
    if key in sent:
        return {"message_id": sent[key]}  # replay → same result
    mid = str(uuid4())
    # real impl: INSERT ... ON CONFLICT (client_msg_id) DO NOTHING inside a txn
    sent[key] = mid
    return {"message_id": mid}
```

Note the production requirement: the dedupe must be **atomic with the insert** (unique index on `client_msg_id`, `INSERT ... ON CONFLICT`) so two concurrent identical requests can't both pass the `if key in sent` check.

TypeScript — retry wrapper honoring the key:

```ts
type Res = { status: number; body: any };

async function sendWithRetry(text: string): Promise<Res> {
  const client_msg_id = crypto.randomUUID(); // one key per logical message
  let res: Res;
  for (let attempt = 0; attempt < 3; attempt++) {
    res = await fetch(`/conversations/42/messages`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ text, client_msg_id }), // same key on retry!
    });
    if (res.status !== 429 && res.status < 500) return res; // terminal
    await new Promise((r) => setTimeout(r, 2 ** attempt * 100)); // backoff
  }
  return res!;
}
```

## Architecture Example

Idempotency keys need **shared, atomic storage** — because in a distributed system the retry may hit a *different* node:

```mermaid
flowchart LR
    C[Client] -->|retry with same key| LB[Load balancer]
    LB --> S1[API node 1]
    LB --> S2[API node 2]
    S1 & S2 --> DB[(DB: idempotency table<br/>unique key constraint)]
```

If the key store were in-memory per-node, node 2 wouldn't know node 1 already handled the key → duplicate. So the store must be the shared DB (or Redis with `SETNX`), not node-local state.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | A key column + atomic insert |
| Complexity | Medium | Atomicity/concurrency is the hard part |
| Performance | Low impact | One unique-index lookup |
| Scalability | Neutral | Shared store is a dependency |
| Reliability | High | Retries become safe — huge win |
| Security | Neutral | Keys must be validated/unique |
| Operational burden | Medium | Cleanup of stale keys |
| Dev experience | High | Safe retries make clients simpler |

- **Key storage & cleanup:** idempotency records need a TTL/cleanup or the table grows forever.
- **Narrowness vs broadness:** some teams make *every* POST idempotent; others only money/message-worthy. Broad = safer but more plumbing.

## Common Mistakes

- **In-memory key store** — node-local, breaks under multi-node/retry-to-another-node.
- **Not atomic** — "check key, then insert" without a unique constraint → concurrent duplicates slip through.
- **Client regenerating the key on retry** — each retry must send the *same* key, else it's a new operation.
- **Only handling duplicate *requests*, not the timeout ambiguity** — the key must be stable across the whole logical attempt.
- **Making `DELETE` re-return errors** — `DELETE` of a missing resource should still succeed (idempotent).
- **Confusing safe with idempotent** — safe (GET) is also idempotent, but idempotent doesn't mean safe.
- **Forgetting idempotency on payment/message-critical endpoints** — the ones that actually matter.

## When To Use

- **Every non-idempotent mutation** a client might retry: message send, payments, order placement, file uploads.
- Any endpoint that creates resources or has money/user-visible side effects.
- Distributed/retrying clients (mobile, flaky networks, webhooks consumers).

## When NOT To Use

- Pure reads (`GET`) — already safe/idempotent.
- Logs/telemetry where duplicates are acceptable (best-effort counters).
- Where the "operation" is naturally idempotent (full-replace `PUT` with the same body) — no key needed.
- In a tightly-coupled, same-process, no-retry internal call where duplication is impossible by construction.

## Related Concepts
[[REST]] · [[API Design]] · [[Transactions]] · [[Distributed Systems Fundamentals]] · [[Rate Limiting]] · [[Error Handling]] · [[Message Queues]]

## Case Study

The chat app's **message send** is the canonical idempotency case. When a mobile user hit "Send" on a weak signal, the client timed out and retried — and the app showed **"hi" twice**, confusing everyone. Fix:

1. Client generates a `client_msg_id` (UUID) per logical message and sends it in the body.
2. Server's `POST /conversations/{id}/messages` uses `INSERT ... ON CONFLICT (client_msg_id) DO NOTHING` inside a transaction, so concurrent identical retries collapse to one row.
3. The response returns the **same** `message_id` on replay, so the client reconciles the UI without a duplicate.

Later the same pattern was reused for payment in a sibling service — identical design, $0 double-charge. That's why idempotency is non-negotiable in the roadmap.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between 'safe' and 'idempotent', and why does idempotency matter for retries?" Then explain why an in-memory idempotency store fails in a multi-node deployment.

## Common Wrong Mental Models
- **Wrong:** "Safe and idempotent are the same thing."
  **Correct:** **Safe** = no side effects (a read, e.g., GET). **Idempotent** = repeating has the same effect as doing once (e.g., PUT/DELETE). GET is both; PUT/DELETE are idempotent but not safe; POST/PATCH are neither unless guarded.
- **Wrong:** "Idempotency is only about HTTP methods."
  **Correct:** It's a general property of operations. Even POST can be made idempotent with an **idempotency key** — essential for payments, orders, and any retried side effect.
- **Wrong:** "An in-memory idempotency store is fine."
  **Correct:** In a multi-node deployment, each node has its own memory — a retry hitting a different node bypasses the dedup. The store must be **shared** (e.g., Redis/DB) and atomic.
- **Wrong:** "Idempotency is a nice-to-have."
  **Correct:** It's non-negotiable for any operation that can be retried and has a side effect (payments, orders) — a retry without it causes duplicates and double-charges.

## Scenarios

### Scenario 1: "A retry caused a double charge"
**Situation:** A client retried a payment after a timeout; the user was charged twice.

**Reasoning:** POST is non-idempotent; the retry repeated the side effect.

**What you'd do:** Use an **idempotency key** — the client sends a unique key; the server dedupes (stores the key + result, returns the same result on retry). See the Case Study above.

### Scenario 2: "A retry hit a different server and duplicated"
**Situation:** A multi-node deployment; a retry bypassed the dedup.

**Reasoning:** The idempotency store was in-memory (per-node), so a different node didn't know about the first request.

**What you'd do:** Use a **shared, atomic** idempotency store (Redis/DB) so all nodes dedupe consistently.

### Scenario 3: "A client retries a DELETE"
**Situation:** DELETE is retried.

**Reasoning:** DELETE is idempotent — deleting a non-existent resource is still "success" (or a consistent 404). No duplicate side effect.

**What you'd do:** Nothing special — DELETE's idempotency makes retries safe.

## Progressive Exercises
1. **Beginner:** Classify HTTP methods as safe/idempotent/neither.
2. **Intermediate:** Implement an idempotency key for a POST endpoint (store key + result, dedupe on retry).
3. **Advanced:** Reproduce the multi-node failure (in-memory store) and fix with a shared store.
4. **Engineering:** Design idempotency for a payment/order API, including key generation, storage, and retry semantics.

## Reasoning Quiz
<details>
<summary>1. Distinguish safe from idempotent, with an HTTP verb for each.</summary>
Safe = no side effects (GET). Idempotent = repeating has the same effect as once (PUT/DELETE). GET is both; PUT/DELETE are idempotent but not safe; POST/PATCH are neither unless guarded.
</details>

<details>
<summary>2. Why can't an in-memory idempotency store work in a multi-node deployment?</summary>
Each node has its own memory; a retry hitting a different node bypasses the dedup. The store must be shared (Redis/DB) and atomic so all nodes dedupe consistently.
</details>

<details>
<summary>3. How do you make a POST idempotent?</summary>
With an idempotency key — the client sends a unique key; the server stores the key + result and returns the same result on retry, preventing duplicate side effects.
</details>

<details>
<summary>4. Why is idempotency non-negotiable for payments/orders?</summary>
These operations have irreversible side effects and are retried on timeouts. Without idempotency, a retry causes duplicates and double-charges.
</details>

## Quiz

<details>
<summary>1. Distinguish "safe" from "idempotent." Give an HTTP verb for each.</summary>
**Safe** = no side effects (a read). **Idempotent** = repeating has the same effect as doing once. `GET` is safe (and idempotent); `PUT`/`DELETE` are idempotent but not safe; `POST` and `PATCH` are neither (unless guarded).

</details>

<details>
<summary>2. Why can't an in-memory idempotency store work in a multi-node deployment?</summary>
Because a retry may be routed to a **different node** than the one that first processed the request. Node 2 wouldn't have the key, so it would duplicate the operation. The store must be **shared and durable** (DB or Redis with atomic set).

</details>

<details>
<summary>3. The client sends a message, gets a timeout, and retries — but it generates a *new* `client_msg_id`. What happens and what's the correct behavior?</summary>
A new key means the server treats it as a **brand-new logical operation** → duplicate message. The client must **reuse the same key** across retries of the same logical action, so the server recognizes it as a replay.

</details>

<details>
<summary>4. Why must key-check + perform be atomic?</summary>
If "check key, then insert" is two steps, two concurrent requests with the same key can both pass the check before either inserts → both perform the effect. A **unique constraint / atomic upsert** makes the whole thing safe under concurrency.

</details>

<details>
<summary>5. Is `DELETE /conversations/42` idempotent if it returns 404 when 42 doesn't exist? Should you fix it?</summary>
It's **idempotent** — deleting a nonexistent resource still yields "deleted" as the outcome. Returning 404 is correct (it tells you the resource doesn't exist now) and the retry is safe; you should **not** redesign it to re-create. Idempotency ≠ always-200.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Design idempotency for a **message that can be both sent and *edited*** in the chat app. An edit (`PATCH /messages/{id}`) is not idempotent in the natural sense — what does "repeat edit" mean? 
> Design an idempotency scheme that covers: (a) concurrent duplicate *sends* (two devices double-tap), (b) a client that edits then a flaky retry re-edits to the **same** text (must be dedup), and (c) an edit retry that arrives *after* a *newer* edit — how do you avoid clobbering? Consider using `client_msg_id` + an edit **sequence/version number**, where a stale retry carries a lower sequence and is ignored rather than applied. Write the contract (headers/body, which fields make the key, what's stored, the atomicity mechanism) and the edge cases you must handle.

---
> [!info] Next
> [[Rate Limiting]] · Back to [[Software Architecture Roadmap]]
