---
title: "Event-Driven APIs"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[Message Queues]]"
related:
  - "[[API Design]]"
  - "[[Event-Driven Architecture]]"
  - "[[WebSockets API]]"
  - "[[Message Queues]]"
tags:
  - concept
  - api
  - events
---

# Event-Driven APIs

> [!abstract] One-line summary
> An event-driven API shifts from "client asks, server answers" (pull) to **"something happened — here's a notification"** (push), via **webhooks** (HTTP callback to a consumer URL) or **event streams** — the right style when consumers must react to changes without polling.

## Definition

Event-driven APIs invert the usual contract. Instead of the consumer calling an endpoint to pull state, the **producer** notifies the consumer when a domain event occurs (message sent, user joined, payment succeeded). The two common mechanisms: **webhooks** — the producer POSTs an event payload to a consumer-provided URL — and **event streams** — the consumer subscribes to a stream (a message queue or event log) and reads events.

## Why It Exists

Polling (asking "did anything change?") is wasteful, slow, and floods the API. When a system needs to *react* to changes — notify a user, update a feed, sync another service, trigger an external integration — a push model delivers the event **as it happens** with **no polling load**. Event-driven APIs also decouple producers from consumers: the producer doesn't need to know the consumers, and consumers can be added/removed independently. This is how the chat app notifies presence, typing, and integrates with other systems.

## Mental Model

REST is a **request**: "Give me X." A webhook is a **subscription to a newspaper**: "When anything happens, deliver it to my mailbox (URL)." An event stream is a **radio station**: everyone tuned in hears the same broadcast; you can tune in late (replay/offset) or leave anytime.

Producers and consumers are decoupled by an **event log/bus** in between — the producer just broadcasts; interested parties subscribe.

## How It Works

### 1. Webhooks (the common API case)
- Consumer registers a callback URL with the producer (and a secret to verify the producer).
- On a domain event, the producer **POSTs** an event payload (signed, so the consumer can verify it came from the producer) to that URL.
- Because the producer can't rely on the consumer's response, webhooks need **retries + idempotency** — the consumer may receive the event more than once.

```
Producer:  POST https://consumer.example.com/hooks/message
           X-Signature: sha256=...
           {"event":"message.sent","id":77,"conversation_id":42,"text":"hi"}
```

Verification: the consumer verifies the **signature** (HMAC over the body with a shared secret) to be sure it's really the producer and the payload wasn't tampered with.

### 2. Event streams
- Consumers subscribe to a stream (message queue, Kafka topic, SSE channel) and **consume** events in order.
- Supports replay (read from an offset), multiple consumers, and durable delivery.
- Better for internal/fan-out scenarios or high volume.

```mermaid
flowchart LR
    Prod[Producer / Chat API] -->|publish event| Bus[(Event bus / stream)]
    Bus --> S1[Webhook consumer<br/>POST to URL]
    Bus --> S2[Stream consumer]
    Bus --> S3[Other service]
```

### 3. Delivery semantics
Events need clear **at-least-once** vs **exactly-once** semantics. Most systems give **at-least-once** and require consumers to be **idempotent** (see [[Idempotency]]) — processing the same event twice must be safe.

## Example

Chat app: a webhook lets a partner integration react when a message is posted:

```
Event: message.sent   {id, conversation_id, text, author}
Producer: POST https://partner.example.com/hooks/message-sent
   + X-Signature (HMAC-SHA256 of body with shared secret)
Consumer: verifies signature → performs its action → returns 200
On failure: producer retries with backoff; consumer uses idempotency key
```

## Code Example

Python — producing a signed webhook (FastAPI on the producer side):

```python
import hmac, hashlib, json
import requests
from fastapi import FastAPI

SECRET = b"shared-secret"
app = FastAPI()

def sign(body: bytes) -> str:
    return hmac.new(SECRET, body, hashlib.sha256).hexdigest()

@app.post("/conversations/{cid}/messages")
def on_message(cid: str, body: dict):
    payload = json.dumps({"event": "message.sent", "id": 77,
                          "conversation_id": cid, "text": body["text"]}).encode()
    headers = {"content-type": "application/json",
               "x-signature": sign(payload),
               "x-event-id": str(77)}     # idempotency key for consumer
    # producer-side retry with backoff, honoring consumer response
    for _ in range(3):
        r = requests.post("https://consumer.example.com/hooks/message-sent",
                          data=payload, headers=headers)
        if r.status_code < 300:
            break
    return {"ok": True}
```

**TypeScript** — consuming and verifying a webhook:

```ts
import { createHmac } from "crypto";

const SECRET = "myzmsecret";

export const handleWebhook = (req, res) => {
  const raw = JSON.stringify(req.body);
  const expected = createHmac("sha256", SECRET).update(raw).digest("hex");
  if (req.headers["x-signature"] !== expected) {
    return res.status(401).send("bad signature");
  }
  // idempotent: if this event.id already processed, return 200 and skip
  if (processed.has(req.headers["x-event"])) return res.sendStatus(200);
  processed.add(req.headers["x-event"]);
  // ...act on the event
  res.sendStatus(200);
};
```

## Architecture Example

The producer emits to an **event bus**, which fans out to both webhook subscribers and internal consumers — decoupling the chat API from whoever wants the events:

