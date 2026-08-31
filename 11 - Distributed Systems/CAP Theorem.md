---
title: "CAP Theorem"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consistency Models]]"
  - "[[Replication]]"
related:
  - "[[Consistency Models]]"
  - "[[Replication]]"
  - "[[Distributed Systems Fundamentals]]"
tags:
  - concept
  - distributed-systems
---

# CAP Theorem

> [!abstract] One-line summary
> During a **network partition**, a distributed system must choose between **consistency** (all readers see the same latest write) and **availability** (every request gets a non-error response) — it cannot do both, and the choice defines the system.

## Definition
CAP (Brewer's Theorem) states that a distributed system that stores data can guarantee at most **two of three** properties simultaneously:

- **Consistency (C):** every read returns the most recent write, so all nodes see the same data at the same time (linearizable).
- **Availability (A):** every request receives a non-error response — the node is always able to reply (it may be stale, but it replies).
- **Partition tolerance (P):** the system continues operating despite the network losing messages between nodes (a **partition**).

The precise, correct reading: **when a partition occurs, you must choose between C and A.** Partition tolerance is not optional — networks partition in reality. So the real decision is **CP vs AP**, and "CA" exists only when the network never partitions (a single-node or co-located system).

## Why It Exists
Before CAP, engineers believed a distributed database could give you strong consistency *and* always-on availability *and* scale across partitions. CAP was discovered precisely because these goals conflict. The theorem gives a vocabulary and a decision framework: when the network breaks (it will), what do you sacrifice — a correct answer, or an available answer? Most systems face this in production (e.g., a replica fails, or a region goes dark) and must have a *documented* answer.

## Mental Model
Two cashiers share a ledger but are **disconnected from each other** (a partition). A customer buys the last item at cashier 1.
- **Consistency choice:** Cashier 1 refuses to accept the sale until it can confirm with cashier 2 — correct, but the customer gets no service (unavailable).
- **Availability choice:** Cashier 1 accepts and records "sold", hoping to reconcile later — the customer is served, but cashier 2 might also sell the item (inconsistent).

You cannot both serve the customer *and* be certain both sides agree, because they can't talk. That's CAP.

## How It Works
CAP is about the **partitioned** state. The theorem's shape:

```mermaid
flowchart TD
    subgraph "Normal operation (no partition)"
        A[Can often have C + A + P for a moment]
    end
    subgraph "Partition (network breaks)"
        direction LR
        N1[Node 1] x--x N2[Node 2]
    end
    P[Partition occurs] --> CP[CP: stop writes until resolved<br/>consistent, but some requests fail]
    P --> AP[AP: serve from each side<br/>available, but sides diverge]
    CP --> C[prefers Consistency]
    AP --> Av[prefers Availability]
```

The guarantee is **during** the partition, not "you must choose forever". After the partition heals, even an AP system can converge (usually via replication + conflict resolution). CAP is about the window when the network is broken.

### Why "CA" is misleading
"CA" would mean consistency + availability with no partition tolerance. You can only have that if the network *never* partitions — true only for a **single-node** system (a single machine talking to itself) or some single-DC setups where you accept that a network break = total outage. In the real world, multi-node systems are implicitly **P** because partitions happen. So the useful axis is **CP vs AP**.

### C and A are not on a spectrum you tune freely
- **CP:** during a partition, reads/writes that can't get a quorum fail (with an error or a block). You get strong consistency but lose availability.
- **AP:** during a partition, every node serves requests with whatever it has (possibly stale); the system stays up but can be inconsistent; it converges later.

### The subtlety: "Consistency" in CAP is narrowly linearizability
CAP's C is specifically **linearizable consistency** (all replicas return the same value at a point in time). This is *stronger* than many things people casually call "consistency". Systems like HBase/Postgres (CP-ish) vs Cassandra/Dynamo (AP-ish). So when someone says "we chose consistency," ask *which* consistency.

## Example
A social feed:
- **AP choice (many feeds, e.g., Cassandra):** during a DC partition, users in the other region still see their feed (possibly with the latest post missing), and the system reconciles once the partition heals.
- **CP choice (e.g., a distributed ledger):** during a partition, a second region cannot confirm writes and returns errors until the partition resolves — no wrong data, but the service is unavailable there.

## Code Example
Modeling the choice with a toy replica that can diverge during partition:

```python
class Replica:
    def __init__(self, name, values):
        self.name = name
        self.values = dict(values)

    def handle_partition(self, can_reach_peer, write, api):
        if api == "read":
            # return local value regardless (AP) or fail if peer unreachable (CP)
            return self.values.get(write, None) if can_reach_peer else ("serve-local", self.values)
        else:
            if can_reach_peer:
                self.values[write] = "new"      # consistent, quorum
            else:
                # CP: reject the write; AP: accept it locally
                return ("reject" if "CP" else self.values.setdefault(write, "local"))

# The point: the partition forces the choice per API call.
```

In practice, you don't hand-code CAP — you pick a database that embodies a stance (Dynamo = AP, Spanner = CP with linearizability) and know which window you live in.

## Architecture Example
```mermaid
sequenceDiagram
    participant C1 as Client (region A)
    participant N1 as Node A
    participant N2 as Node B (region B)
    Note over N1,N2: NETWORK PARTITION
    C1->>N1: write "liked"
    N1->>N2: replicate (dropped!)
    Note over N2: AP: serves stale; CP: rejects
    C1->>N1: read -> "liked" (A says yes)
    C2->>N2: read -> not "liked" (B stale)
    Note over N2: partition heals, reconcile
    N2->>N1: sync
```

## Tradeoffs
| Criterion | CP | AP |
|-----------|----|----|
| Consistency | Strong/linearizable | Eventual/weak |
| Availability during partition | Drops / errors | Always serves |
| Read-your-writes | Yes | Often yes via routing |
| Latency | Higher (quorum/consensus) | Lower (local read) |
| Write acceptance | Requires quorum | Accepts locally |
| Conflict resolution | Rarely needed | Needed (LWW, CRDT) |
| Complexity | High (consensus) | Medium-high (reconciliation) |
| Failure behavior | Fail closed | Fail open |

## Common Mistakes
- Saying "CA" systems exist in the wild — a real multi-node system is implicitly P.
- Confusing CAP "consistency" with all consistency meanings — CAP C is specifically linearizability.
- Thinking AP = "no consistency at all" — AP systems converge eventually and can still offer per-key ordering.
- Treating the choice as static — some systems flip (failover to read-only mode is CP behavior).
- Believing "we chose AP so we never have to worry" — you still need reconciliation, idempotency, read-your-writes for correctness.

## When To Use
- **AP:** high availability demanded, some staleness tolerable, cross-region scale, social feeds, shopping carts, metrics.
- **CP:** money movement, account balances, inventory with strict correctness, configuration, leader elections.

## When NOT To Use
- **Do not use AP** where a wrong balance/order/total causes irreparable harm (finance).
- **Do not use CP** where you must always serve reads (e.g., user-facing social presence) with no tolerance for a regional outage.

## Related Concepts
[[Consistency Models]] · [[Replication]] · [[Distributed Systems Fundamentals]] · [[Consensus]] · [[Distributed Locks]]

## Case Study
The chat app is **AP** on message delivery: during a partition, a user's message is accepted by a region-local replica and becomes visible to that region's users, while another region serves stale state until the partition heals. This maximizes availability (people keep chatting) at the cost of temporary divergence. But the *order* of messages and the *uniqueness* of message IDs must still be handled — CAP's C is about read value, not about ordering or duplication. So the app layers [[Consistency Models]] and [[Idempotency]] on top of an AP base.

## Explain It Yourself
> Without looking at the note, explain: "What does CAP actually constrain, and why is 'CA' not a real option for a multi-node system?" Then explain why sacrificing C for A doesn't remove the need for idempotency and ordering.

## Common Wrong Mental Models
- **Wrong:** "CAP says you can only pick two of three, always."
  **Correct:** CAP constrains behavior **only during a network partition**. When the network is healthy, you can have all three. During a partition you choose C or A; P is effectively mandatory for multi-node systems.
- **Wrong:** "CA is a valid choice."
  **Correct:** CA would require the network to never partition — only true for a single node. Once you have more than one machine on a network, P is mandatory, so you choose CP or AP.
- **Wrong:** "Sacrificing C for A means I don't need consistency safeguards."
  **Correct:** CAP's C is narrowly about *read value* (linearizable read). It says nothing about ordering or duplicate side effects. AP systems can still duplicate/reorder messages — you still need idempotency and per-key sequencing.
- **Wrong:** "CAP is about choosing a database."
  **Correct:** It's about the *system's* behavior under partitions, which you design (not just pick a product). You layer consistency models and idempotency on top of your base choice.

## Scenarios

### Scenario 1: "During a partition, users must keep chatting"
**Situation:** A partition splits regions; you want availability.

**Reasoning:** Choose **AP** — accept temporary divergence so users keep working.

**What you'd do:** Accept region-local writes that become visible locally, and reconcile when the partition heals. See the Case Study above.

### Scenario 2: "A read must always return the latest write"
**Situation:** A financial balance must be exact.

**Reasoning:** Choose **CP** — during a partition, refuse to serve stale reads rather than return wrong data.

**What you'd do:** Prefer consistency; the system may be unavailable during a partition rather than inconsistent.

### Scenario 3: "Messages are duplicated after a partition heals"
**Situation:** AP base causes duplicate messages.

**Reasoning:** CAP's C doesn't cover duplication.

**What you'd do:** Add **idempotency** (dedupe) and per-key sequencing on top of the AP base. See [[Idempotency]] and [[Ordering]].

## Progressive Exercises
1. **Beginner:** Explain why CA isn't an option for a multi-node system.
2. **Intermediate:** Classify a set of systems as CP or AP and justify.
3. **Advanced:** Simulate a partition and observe the availability/consistency tradeoff.
4. **Engineering:** Design the CAP posture for a chat app: which operations are AP, which are CP, and what consistency/idempotency safeguards you layer on top.

## Reasoning Quiz
<details>
<summary>1. What does CAP actually constrain, and why is CA not an option?</summary>
CAP constrains behavior only during a network partition: you choose C (all nodes see the latest write) or A (every request gets a non-error response). P is mandatory for multi-node systems, so you choose CP or AP. CA would require the network to never partition (a single node).
</details>

<details>
<summary>2. Why doesn't sacrificing C for A remove the need for idempotency?</summary>
CAP's C is about read value (linearizable read), not ordering or duplicate side effects. AP systems can still duplicate/reorder messages during a partition, so you still need idempotency (dedupe) and per-key sequencing.
</details>

<details>
<summary>3. When is CP the right choice?</summary>
When a read must always return the latest write (e.g., financial balances) — during a partition, refuse to serve stale reads rather than return wrong data.
</details>

<details>
<summary>4. When is AP the right choice?</summary>
When availability matters more than momentary consistency (e.g., chat) — accept temporary divergence so users keep working, and reconcile when the partition heals.
</details>

## Quiz
<details>
<summary>Answer</summary>
CAP constrains only the behavior **during a network partition**: you must choose between Consistency (all nodes see the same latest write, linearizable) and Availability (every request gets a non-error response). Because partitions are a physical reality for any networked multi-node system, P is effectively mandatory — so you choose CP or AP. "CA" would require the network to never partition (e.g., a single node), so it's not an option once you have more than one machine connected by a network.
</details>

<details>
<summary>Answer</summary>
Because CAP's C is narrowly about *read value* (linearizable read returns the latest write). It says nothing about ordering guarantees or duplicate side effects. AP systems can still deliver duplicate messages or reorder operations across replicas during the partition window, which breaks correctness unless you add explicit idempotency (dedupe) and per-key sequencing. Sacrificing C for A doesn't remove the need for those safeguards.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's distributed store is "AP." During a partition in region B, a user reports their message is *delivered* twice to some recipients and the room's message *count* diverges. The product lead says "just make it consistent," but flipping to CP would drop availability. Design a reconciliation + idempotency strategy that keeps AP availability while making the observable behavior effectively consistent and idempotent.

<details>
<summary>Answer</summary>
Keep AP for availability, but (1) give every message a globally unique ID and dedupe on the read path so a message delivered twice shows once ([Idempotency]); (2) use **per-room/sequence numbers** or CRDT-style merge so counters converge after partition heals ([Replication] conflict resolution); (3) use monotonic/vector clocks to merge divergent history, not wall-clock timestamps. This is "convergent AP": available during partition, eventually consistent and idempotent. The lesson: AP isn't license to be sloppy — it shifts the correctness work to reconciliation, dedupe, and merge, not to blocking.
</details>

## Further Reading
- Brewer's original CAP paper and his 2012 clarification (C is linearizability).
- Kleppmann's *DDIA*, chapter 9 — CAP and consistency.

---
> [!info] Next
> [[Consistency Models]] · Back to [[Software Architecture Roadmap]]
