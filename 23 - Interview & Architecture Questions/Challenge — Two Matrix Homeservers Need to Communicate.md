---
title: "Challenge — Two Matrix Homeservers Need to Communicate"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Matrix Federation]]"
  - "[[Matrix Rooms and Events]]"
  - "[[Matrix Sync]]"
tags:
  - challenge
  - matrix
  - federation
  - events
---

# Challenge — Two Matrix Homeservers Need to Communicate

> [!challenge] Scenario
> Two users on **different Matrix homeservers** (e.g. `alice@server-a.com` and `bob@server-b.com`) are in the same room. When Alice sends a message, it must reach Bob even though they live on different servers. Design the **federation** and **event sync** that makes this work.

## Requirements
- A message sent on server A reaches users on server B.
- Both servers converge on the same room state and event order.
- Explain how events are shared, ordered, and synced between homeservers.
- Handle the case where server B is temporarily unreachable.

## Constraints
- There is no central authority — the two servers are peers.
- Each server is authoritative for its own users.
- Events must be ordered consistently across servers.
- You must not require a user to know which server another user is on.

## Hints
- Matrix uses **server-to-server federation** over HTTPS, not a shared database.
- Rooms are identified by a **room ID**; events are appended to a **DAG** with a **depth** and **prev_events** for ordering.
- Each server **pushes** events to the other and **pulls** missing ones on sync.
- The **event graph** (DAG) is how two servers converge without a central clock.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — what must be shared? Events, room state, and a consistent order. Who is authoritative for what?
2. **Estimate** — how many events, how often, how big; federation latency vs. local latency.
3. **Identify the bottleneck** — the *lack of a shared clock or central authority*; two servers must agree on order without one.
4. **Design around it** — a **DAG of events** with `prev_events` and `depth`; each server pushes its events and pulls missing ones; ordering is derived from the graph, not a timestamp.
5. **Evaluate tradeoffs** — DAG ordering is robust but complex; timestamps are simple but unreliable across servers.
6. **Discuss failure** — server B unreachable (events queue and sync later), split-brain, event graph divergence.

## Evaluation Criteria
A good answer:
- [ ] Explains that federation is server-to-server, not a shared DB
- [ ] Uses a DAG of events with prev_events and depth for ordering
- [ ] Describes push + pull sync between servers
- [ ] Explains how convergence happens without a central clock
- [ ] Handles an unreachable peer (queue and sync later)
- [ ] Discusses failure (split-brain, divergence)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The key idea: Matrix federation is **server-to-server over HTTPS**, and ordering comes from an **event DAG**, not a shared clock.
>
> **Event model.** A room is a **DAG of events**. Each event references its **`prev_events`** (the events it was based on) and carries a **`depth`** (longest path from the start). This graph is the ordering authority — it lets two servers agree on order without a central clock or shared database.
>
> **Federation flow:**
> 1. Alice sends a message on server A. Server A is authoritative for Alice.
> 2. Server A **pushes** the event to server B over the federation API (HTTPS).
> 3. Server B validates it, appends it to its copy of the room DAG, and delivers it to Bob.
> 4. On **sync**, each server **pulls** any events it's missing, so the two converge.
>
> **Convergence without a central clock.** Because ordering is derived from the DAG (`prev_events` + `depth`), two servers that exchange events converge on the same graph even if their wall clocks differ. This is the core of [[Matrix Federation]].
>
> **Unreachable peer.** If server B is down, server A queues the events and retries; when B returns, it syncs the missing events. No message is lost — it's just delayed (see [[Matrix Sync]]).
>
> **Tradeoffs:** the DAG is robust and decentralized but more complex than a single ordered log. Timestamps are simpler but unreliable across servers, so Matrix deliberately avoids them for ordering.
>
> **Failure modes:** split-brain (two servers diverge and must merge via the DAG), an unreachable peer (queued events), a malicious server (validation and signatures). See [[Matrix Rooms and Events]] for the event model.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Matrix Federation]] · [[Matrix Rooms and Events]] · [[Matrix Sync]]