```mermaid
flowchart LR
    Chat[Chat API] -->|publish message.sent| Bus[Event bus / Redis pub-sub]
    Bus --> WH[Webhook dispatcher]
    WH -->|POST signed| Partner[Partner URL]
    Bus --> Svc[Notification service]
    Bus --> Feed[Activity feed service]
    Bus --> Audit[Audit log]
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Bus + retries + signature infra |
| Complexity | Medium-High | Delivery, ordering, idempotency |
| Performance | High for reactive | No polling, event-driven |
| Scalability | High | Decoupled consumers |
| Reliability | Medium | At-least-once + retries needed |
| Security | Medium | Webhook endpoints are attack surface (verify signatures) |
| Operational burden | High | Delivery monitoring, dead letters |
| Dev experience | Medium | Async is harder to reason about/test |

**Key tradeoffs:** at-least-once (safe, possible duplicates) vs exactly-once (costly). Ordering (many streams give per-key order only). Webhook delivery reliability depends on consumer availability — the producer must retry, and consumers must be idempotent.

## Common Mistakes

- **Webhooks without signature verification** → anyone can POST fake events to your consumer.
- **Consumers that aren't idempotent** → duplicate events cause double effects.
- **No retries / no dead-letter** → a downed consumer permanently loses events.
- **Relying on synchronous responses from webhook consumers** → the producer shouldn't block.
- **Using events for everything** (over-engineering) when a simple call suffices.
- **Assuming order** in a fan-out bus without a keyed ordering guarantee.

## When To Use

- Consumers must **react to changes** (external integrations, notifications, feeds).
- Async workflows that shouldn't block the API response.
- Multiple consumers need the same event (fan-out).
- Chat app: notifying presence, activity feeds, partner integrations, analytics.

## When NOT To Use

- Request/response you need an immediate synchronous answer to → REST.
- A single consumer that just needs the current state → a plain API call.
- When the consumer can't expose a webhook URL (behind a firewall) → SSE/polling or a queue-pull model.
- When you don't need real-time and infrequent is fine → polling is simpler.

## Related Concepts
[[Event-Driven Architecture]] · [[Message Queues]] · [[WebSockets API]] · [[Idempotency]] · [[API Security]] · [[Pub-Sub]] · [[Retries and Timeouts]]

## Case Study

The chat app wanted partners to react to message events without exposing them to polling or a persistent WebSocket. The solution: **webhooks**. When a message is sent, the chat service publishes a `message.sent` event to the bus; a dispatcher signs and POSTs it to the partner's registered URL.

Security: each webhook is HMAC-signed with a per-partner secret; the consumer verifies the signature. Reliability: producer retries with exponential backoff and a **dead-letter** queue for permanently failing consumers. Idempotency: each event carries an `event id`, and consumers must dedupe. The chat API itself stays **decoupled** — it never calls partners directly; it just publishes.

## Quiz

<details>
<summary>1. What's the difference between a webhook and an event stream?</summary>
A **webhook** is a one-way HTTP **POST from producer to a consumer-provided URL** (a point-to-point callback). An **event stream** is a shared **subscription channel** (queue/log) that multiple consumers can read with offsets — better for fan-out and durable consumption.

</details>

<details>
<summary>2. Why must a webhook consumer verify the producer's signature?</summary>
Because the consumer's URL is public and an attacker can POST arbitrary events to it. Verifying an **HMAC signature** over the body with a shared secret proves the event really came from the producer and wasn't tampered with — preventing fake triggers.

</details>

<details>
<summary>3. Why must webhook/event consumers be idempotent, and what mechanism guarantees that?</summary>
Delivery is **at-least-once**: retries, network duplication, or a consumer crash means the same event can be processed twice. Consumers must dedupe on an **event id / idempotency key** so a duplicate event has no double effect. See [[Idempotency]].

</details>

<details>
<summary>4. What should a producer do when a webhook delivery fails (consumer 500s or times out)?</summary>
**Retry with exponential backoff + jitter**, track deliveries, and after a retry budget move the event to a **dead-letter queue** for manual/inspection handling — rather than dropping or indefinitely retrying in a tight loop.

</details>

<details>
<summary>5. Your consumer is behind a strict firewall and can't accept inbound connections. Which event-driven option fits, and why?</summary>
A webhook won't work (it needs an inbound URL). Use an **event stream you pull from**, or **SSE (Server-Sent Events)** — a one-way push over an outbound connection — so your firewalled consumer can receive events without exposing a port.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You're adding webhooks so third parties can react to chat events, but you must guarantee **ordering within a conversation** and **at-least-once without infinite duplicates**, while consumers may be down for minutes.
> Design: (a) how you guarantee per-conversation ordering across a distributed bus (a single queue per conversation vs partition key = conversation_id vs timestamps), (b) your delivery/retry/dead-letter policy including backoff bounds and a max-age, (c) the idempotency contract so consumers don't double-count, and (d) how you test a consumer that's down for 10 minutes and returns with an out-of-order buffer. Cross-link to [[Message Queues]], [[Event-Driven Architecture]], and [[Idempotency]]. Write the design and the ordering vs availability tradeoffs.

---
> [!info] Next
> [[gRPC Concepts]] · Back to [[Software Architecture Roadmap]]
