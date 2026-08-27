---
title: "Matrix Rooms and Events"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Architecture]]"
  - "[[Event-Driven Architecture]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Matrix Federation]]"
  - "[[Matrix Client-Server API]]"
  - "[[Matrix]]"
  - "[[Event-Driven Architecture]]"
tags:
  - concept
  - matrix
  - rooms
  - events
  - state
---

# Matrix Rooms and Events

> [!abstract] One-line summary
> A Matrix **room** is a shared, append-only log of **events**; events form a **directed acyclic graph (DAG)** via parent references, and the room's **state** is a deterministic projection of that DAG governed by **auth rules** and **power levels** — so ordering and validity are decided by the graph, not by a central server or a global clock.

## Definition
A **room** is the unit of conversation in Matrix: a shared, replicated, append-only log of **events**. Each **event** is an immutable record with a type, sender, content, and references to its **prev events**. Because events reference their predecessors, the history of a room is a **directed acyclic graph (DAG)**, not a simple linear list. The room's **state** is the current value of its mutable properties (membership, power levels, topic, aliases), derived by applying **state events** in a deterministic order. **Auth rules** and **power levels** determine which events are valid and who may send them.

## Why It Exists
A chat room is fundamentally a **shared, concurrent, replicated log**. The hard problem is: when many users on many servers send events concurrently, how do you (a) order them, (b) decide which are valid, and (c) converge on the same state — with **no central server and no global clock**?

A linear list with a single authority would be simple but requires a central server (violating federation). A DAG solves this: each event explicitly references its predecessors, so the *structure* of the graph encodes ordering without a global clock. **Auth rules** make validity a local, deterministic check (no central judge). **Power levels** give a decentralized authorization model. The DAG + auth + power levels are the design that makes a decentralized, federated room possible.

## Mental Model
**A room is a wiki page that everyone edits, but every edit is a permanent, signed entry in a shared ledger.** Each entry (event) says "I was written after these earlier entries" (prev events). The ledger is a graph, not a single line, because two people can write at the same time — both entries point back to the same earlier entry, forming a branch. To know the *current* state of the page, you read the ledger and apply the rules: who was allowed to edit, and in what order. The rules (auth + power levels) are themselves entries in the ledger, so they can change over time.

## How It Works

