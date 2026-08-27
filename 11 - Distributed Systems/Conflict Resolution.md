---
title: "Conflict Resolution"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Replication]]"
  - "[[Consistency Models]]"
related:
  - "[[Multi-Device Synchronization]]"
  - "[[Client Synchronization]]"
tags:
  - concept
---

# Conflict Resolution

## Definition
The strategy for reconciling multiple, independently-edited copies of the same data when they diverge — deciding, in a distributed or multi-device system, which version wins or how they merge.

## Why It Exists
The moment you have more than one copy of data (multi-device, offline edits, replicas), writes can conflict: two devices edit the same message, two replicas apply different updates, two clients rename the same doc. You must decide what the "correct" final state is.

## Mental Model
Two people edit the same whiteboard from opposite sides and both claim the eraser. Someone has to decide — the last to finish, the one with higher rank, or everyone merges their contributions. Conflict resolution is that decision, made deterministically so all copies agree.

## How It Works
Common strategies, in increasing complexity:
1. **Last-Write-Wins (LWW):** the write with the latest timestamp wins. Simple; loses data silently.
2. **First-Write-Wins / reject conflicts:** simplest, reject concurrent changes.
3. **Merge by field/vector clock:** keep per-field versions; merge non-conflicting parts. Requires tracking versions.
4. **Operational transforms / CRDTs:** merge edits by combining operations or state so all replicas converge without coordination. Most powerful, most complex.

```mermaid
flowchart TD
    A[Device 1 edits] --> C{Conflict?}
    B[Device 2 edits] --> C
    C -- No --> D[Apply directly]
    C -- Yes --> E{Resolution policy}
    E -- LWW --> F[Keep latest timestamp]
    E -- Merge --> G[Combine non-conflicting]
    E -- CRDT --> H[Convergent merge]
```

## Example
Two devices both send a "read receipt" for the same message; or both rename a conversation to different names. LWW picks one; a field-merge keeps both if they're different fields.

## Common Mistakes
- Using timestamps blindly (clock skew makes LWW wrong). Prefer version numbers or logical clocks.
- Resolving conflicts client-side only, so different clients disagree.
- Not making the policy deterministic (all replicas must compute the same result).

## When To Use
- Multi-device sync (see [[Multi-Device Synchronization]]).
- Offline-first apps (see [[Offline-First Applications]]).
- Distributed data with concurrent writers.

## When NOT To Use
- Single source of truth (a single DB) where you can serialize writes — you get conflicts for free.
- Where losing a write is unacceptable and you can prompt the user instead.

## Related Concepts
[[Replication]] · [[Consistency Models]] · [[Multi-Device Synchronization]] · [[Client Synchronization]]

## Quiz
<details>
<summary>Why is Last-Write-Wins with wall-clock timestamps risky?</summary>
Clock skew: two machines' clocks differ, so the "later" write may be the one with the higher clock even if it happened first. Use monotonic sequence numbers or vector clocks instead.
</details>

---
> [!info] Next
> [[WebSocket Connections]] · Back to [[Software Architecture Roadmap]]
