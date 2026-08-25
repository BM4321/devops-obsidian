---
title: "Challenge — Two Devices Send Conflicting Updates"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Conflict Resolution]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Offline Messaging]]"
tags:
  - challenge
  - conflict
  - crdt
  - sync
---

# Challenge — Two Devices Send Conflicting Updates

> [!challenge] Scenario
> A user edits the same shared note on their **phone and laptop** while both are offline. When they reconnect, the two devices have **conflicting updates** to the same field. Design the **conflict resolution** strategy — choosing among **last-write-wins (LWW)**, **CRDTs**, and **vector clocks** — and justify your choice for a chat/notes app.

## Requirements
- Detect that two updates conflict (they both changed the same thing).
- Resolve the conflict so both devices converge to the same state.
- Explain when LWW is acceptable and when it loses data.
- Justify the choice of CRDT vs. vector clock vs. LWW for this app.

## Constraints
- The devices were offline, so neither saw the other's change — this is a *concurrent* conflict, not a sequential one.
- The resolution must be **deterministic** so all devices converge.
- You must not silently lose a user's edit without a way to recover it.

## Hints
- **LWW** is simple but loses the "loser" update — fine for ephemeral state, bad for user content.
- **Vector clocks** detect *causality*: they tell you which update happened after which, or that two are concurrent.
- **CRDTs** make the merge itself commutative — concurrent updates converge without a central authority.
- For chat, the server-assigned sequence number is the ordering authority; for shared edits, you need richer conflict detection.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — what kind of data conflicts? A chat message (append-only, ordered) conflicts differently from a shared note (field edits).
2. **Estimate** — how often do true concurrent conflicts occur? Rare for chat, common for collaborative editing.
3. **Identify the bottleneck** — the *lack of a total order* between two offline edits; you need to detect concurrency and merge.
4. **Design around it** — choose the mechanism by data type: LWW for presence/status, vector clocks to detect concurrency, CRDTs for mergeable content.
5. **Evaluate tradeoffs** — LWW is cheap but lossy; vector clocks detect but don't merge; CRDTs merge but are complex and bloat state.
6. **Discuss failure** — a lost update, a non-convergent merge, a clock that grows unboundedly.

## Evaluation Criteria
A good answer:
- [ ] Distinguishes concurrent from sequential conflicts
- [ ] Explains when LWW is acceptable and when it loses data
- [ ] Uses vector clocks to detect causality/concurrency
- [ ] Explains how CRDTs make merges converge
- [ ] Justifies the choice by data type, not by fashion
- [ ] Discusses failure (lost update, non-convergence)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The discipline is to match the mechanism to the *data type*, not to pick a favorite.
>
> **Detect concurrency.** A **vector clock** per document tells you the causal history. If two edits both happened after the last common state and neither saw the other, they are **concurrent** — a real conflict. If one saw the other, it's sequential and the later one wins.
>
> **Choose the mechanism by data type:**
> - **LWW** — fine for *ephemeral* state (presence, read receipts, a status field) where losing the older write is acceptable. Cheap and simple. But for *user content* (a note's text), LWW silently discards one person's edit — bad.
> - **CRDTs** — for mergeable content (a shared note, a list, a counter), a CRDT makes the merge **commutative**: concurrent updates converge to the same state on every device, no central authority needed. This is the right tool for collaborative editing.
> - **Vector clocks** — detect concurrency but don't merge; you still need a merge rule on top.
>
> **For chat specifically:** messages are append-only and ordered by the **server-assigned sequence number** (see [[Message Delivery]]), so true conflicts are rare — LWW on the sequence is fine. For shared *edits*, use a CRDT.
>
> **Tradeoffs:** LWW is cheap but lossy; vector clocks grow with the number of writers; CRDTs are complex and their state can bloat. Choose by how much you value not losing a user's edit.
>
> **Failure modes:** a lost update (LWW discarded a real edit), a non-convergent merge (buggy CRDT), an unbounded vector clock. Test convergence explicitly.
>
> See [[Conflict Resolution]] and [[Multi-Device Synchronization]] for the full treatment.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Conflict Resolution]] · [[Multi-Device Synchronization]] · [[Offline Messaging]]
