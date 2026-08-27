---
title: "Idempotency"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Retries and Timeouts]]"
  - "[[Exactly-Once Delivery]]"
related:
  - "[[Retries and Timeouts]]"
  - "[[Exactly-Once Delivery]]"
  - "[[Event-Driven Architecture]]"
  - "[[Message Queues]]"
tags:
  - concept
  - distributed-systems
---

# Idempotency

> [!abstract] One-line summary
> An operation is **idempotent** if performing it multiple times has the same effect as performing it once — and it is the **backbone of distributed correctness** because networks and brokers redeliver, retries happen, and without idempotency every retry causes a duplicate side effect.

## Definition
An operation is **idempotent** if **repeating it produces the same result as doing it once**. For example, `DELETE /messages/42` is idempotent (deleting an already-deleted message is fine); `POST /messages` is *not* idempotent (each POST creates a new message). In distributed systems, idempotency is achieved by **making side effects keyed to a dedupe key**, so that duplicate deliveries are recognized and applied only once.

## Why It Exists
The physical reality: networks drop, delay, and duplicate messages; clients **retry**; queues **redeliver** at-least-once; event replays re-send. If an operation has a side effect (deduct balance, send email, insert a row), every retry/replay would **duplicate that side effect** — a bug. Idempotency is what makes **retries safe** (see [[Retries and Timeouts]]) and what lets at-least-once delivery approximate exactly-once (see [[Exactly-Once Delivery]]). It exists because *you cannot prevent retries* — you can only make them harmless.

## Mental Model
**A waiter who can't remember if they placed your order.** The kitchen doesn't trust the waiter's memory, so every order carries an **order number**. The kitchen keeps a list of already-seen order numbers. If the waiter comes back with order #42 again (maybe he misdelivered the first, maybe he's just forgetful), the kitchen checks: "seen 42? then I already cooked it — tell him it's ready." No second dish cooked. The order number is the **dedupe key**; the kitchen's list is the **idempotency store**.

## How It Works

### The recipe: dedupe key + a store
1. Client generates a **unique key** (e.g., UUID) for the operation and sends it with the request.
2. The server records `(key → result)` in a **dedupe store** before or as it performs the operation.
3. If the key is **already present**, the server returns the **stored result** without re-running the operation.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Dedupe store
    C->>S: POST /charge idempotency-key=K
    S->>D: does K exist?
    alt not seen
        D-->>S: no
        S->>S: perform operation (side effect)
        S->>D: store K -> result
        S-->>C: 201 result
    else seen
        D-->>S: yes (result R)
        S-->>C: 200 R  # no new side effect
    end
```

### Key properties
- The **key** must be stable across retries (generated once by the client, reused on retry).
- The **dedupe check-and-store must be atomic** (compare-and-set / unique constraint) — otherwise two concurrent retries both pass the check and both apply (the classic race).
- A **unique DB constraint** on the key is the simplest robust implementation.

### Idempotent operations vs idempotency keys
- Some operations are *naturally* idempotent: `set x = 5`, `DELETE`, id-based updates. These don't need a key.
- *Non-idempotent* operations (increment, append, charge, enqueue, send) **need** a dedupe key.

## Example
The chat app's **"redeem a gift code"** operation deducts a balance and grants an item. If the client retries after a timeout, without idempotency the user would be charged twice. The app makes the operation keyed by `gift-redemption-id`, so the retry is recognized and the item is granted only once.

## Code Example
Idempotent charge with a unique-key guard:

```python
import uuid, json
import redis, psycopg2

def redeem(code, user_id):
    key = f"redeem:{user_id}:{code}"
    # atomic idempotency guard on a unique column:
    try:
        db.execute(
            "INSERT INTO redemptions (id, user_id, code, status) VALUES (%s,%s,%s,'granted')"
            " ON CONFLICT DO NOTHING", (key, user_id, code))
        if db.rowcount == 0:
            return ("already", read_status(key))   # duplicate -> no side effect
        grant_item(user_id, code)                   # side effect, once
        return ("granted", None)
    except Exception:
        # unique constraint ensures only one INSERT wins even under concurrency
        raise