### Events
An event has:
- **`type`** — e.g., `m.room.message`, `m.room.member`, `m.room.power_levels`, `m.room.topic`.
- **`sender`** — the user who sent it.
- **`room_id`** and **`origin_server_ts`** — the room and a timestamp (informational, not authoritative for ordering).
- **`content`** — the payload.
- **`prev_events`** — the IDs of the events it extends (its parents in the DAG).
- **`auth_events`** — the events that authorize it (e.g., the power-levels event and the sender's membership event).
- **`event_id`** — a hash of the event content (its identity).

### The event DAG
Because each event references its `prev_events`, the room's history is a **DAG**. A linear timeline is just the special case where every event has exactly one parent. When two events are sent concurrently (both reference the same parent), the DAG branches. The **topological order** of the DAG is the room's timeline; the DAG is the ground truth that all servers share.

```mermaid
flowchart LR
    E0[event 0] --> E1[event 1]
    E1 --> E2[event 2]
    E1 --> E3[event 3]  <!-- concurrent branch -->
    E2 --> E4[event 4]
    E3 --> E4[event 4]
    E4 --> E5[event 5]
```

### State events vs message events
- **Message events** (`m.room.message`) are timeline content — they don't change the room's state.
- **State events** (`m.room.member`, `m.room.power_levels`, `m.room.topic`, `m.room.name`) carry a **`state_key`** and *do* change the room's state. The state is the set of the *latest* state event for each `(type, state_key)` pair, in DAG order.

### Auth rules
Every event must pass **auth rules** — a deterministic check that the event is valid given the room's state at that point. Examples:
- The sender must be a member of the room.
- The sender's power level must meet the required level for the event type.
- Membership changes must be authorized (e.g., you can't kick someone with higher power than you).

Auth rules are checked locally by every server; there is no central judge. This is what makes federation safe.

### Power levels
**Power levels** are a state event (`m.room.power_levels`) that defines:
- The default power level required to send events.
- Per-event-type required levels.
- The power level of each user.
- Levels for special actions (kick, ban, invite, redact).

Power levels are themselves mutable state, so a room can change its own rules over time.

### State resolution
When the DAG branches and servers disagree about the current state, **state resolution** deterministically merges the branches so all servers converge on the same state. See [[Matrix Federation]].

## Example
Alice creates a room. The first events are state events: her `m.room.create`, her `m.room.member` (join), and the default `m.room.power_levels`. Bob joins: a `m.room.member` state event with `state_key: @bob:...` and `membership: join`. Alice sends "hello" — a `m.room.message` timeline event whose `prev_events` point to the latest events. Bob replies. The DAG grows. If Alice and Bob both send at the same instant, both events point to the same parent, branching the DAG; state resolution orders them.

## Code Example
In `matrix-js-sdk`, you inspect events and their DAG relationships:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({ baseUrl, userId, accessToken });

client.on("Room.timeline", (event, room) => {
  const type = event.getType();
  const sender = event.getSender();
  const content = event.getContent();

  if (type === "m.room.message") {
    console.log(`${sender}: ${content.body}`);
  } else if (type === "m.room.member") {
    console.log(`${sender} is now ${content.membership}`);
  }
});

// Inspect the DAG: an event's parents
function showParents(event) {
  console.log("event_id:", event.getId());
  console.log("prev_events:", event.getPrevContent()?.prev_events);
}

await client.startClient();
```

The SDK hides the DAG, but understanding it is essential: the "timeline" you see is a topological ordering of the DAG, and "state" is the projection of state events.

## Architecture Example
The room DAG is the shared ground truth that federation replicates. Every server stores the same DAG; the timeline is a topological order; state is a projection; auth rules validate each event locally.

```mermaid
flowchart TB
    subgraph DAG[Room event DAG]
        E1[create] --> E2[member: alice join]
        E2 --> E3[power_levels]
        E3 --> E4[message: hello]
        E3 --> E5[member: bob join]
        E4 --> E6[message: reply]
        E5 --> E6
    end
    DAG -->|topological order| TL[Timeline]
    DAG -->|apply state events| ST[Room state]
    DAG -->|auth rules| VALID[Validated events]
```

## Tradeoffs
- **Advantage:** No central authority; deterministic validity (auth rules); ordering without a global clock (DAG); full history; federation-safe.
- **Disadvantage:** DAG + state resolution is complex; state resolution can be expensive on large branches; every server stores full history; the model is room-shaped.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Full history stored on every server |
| Complexity | High | DAG, auth rules, state resolution |
| Performance | Medium | State resolution on conflicts |
| Scalability | High | Horizontal; federation distributes |
| Reliability | High | No single point of failure |
| Security | High | Auth rules + E2EE |
| Operational burden | Medium | Homeserver ops |
| Dev experience | Medium | Steep conceptual curve |

## Common Mistakes
- **Assuming events are ordered by timestamp.** Ordering comes from the DAG and state resolution, not wall-clock time.
- **Confusing message events with state events.** Messages don't change state; membership/power-levels do.
- **Thinking the timeline is the ground truth.** The DAG is the ground truth; the timeline is a derived ordering.
- **Ignoring auth rules.** Every event must pass local, deterministic auth checks.
- **Forgetting power levels are mutable state.** The rules can change over time.

## When To Use
- You need **federated, decentralized** rooms with no central authority.
- You need **deterministic validity** (auth rules) across independent servers.
- You need **ordering without a global clock**.
- You need **full history and replay**.

## When NOT To Use
- You need a **simple linear** message feed with a single authority.
- Your data is **not event/room-shaped**.
- You can't afford the **complexity** of DAG + state resolution.

## Related Concepts
- [[Matrix Architecture]]
- [[Matrix Federation]]
- [[Matrix Client-Server API]]
- [[Matrix]]
- [[Event-Driven Architecture]]
- [[Distributed Systems Fundamentals]]

## Case Study
**Element's room model** is the canonical example. When a large public room on `matrix.org` has many concurrent senders, the DAG branches constantly, and state resolution must reconcile membership and power-level changes. The design's success is that thousands of independent servers converge on identical room state without a central coordinator — proving that a DAG + auth rules + state resolution is a workable foundation for decentralized real-time collaboration.

## Quiz
<details>
<summary>1. Why is a room's history a DAG rather than a linear list?</summary>

Because events reference their **prev_events** (parents), and when two events are sent concurrently they both point to the same parent, creating a **branch**. The DAG encodes ordering without a global clock, and all servers share the same graph as ground truth.
</details>

<details>
<summary>2. What is the difference between a message event and a state event?</summary>

A **message event** (`m.room.message`) is timeline content and does not change the room's state. A **state event** (e.g., `m.room.member`, `m.room.power_levels`) carries a `state_key` and *does* change the room's state. The state is the latest state event for each `(type, state_key)` pair.
</details>

<details>
<summary>3. What role do auth rules and power levels play?</summary>

**Auth rules** are a deterministic, local check that an event is valid given the room's state (e.g., the sender is a member, has sufficient power). **Power levels** are a state event defining the required levels for actions and per-user levels. Together they provide decentralized authorization with no central judge.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A room has 10,000 members and a very active conversation. Two admins concurrently change the power levels and kick a user, and the DAG branches heavily. State resolution must merge these branches deterministically. Design the state resolution algorithm: how do you order concurrent state events, how do you handle conflicting power-level changes, and how do you guarantee every server converges on the *same* result? What are the failure modes, and how do you make resolution idempotent? Think before reading further.

---
> [!info] Next
> [[Matrix Client-Server API]] · Back to [[Software Architecture Roadmap]]
