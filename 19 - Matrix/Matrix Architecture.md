---
title: "Matrix Architecture"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Event-Driven Architecture]]"
  - "[[Replication]]"
  - "[[Matrix]]"
related:
  - "[[Matrix Rooms and Events]]"
  - "[[Matrix Federation]]"
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Sync]]"
  - "[[Event-Driven Architecture]]"
tags:
  - concept
  - matrix
  - architecture
  - distributed-systems
---

# Matrix Architecture

> [!abstract] One-line summary
> Matrix's architecture is a **distributed system of homeservers** where each **room is a shared, replicated, append-only event log** — every participating server stores the full log, clients sync incrementally, and servers reconcile divergent copies via **state resolution**. It is event sourcing applied to real-time communication.

## Definition
The Matrix architecture has three layers:

1. **Homeservers** — independent nodes that store user accounts, rooms, and event logs, and that federate with other homeservers. Each homeserver is a full participant in the network; there is no central authority.
2. **Rooms** — the unit of conversation. A room is a **shared, replicated, append-only log of events**. Every server that participates in a room stores a copy of that log and keeps it synchronized with the others.
3. **Clients** — apps that talk to a homeserver over the Client-Server API, syncing their view of rooms via long-polling.

The two protocol surfaces are the **Client-Server API** (client ↔ homeserver) and the **Server-Server API** (homeserver ↔ homeserver, i.e., federation).

## Why It Exists
The architecture exists to satisfy a set of hard requirements that walled-garden chat cannot meet:

- **No single point of control or failure.** Because every homeserver is independent and rooms are replicated, no one server (or company) owns a conversation. If one server dies, the others continue.
- **Federation.** Users on different servers must be able to share a room. This requires a shared, consistent data model — the replicated event log — that all servers can agree on.
- **Offline-first, multi-device clients.** Clients come and go, switch networks, and run on many devices. The sync model must let a client catch up from any point in history.
- **Auditability and replay.** An append-only event log gives full history, replay, and a clean basis for state reconstruction — the same reasons event sourcing exists (see [[Event-Driven Architecture]]).

The pain that preceded it: centralized chat (single point of failure, vendor lock-in, no interop) and naive federated chat (no clean shared-state model, weak ordering, no E2EE). Matrix's architecture is the answer: **treat the conversation as a replicated event log, and let servers reconcile it.**

## Mental Model
**A room is a shared whiteboard that everyone's server keeps a photocopy of.** When anyone writes on the whiteboard (sends an event), their server updates its copy and tells the other servers, which update theirs. There is no "original" whiteboard — every server has an equal copy, and if two people write at once, the servers must agree on a single ordering (state resolution). Clients don't hold the whiteboard; they just watch their server's copy and get told "here's what changed since you last looked."

## How It Works

### Homeservers as nodes
Each homeserver is a node in a distributed system. It stores:
- **User accounts** and their authentication (access tokens).
- **Rooms** the user participates in, as event logs.
- **Room state** — the current derived state (who's in the room, power levels, topic).

### Rooms as shared event logs
A room is an **append-only log of events**. Each event has:
- A **type** (`m.room.message`, `m.room.member`, `m.room.power_levels`, ...).
- A **sender**, a **room_id**, and a **timestamp**.
- **Content** (the payload).
- **Prev events** — references to the events it extends (this forms the DAG; see [[Matrix Rooms and Events]]).
- A **signature** (for federation integrity).

Every participating server stores the full log. This is **replication** of an event-sourced log (see [[Replication]]).

### State vs timeline
The **timeline** is the ordered list of events in a room. The **state** is the current value of the room's mutable properties (membership, power levels, topic) — derived by applying state events in order. State is a *projection* of the event log, exactly like a read model in CQRS/event sourcing.

### Federation keeps copies in sync
When a server receives a new event, it appends it to its log and forwards it to the other servers in the room over the Server-Server API. If servers disagree (e.g., two events created concurrently), **state resolution** deterministically reconciles them so all servers converge on the same state. See [[Matrix Federation]].

### Clients sync incrementally
A client doesn't download the whole room. It calls `/sync` with a `since` token and receives only the **deltas** since that token. This is efficient, resumable, and offline-first. See [[Matrix Sync]].

```mermaid
flowchart TB
    subgraph HS1[Homeserver A]
        LOG1[(Room event log)]
        ST1[(Room state)]
    end
    subgraph HS2[Homeserver B]
        LOG2[(Room event log)]
        ST2[(Room state)]
    end
    C1[Client A] -->|/sync| HS1
    C2[Client B] -->|/sync| HS2
    HS1 <-->|federation: replicate events| HS2
    LOG1 --> ST1
    LOG2 --> ST2
```

## Example
Alice and Bob are in a room. Alice sends "hi". Her homeserver appends a `m.room.message` event to the room log, updates the room's state (nothing changes — it's a message, not state), and forwards the event to Bob's homeserver. Bob's homeserver appends it to its copy and, on Bob's next `/sync`, returns the new event. Both servers now have identical logs. If Alice and Bob both send messages at the same moment, the two events are concurrent; the servers use state resolution to agree on an order.