```

The unique key is the idempotency store; the `ON CONFLICT DO NOTHING`/unique constraint makes the check-and-insert atomic, so concurrent retries can't both pass.

## Architecture Example
```mermaid
flowchart TB
    C[Client] -->|key K| GW[API]
    GW -->|check K| DB[(Dedupe store, unique on K)]
    DB -->|exists?| GW
    GW -->|perform once| Svc[Side-effect service]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Correctness | Backbone | Makes retries/replay safe |
| Complexity | Low-medium | A dedupe key + unique store |
| Storage | Some cost | Store keys + results (with retention) |
| Concurrency | Must be atomic | Unique constraint/CAS to avoid double-pass |
| Recovery | Needs TTL/cleanup | Keys grow if never expired |

## Common Mistakes
- **Non-atomic check-then-act** → two concurrent retries both pass and double-apply.
- Key generated **per retry** instead of once → each retry looks like a new op.
- Forgetting that **reads/GETs** and some writes are naturally idempotent and don't need keys.
- Not expiring dedupe keys → unbounded store growth.
- Assuming the *database's* idempotency is enough — the dedupe must cover the **whole side effect**, including external calls.
- Thinking idempotency equals **exactly-once** (it's at-least-once + dedupe, which approximates it; see [[Exactly-Once Delivery]]).

## When To Use
- Any operation with a **side effect** that can be retried or redelivered (charges, sends, inserts, increments).
- **Consumers** of queues/events (redelivery) and **APIs** that clients retry.
- Payment APIs, notification sends, message persistence — anywhere a duplicate is visible/costly.

## When NOT To Use
- Naturally idempotent operations (`SET`, `DELETE`) — adding keys is pointless.
- Read-only operations (already safe).
- Where a duplicate is harmless or invisible (e.g., an analytics counter with accepted loss).

## Related Concepts
[[Retries and Timeouts]] · [[Exactly-Once Delivery]] · [[Event-Driven Architecture]] · [[Message Queues]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app's **message-send** endpoint accepts an `idempotency-key` = the client-generated message ID. The server does `INSERT ... ON CONFLICT (id) DO NOTHING` into the messages table. If the client retries after a timeout, the insert is a no-op and the server returns the original message. The **notification consumer** also dedupes by message ID (via the outbox/DLQ), so redelivery from Kafka never double-notifies. Idempotency is applied at *both* the API and the consumer, because both are subject to redelivery.

## Quiz
<details>
<summary>Answer</summary>
Idempotent means repeating it has the same effect as doing it once. The recipe: attach a **stable dedupe key** and **atomically** record the operation by that key before/with the side effect; on a duplicate key, return the stored result without re-applying. The atomicity (unique constraint/CAS) is essential to stop concurrent retries both passing the check.
</details>

<details>
<summary>Answer</summary>
At-least-once may redeliver a message, so a naive consumer would double-apply the side effect. Idempotency means the second delivery is recognized (dedupe key) and has no effect — so the net observable effect is as if it happened once. This approximates exactly-once without the impossible guarantee.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A teammate wants to make the "redeem gift code" operation idempotent by checking a Redis key with `SETNX` (set-if-not-exists) to decide whether to proceed. Explain the flaw under concurrent retries and Redis failover, and design an idempotency implementation that is truly correct across retries and crashes.

<details>
<summary>Answer</summary>
A bare `SETNX` on the key is **non-atomic with the side effect** and not durable: (1) `check-then-act` between Redis and the DB can race — two concurrent retries may both SETNX-pass and both grant; (2) Redis isn't the source of truth and can lose the key on failover → duplicate grants. Correct design: make the **durability in the data store** — use a **unique constraint** on `idempotency_key` in the transactional DB, and do the INSERT with `ON CONFLICT DO NOTHING` as part of the same transaction that performs the grant. The unique index is the idempotency store; it's atomic and durable, so concurrent retries can't both pass and a crash can't cause a missed duplicate. Redis could be a *cache* in front, but the DB constraint is the authoritative guard. Also keep the key stable and expire/clean old keys.
</details>

## Further Reading
- Stripe's idempotency docs — a canonical implementation.
- Kleppmann, *DDIA* — idempotency and retries in messaging.

---

> **Note:** Idempotency is the single most important correctness primitive in distributed systems — master it before attempting [[Exactly-Once Delivery]].

---
> [!info] Next
> [[At-Least-Once Delivery]] · Back to [[Software Architecture Roadmap]]
