---
title: "Matrix Server-Server API"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Federation]]"
  - "[[Matrix Rooms and Events]]"
  - "[[Encryption]]"
  - "[[HTTP]]"
related:
  - "[[Matrix Federation]]"
  - "[[Matrix Rooms and Events]]"
  - "[[Matrix]]"
  - "[[Encryption]]"
tags:
  - concept
  - matrix
  - server-server
  - federation
  - cryptography
---

# Matrix Server-Server API

> [!abstract] One-line summary
> The **Server-Server (SS) API** is how homeservers exchange room events over federation: servers send **transactions** of signed events, authenticate each other with **ed25519 signatures**, and use **backfill** to let an offline server catch up — so that a room's event DAG is replicated across independent servers with cryptographic integrity.

## Definition
The Server-Server API is the HTTP interface between homeservers. It lets a server:
- **Send** new events to other servers in a room (as **transactions**).
- **Backfill** history from another server (to catch up after being offline).
- **Query** room state and membership.
- **Authenticate** requests using **ed25519 signatures** so that events can be verified as coming from the claimed server.

It is the mechanism that implements [[Matrix Federation]].

## Why It Exists
Federation requires servers to exchange events, but there is **no central authority** to trust. So the SS API must solve two problems:

1. **Transport:** how to reliably move events between servers (transactions, retries).
2. **Trust:** how to know an event really came from the server that claims to have sent it, and hasn't been tampered with.

The answer to trust is **cryptographic signing**: each homeserver has an **ed25519 key pair**, and signs the events it sends. Any server can verify the signature using the sender's public key (published in the sender's server keys). This gives **integrity and authenticity** without a central CA — the same reason [[Encryption]] and public-key cryptography exist.

## Mental Model
**The SS API is like a courier service between organizations, where every package is sealed with the sender's wax stamp.** The courier (HTTP transaction) delivers the package (events). The wax stamp (ed25519 signature) proves the package really came from that organization and wasn't opened or altered in transit. If an organization was offline and missed deliveries, it asks the courier to re-deliver everything it missed (backfill). No central authority is needed — the stamp is enough to verify authenticity.

## How It Works

### Transactions
A server sends events to another server as a **transaction**: a batch of events with a transaction ID. The receiving server:
1. Verifies the transaction's signature.
2. Validates each event (auth rules, event signatures).
3. Appends valid events to its copy of the room DAG.
4. Acknowledges receipt.

If the transaction fails or times out, the sender retries. Transactions make federation **at-least-once**; servers must deduplicate (see [[Idempotency]]).

### Signing events
Each event is signed by the **sending homeserver** using its ed25519 private key. The signature covers the event's content, so any modification invalidates it. The public key is published in the server's **server keys** (fetched over HTTPS), so any server can verify. This is how a server proves "I really sent this event" without a central authority.

### Backfill
When a server has been offline or is missing history, it requests the missing events from another server in the room via **backfill**. The other server returns the older events, and the requesting server appends them to its DAG. This is how a partitioned server catches up (see [[Matrix Federation]]).

### Authentication of requests
Requests between servers are authenticated by **signing the request** with the sending server's ed25519 key. The receiving server verifies the signature against the sender's published public key. This prevents impersonation and tampering.

```mermaid
sequenceDiagram
    participant HS1 as Homeserver A
    participant HS2 as Homeserver B
    HS1->>HS1: sign event with ed25519 private key
    HS1->>HS2: transaction (signed events)
    HS2->>HS2: verify signature (public key)
    HS2->>HS2: validate auth rules + append to DAG
    HS2-->>HS1: ack
    Note over HS1,HS2: if HS2 was offline, it later requests backfill
    HS2->>HS1: backfill request
    HS1-->>HS2: older events
    HS2->>HS2: append + state resolution
```

## Example
Alice's server (`example.org`) sends a message event to Bob's server (`other.net`). `example.org` signs the event with its ed25519 key and sends it in a transaction. `other.net` fetches `example.org`'s public key, verifies the signature, checks the event passes auth rules, and appends it to the room DAG. If `other.net` was offline when the event was sent, it later sends a **backfill** request to `example.org` to get the missed events.

## Code Example
Federation is server-to-server; you don't call it from a client SDK. But you can observe it by running two Synapse homeservers and inspecting the federation traffic. The signing is handled internally by Synapse:

```bash
# Run two homeservers and join users from each into a shared room.
# Synapse signs all federation requests with its ed25519 key
# (configured in homeserver.yaml as signing_key_path).
docker run -d --name synapse-a -p 8008:8008 -v a:/data matrixdotorg/synapse
docker run -d --name synapse-b -p 8009:8009 -v b:/data matrixdotorg/synapse

# Send a message from a user on A; watch it arrive on B.
# The exchange is a signed transaction over the SS API (port 8448).
```

The key point: **signing is automatic and invisible** — the homeserver handles it, and clients never see it.

## Architecture Example
The SS API is the trust-and-transport layer of federation. It sits between homeservers, providing authenticated, integrity-checked event replication.

```mermaid
flowchart TB
    subgraph HS1[Homeserver A]
        KEY1[(ed25519 keypair)]
        DAG1[(Room DAG)]
    end
    subgraph HS2[Homeserver B]
        KEY2[(ed25519 keypair)]
        DAG2[(Room DAG)]
    end
    HS1 -->|sign + transaction| HS2
    HS2 -->|verify + append| HS2
    HS2 -->|backfill request| HS1
    HS1 -->|older events| HS2
    KEY1 -.publish public key.-> HS2
    KEY2 -.publish public key.-> HS1
```

## Tradeoffs
- **Advantage:** No central authority; cryptographic integrity and authenticity; partition-tolerant (backfill); at-least-once with dedup.
- **Disadvantage:** Key management (rotating, publishing keys); at-least-once requires dedup; transactions can be retried/duplicated; a malicious server can send forged events (mitigated by signatures + auth rules).

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | HTTP + signing |
| Complexity | Medium-High | Signing, transactions, backfill |
| Performance | Medium | Long-poll; transaction batching |
| Scalability | High | Peer-to-peer |
| Reliability | High | At-least-once + backfill |
| Security | High | ed25519 signatures |
| Operational burden | Medium | Key management |
| Dev experience | Low | Server-side only |

## Common Mistakes
- **Assuming a central authority.** Trust comes from signatures, not a CA.
- **Forgetting at-least-once semantics.** Transactions can be retried; servers must deduplicate.
- **Ignoring key management.** ed25519 keys must be generated, published, and rotated.
- **Thinking clients see federation.** Federation is invisible to clients.
- **Assuming strong ordering.** Ordering is via the DAG + state resolution, not the transaction order.

## When To Use
- You're **implementing a homeserver** — the SS API is how you federate.
- You need **authenticated, integrity-checked** event exchange between independent servers.
- You need **partition-tolerant** catch-up (backfill).

## When NOT To Use
- You're building a **client** — that's the CS API.
- You have a **single server** — no federation needed.

## Related Concepts
- [[Matrix Federation]]
- [[Matrix Rooms and Events]]
- [[Matrix]]
- [[Encryption]]
- [[Idempotency]]

## Case Study
**Synapse's federation** is the reference implementation of the SS API. When two Synapse homeservers share a room, they exchange signed transactions over the SS API, verify each other's ed25519 signatures, and use backfill to catch up after outages. The signing model is what lets thousands of independent, mutually-untrusting servers interoperate safely — no central CA, just cryptographic verification.

## Quiz
<details>
<summary>1. How does the SS API authenticate requests between servers?</summary>

Each homeserver has an **ed25519 key pair**. It **signs** its requests and events with its private key, and the receiving server **verifies** the signature using the sender's published public key. This provides authenticity and integrity without a central authority.
</details>

<details>
<summary>2. What is a transaction in the SS API?</summary>

A **transaction** is a batch of events sent from one server to another, with a transaction ID. The receiving server verifies signatures, validates auth rules, appends valid events to the room DAG, and acknowledges. Transactions are **at-least-once**, so servers must deduplicate.
</details>

<details>
<summary>3. What is backfill and why does it exist?</summary>

**Backfill** is how a server that was offline or missing history requests the missed events from another server in the room. It lets a partitioned server **catch up** and re-run state resolution, implementing partition tolerance.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A malicious homeserver joins a room and starts sending forged events claiming to be from other users, and also refuses to forward events to some servers (a "split-brain" attack). Design the defenses: how do signatures and auth rules stop forged events, how do you detect a server that selectively withholds events, and how do you handle a server that sends conflicting state to different servers? What are the limits of what signatures can protect against, and what must be handled by policy/trust rather than cryptography? Think before reading further.

---
> [!info] Next
> [[Matrix Sync]] · Back to [[Software Architecture Roadmap]]
