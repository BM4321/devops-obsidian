---
title: "Matrix Federation"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consistency Models]]"
  - "[[Matrix Architecture]]"
  - "[[Matrix Rooms and Events]]"
related:
  - "[[Matrix Server-Server API]]"
  - "[[Matrix Rooms and Events]]"
  - "[[Matrix]]"
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consistency Models]]"
tags:
  - concept
  - matrix
  - federation
  - distributed-systems
  - consistency
---

# Matrix Federation

> [!abstract] One-line summary
> **Federation** is how independent homeservers keep a shared room consistent: each server stores the full event DAG, exchanges events over the Server-Server API, and reconciles divergent copies via **state resolution** — a design that must tolerate **partitions** and **partial failure**, so that even a single server can keep a room alive while others are offline.

## Definition
Federation is the mechanism by which **independent homeservers** synchronize a shared room. When users on different servers are in the same room, each server holds a copy of the room's event DAG. Federation is the process of exchanging new events, backfilling history, and — when servers disagree — running **state resolution** to converge on a single, consistent room state. It is the Server-Server API in action, and it is what makes Matrix decentralized rather than centralized.

## Why It Exists
Federation exists because Matrix's core promise is **no central authority**. If a room spans two organizations, neither organization's server can be the "source of truth" — that would make one company the owner of the conversation. Instead, every participating server is an **equal peer** that stores the room and helps keep it consistent.

This forces a set of hard design choices that a centralized system never faces:

- **No global clock.** Servers can't agree on ordering by timestamp; they use the DAG.
- **No central judge.** Validity is decided by local, deterministic auth rules.
- **Partition tolerance.** A server may be offline, unreachable, or partitioned from the network. The room must keep working for everyone else, and the offline server must be able to catch up later.
- **Convergence.** When servers disagree (concurrent events), they must deterministically converge on the same state — otherwise users on different servers would see different rooms.

Federation exists to make a **decentralized, partition-tolerant, eventually-consistent** shared conversation possible. It is the distributed-systems problem of [[Replication]] and [[Consistency Models]] applied to real-time chat.

## Mental Model
**A room is a shared notebook that every server keeps a copy of, and the copies are kept in sync by passing notes between servers.** There is no "master" notebook. If two people write on their own copies at the same time, the copies diverge; the servers must agree on a single merged version (state resolution). If one server is offline, the others keep writing in their copies, and when the offline server returns, it catches up by asking for everything it missed. The system is designed so that **no single server's absence stops the room** — that's the whole point.

## How It Works

### Event exchange
When a server receives a new event (from a local client or another server), it:
1. Validates the event (auth rules, signatures).
2. Appends it to its copy of the room DAG.
3. Forwards it to all other servers in the room over the Server-Server API.

Each server independently validates and stores. There is no central relay.

### Ordering via the DAG
Because there's no global clock, ordering is determined by the **DAG**: an event's `prev_events` define its position. The timeline is a topological order of the DAG. Concurrent events (same parent) are ordered by **state resolution**.

### State resolution
When the DAG branches and servers disagree about the current state, **state resolution** deterministically merges the branches. The algorithm:
1. Collects the conflicting state from the branch tips.
2. Orders the state events deterministically (by a defined ordering, not wall-clock).
3. Applies auth rules to decide which events are valid.
4. Produces a single merged state that all servers compute identically.

Because the algorithm is deterministic and every server has the same DAG, every server converges on the same result — **eventual consistency** (see [[Consistency Models]]).

### Partition tolerance
Federation is designed for **partition tolerance** (the "P" in [[CAP Theorem]]). A server can be offline or partitioned; the room continues for everyone else. When the server returns, it **backfills** the events it missed and re-runs state resolution to catch up. This is the "even a single server must handle offline others" design: no server is essential to the room's continued operation.

```mermaid
sequenceDiagram
    participant C as Client A
    participant HS1 as Homeserver A
    participant HS2 as Homeserver B
    C->>HS1: send message
    HS1->>HS1: validate + append to DAG
    HS1->>HS2: federation: new event
    HS2->>HS2: validate + append to DAG
    HS2->>HS2: state resolution (if conflict)
    HS2-->>C: (via /sync) deliver to client B
```

## Example
Alice (`@alice:example.org`) and Bob (`@bob:other.net`) share a room. Alice sends a message; `example.org` appends it and forwards it to `other.net`. Bob's server appends it and delivers it to Bob via `/sync`. Now suppose `other.net` is offline for an hour. During that hour, Alice and others keep sending messages on `example.org`. When `other.net` comes back, it asks `example.org` for everything it missed (**backfill**), appends it, and re-runs state resolution if needed. Bob sees the full history. The room never stopped working for Alice's side.