## Code Example
The architecture is best seen through the SDK's data model. In `matrix-js-sdk`, a room exposes its timeline and state:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({ baseUrl, userId, accessToken });

client.on("Room.timeline", (event, room) => {
  // The room's event log (timeline) grew by one event.
  console.log("New event in", room.roomId, ":", event.getType());
});

client.on("RoomState.events", (event, state) => {
  // Room state changed (e.g., someone joined, power levels changed).
  console.log("State event:", event.getType(), "->", event.getContent());
});

await client.startClient();
```

The key architectural point: the SDK gives you a **room object** that is a live projection of the replicated event log, and you react to timeline/state changes rather than polling.

## Architecture Example
Matrix maps cleanly onto distributed-systems concepts:

- **Each homeserver = a node** in a mesh (see [[Distributed Systems Fundamentals]]).
- **Each room = a replicated, event-sourced log** (see [[Replication]], [[Event-Driven Architecture]]).
- **State = a projection** of the log (CQRS read model).
- **Federation = peer-to-peer replication** with conflict resolution.
- **/sync = incremental, resumable replication** to clients.

```mermaid
flowchart LR
    subgraph Mesh[Federated mesh of homeservers]
        A[Homeserver A]
        B[Homeserver B]
        C[Homeserver C]
    end
    A <--> B
    B <--> C
    A <--> C
    subgraph Room[Room R — replicated log]
        E1[event] --> E2[event] --> E3[event]
    end
    A -.copy.-> Room
    B -.copy.-> Room
    C -.copy.-> Room
```

## Tradeoffs
- **Advantage:** No single point of failure; full history and replay; clean offline-first sync; federation without a central authority; strong auditability.
- **Disadvantage:** Replication and state resolution are complex; every server stores full room history (storage cost); ordering across servers is hard; the model is room-shaped, so non-room data is awkward.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Storage grows with room history on every server |
| Complexity | High | Replication + state resolution + E2EE |
| Performance | Medium | Long-poll sync; state resolution on conflicts |
| Scalability | High | Horizontal; federation distributes load |
| Reliability | High | No single point of failure |
| Security | High | E2EE; but key management is complex |
| Operational burden | Medium-High | Running a homeserver |
| Dev experience | Medium | Rich SDKs, steep conceptual curve |

## Common Mistakes
- **Thinking a room is a single database table.** It's a replicated event log; state is a derived projection.
- **Ignoring that every server stores full history.** Storage grows linearly with room size on every participant.
- **Assuming a global clock.** Events are ordered by the DAG and state resolution, not by wall-clock timestamps.
- **Treating state and timeline as the same thing.** Messages are timeline events; membership/power-levels are state events.
- **Testing only on one server.** The hard problems only appear with federation.

## When To Use
- You need **federated, decentralized** real-time communication.
- You need **offline-first, multi-device** sync.
- You want **full history and replay** (auditability).
- You want to **avoid a single point of control or failure**.

## When NOT To Use
- You need a **simple single-tenant** chat — a WebSocket + DB is far simpler.
- Your data is **not room-shaped** (feeds, documents, arbitrary graphs).
- You can't afford the **complexity** of replication and state resolution.
- You need **very low latency** custom messaging that doesn't fit the event-log model.

## Related Concepts
- [[Matrix]]
- [[Matrix Rooms and Events]]
- [[Matrix Federation]]
- [[Matrix Client-Server API]]
- [[Matrix Sync]]
- [[Event-Driven Architecture]]
- [[Replication]]
- [[Distributed Systems Fundamentals]]

## Case Study
**matrix.org** runs a public homeserver federated with thousands of others. When a user on `matrix.org` joins a room hosted on a partner's server, both servers replicate the room's event log. If `matrix.org` has an outage, the partner's server keeps the room alive and serves its users; when `matrix.org` returns, it catches up via federation. This is the architecture's core value: **the conversation survives the failure of any single node**, because the room is a replicated log, not a row in one company's database.

## Quiz
<details>
<summary>1. What is a room at the data-model level?</summary>

A room is a **shared, replicated, append-only log of events**. Every participating homeserver stores a copy of the log and keeps it synchronized. Room state is a derived projection of that log.
</details>

<details>
<summary>2. What is the difference between the timeline and the state of a room?</summary>

The **timeline** is the ordered list of all events (messages, etc.). The **state** is the current value of the room's mutable properties (membership, power levels, topic), derived by applying state events in order. State is a projection of the timeline.
</details>

<details>
<summary>3. Why is Matrix's architecture like event sourcing?</summary>

Because rooms are **append-only event logs** and current state is a **projection** rebuilt by replaying events. This gives full history, replay, auditability, and a clean basis for replication — the same reasons event sourcing exists.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're asked to add a "read receipts" feature to a Matrix room. Read receipts are per-user, per-event, and must be visible to all participants. Design where this data lives: is it a state event, a timeline event, or something else? How does it replicate across servers? How do you avoid a read-receipt event for *every* message (which would explode the log)? Consider the tradeoff between per-message receipts and the cost of replicating them. Think before reading further.

---
> [!info] Next
> [[Matrix Federation]] · Back to [[Software Architecture Roadmap]]