## Code Example
Federation is server-to-server, so you don't call it from a client SDK. But you can observe it: run two Synapse homeservers and join a user from each into the same room, then watch the federation traffic.

```bash
# Run two homeservers (simplified)
docker run -d --name synapse-a -p 8008:8008 -v a:/data matrixdotorg/synapse
docker run -d --name synapse-b -p 8009:8009 -v b:/data matrixdotorg/synapse

# Register a user on each, join them to a shared room,
# then send a message from A and watch it appear on B.
# The federation exchange happens over the Server-Server API
# (port 8448 by default), not the client API.
```

The key insight: **federation is invisible to clients.** A client only talks to its own homeserver; the homeserver handles the cross-server replication. This is why Matrix "just works" across servers.

## Architecture Example
Federation is peer-to-peer replication with conflict resolution — the distributed-systems problem of keeping replicas consistent without a leader.

```mermaid
flowchart TB
    subgraph HS1[Homeserver A]
        DAG1[(Room DAG)]
        ST1[(State)]
    end
    subgraph HS2[Homeserver B]
        DAG2[(Room DAG)]
        ST2[(State)]
    end
    HS1 <-->|federation: replicate events + backfill| HS2
    DAG1 -->|state resolution| ST1
    DAG2 -->|state resolution| ST2
    ST1 -.converge.-> ST2
```

## Tradeoffs
- **Advantage:** No central authority; partition tolerance; no single point of failure; users control their data; interop across organizations.
- **Disadvantage:** State resolution is complex and can be expensive; eventual consistency means transient divergence; every server stores full history; a slow or malicious server can degrade the room.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Full history on every server |
| Complexity | High | State resolution, backfill, signatures |
| Performance | Medium | Long-poll; state resolution on conflicts |
| Scalability | High | Federation distributes load |
| Reliability | High | Partition-tolerant, no SPOF |
| Security | High | Signed events + E2EE |
| Operational burden | Medium-High | Homeserver ops + federation config |
| Dev experience | Medium | Steep curve |

## Common Mistakes
- **Assuming a global clock.** Ordering is via the DAG, not timestamps.
- **Assuming strong consistency.** Federation is **eventually consistent**; servers can transiently diverge.
- **Thinking a server is essential.** No single server is required for a room to keep working.
- **Ignoring backfill.** Offline servers must catch up; this is a first-class mechanism.
- **Testing only one server.** The hard problems only appear with two servers.

## When To Use
- You need **decentralized, federated** communication across organizations.
- You need **partition tolerance** — the room must survive a server outage.
- You want **no single point of control or failure**.
- You need **interoperability** between independent deployments.

## When NOT To Use
- You need **strong consistency** (linearizable) — federation is eventually consistent.
- You need a **simple single-tenant** chat — federation is overkill.
- You can't afford the **complexity** of state resolution and backfill.

## Related Concepts
- [[Matrix Server-Server API]]
- [[Matrix Rooms and Events]]
- [[Matrix]]
- [[Distributed Systems Fundamentals]]
- [[Consistency Models]]
- [[Replication]]

## Case Study
**matrix.org and its federated partners** demonstrate federation in production. When a room spans `matrix.org` and a partner's homeserver, both replicate the DAG. During the 2021 `matrix.org` infrastructure incident, rooms hosted on other servers continued to work for their users, and `matrix.org` users' rooms were served by partner servers — proving the partition-tolerant, no-single-point-of-failure design. The room survived the failure of the largest public server.

## Quiz
<details>
<summary>1. Why can't federation use a global clock to order events?</summary>

Because there is **no global clock** in a distributed system — servers' clocks are not synchronized. Ordering is instead determined by the **event DAG** (each event references its `prev_events`), and concurrent events are ordered by **state resolution**.
</details>

<details>
<summary>2. What consistency model does federation provide?</summary>

**Eventual consistency.** Servers can transiently diverge, but state resolution deterministically converges them on the same state. It is not strong/linearizable consistency.
</details>

<details>
<summary>3. What does "even a single server must handle offline others" mean?</summary>

The room must keep working even if some participating servers are offline or partitioned. No server is essential. When an offline server returns, it **backfills** the missed events and re-runs state resolution to catch up. This is partition tolerance.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Two homeservers are partitioned for a long time. During the partition, both sides make conflicting changes: one side changes the room's power levels and kicks a user; the other side changes the topic and invites a new user. When the partition heals, state resolution must merge these. Design the resolution: how do you order the conflicting state events deterministically, how do you handle the fact that the kicked user's messages during the partition may now be invalid, and how do you guarantee both servers compute the *identical* merged state? What are the security implications of a malicious server sending forged events? Think before reading further.

---
> [!info] Next
> [[Matrix Rooms and Events]] · Back to [[Software Architecture Roadmap]]
