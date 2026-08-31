---
title: "Leader Election"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consensus]]"
  - "[[Distributed Locks]]"
related:
  - "[[Consensus]]"
  - "[[Distributed Locks]]"
  - "[[Consistency Models]]"
  - "[[Replication]]"
tags:
  - concept
  - distributed-systems
---

# Leader Election

> [!abstract] One-line summary
> **Leader election** is how a distributed system picks a **single authoritative node** (the leader) to serialize writes and decision-making, even when nodes crash or split — and the danger is **split brain**, where two nodes both believe they are leader, which is prevented by a **fencing token**.

## Definition
**Leader election** is the process by which a group of nodes agrees on **one node that is currently the leader** — the only node authorized to perform a particular role (accept writes, drive a job, coordinate others). It is used when the system needs a **single authority** to avoid conflicting decisions. The challenge: nodes crash and networks partition, so nodes must *safely* determine who the leader is **without two nodes both believing they are the leader** (split brain).

## Why It Exists
Many operations are unsafe to run concurrently — you want exactly one writer, one scheduler, one coordinator. Options:
- **Fixed single node:** simple but a single point of failure; if it dies, nothing works.
- **Every node decides:** leads to conflicting/duplicated work (two schedulers, two writes).

Leader election gives you **one authority that can fail over**: when the current leader dies, the remaining nodes elect a successor. It exists to get *"exactly one person in charge at a time, and always someone in charge."*

## Mental Model
**A ship with a rotating captain.** There must be exactly one captain deciding course. If the captain is unreachable (fell overboard / radio dead), the crew must choose a new captain *without two captains both issuing conflicting orders* (split brain). The election must be safe: the old captain, if it comes back, must *relinquish* or be *outranked* — or two captains will give two orders.

## How It Works

### The goal: safety over liveness
- **Safety:** never more than one leader at a time (no split brain).
- **Liveness:** if a leader dies, eventually a new one is elected.

These conflict during a partition: you cannot both always elect a new leader *and* guarantee no double-leader. Standard resolution: require a **quorum (majority)** — a node becomes leader only with a majority of votes. This ensures at most one leader because two majorities always overlap.

```mermaid
sequenceDiagram
    participant N1 as Node A
    participant N2 as Node B
    participant N3 as Node C
    participant N4 as Node D
    participant N5 as Node E
    Note over N1: leader dies / unreachable
    N2->>N3: candidate, request votes
    N3-->>N2: vote
    N2->>N4: request vote
    N4-->>N2: vote
    N2->>N5: request vote
    N5-->>N2: vote  # majority (3/5) -> leader
    Note over N2: now leader
```

### How election works (Raft-style)
- Nodes have a **term** (increasing election number).
- A **candidate** asks for votes; gets them only from a **majority**.
- The node with the majority becomes leader; it periodically sends **heartbeats** to maintain authority.
- If heartbeats are missed, a new election begins with a higher term.

### Fencing tokens — the safety backstop
Election alone isn't enough. A previous leader could be **alive but partitioned** (it still thinks it's leader and keeps writing). Even if a new leader is elected, the old one may act on stale knowledge. **Fencing tokens** solve this: the new leader's requests carry a **monotonic token**; any request with an old token is **rejected by the resource**. This is the same idea as [[Distributed Locks]] fencing.

## Mental Model
**A rotating conch shell (like *Lord of the Flies*).** Whoever holds the conch is the sole speaker. If the conch is lost, the group votes on a new holder — by majority rule. The rule guarantees only one conch holder. But danger: the old holder reappears still talking. The "fencing" fix is a numbered token — the group recognizes a higher-numbered token as the true authority and *ignores* the lower one.

## Example
A chat app needs exactly one **"recent-messages reindexer"** job running globally. Two replicas racing to run it would duplicate work. Leader election makes one replica the leader who runs the job; the others standby. If the leader dies, a standby is elected.

## Code Example
Using a library to elect a leader against a quorum (conceptual, Raft):

```python
# pseudocode using a consensus-based lock / leader election (e.g., etcd lease)
import etcd3
etcd = etcd3.client(host="nodes...")
# Try to become leader: acquire a lease only one node holds.
lease = etcd.lease(10)
try:
    etcd.put("leader", "node-A", lease=lease)   # only one succeeds (no TTL race)
    is_leader = True
except Exception:
    is_leader = False  # someone else is leader
# Safety: fence old leaders by a token number that increments each term.
```

Real production choices: etcd (Raft), ZooKeeper (Zab), Kubernetes leader election, Consul sessions. You rarely implement Raft yourself.

## Architecture Example
```mermaid
flowchart TB
    subgraph "Replica group"
        L[Leader] --> F1[Follower 1]
        L --> F2[Follower 2]
        L --> F3[Follower 3]
        L --|heartbeats| F1
    end
    App -->|writes| L
    L -->|replicate| F1
```

## Tradeoffs
| Criterion | Notes |
|-----------|-------|
| Availability | Needs majority — loses a minority partition (fail closed) |
| Latency | Election adds a pause on leader failure |
| Safety | High with quorum + fencing |
| Complexity | Consensus algorithm needed (Raft/Paxos) or a service (etcd) |

## Common Mistakes
- **Split brain** — a buggy election that lets two leaders exist; the classic cause of corrupting replicated state.
- **No fencing tokens** — an old (stale) leader keeps acting after being replaced, writing with stale authority.
- **Election when not needed** — if there's no authority role, don't pay the cost.
- **Liveness/safety confusion** — assuming you can always have both during a partition.

## When To Use
- You have a role that must be held by exactly one node (writer, scheduler, job runner).
- Single-writer semantics for a partitioned store (leader-based replication).
- Global coordination where duplicates are dangerous.

## When NOT To Use
- Work that is **idempotent** and safe to run on multiple nodes (no need for a leader).
- Read-heavy workloads with no single-authority need.
- Where any downtime for re-election is unacceptable and you can accept multi-leader with conflict resolution instead.

## Related Concepts
[[Consensus]] · [[Distributed Locks]] · [[Replication]] · [[Consistency Models]]

## Case Study
The chat app's **message store** uses a leader (Raft) for writes: all writes go to the leader, replicas apply its log. When the leader fails, the followers elect a new one (quorum). The **recent-message reindexer job** also uses leader election so only one node runs it. Fencing tokens prevent a stale former leader from writing after the election. This is how a store keeps linearizable writes without a real global clock.

## Explain It Yourself
> Without looking at the note, explain: "Why can't two leaders both win a majority, and what is a fencing token?" Then explain why leader election is a consensus problem.

## Common Wrong Mental Models
- **Wrong:** "Leader election is a separate, simple mechanism."
  **Correct:** Leader election is itself a **consensus** problem — all nodes must agree on who is leader. It reduces to "the group must agree on one value."
- **Wrong:** "Once elected, a leader is always the leader."
  **Correct:** A former leader can still be alive (partitioned or delayed) and keep acting after being replaced. **Fencing tokens** prevent a stale leader from corrupting state.
- **Wrong:** "Any node can be leader at any time."
  **Correct:** Quorum-based election guarantees **at most one leader** — two majorities must intersect, so two nodes can't both win.
- **Wrong:** "Leader election is only for databases."
  **Correct:** It's used for any single-writer/single-runner job — e.g., a reindexer that must run on only one node.

## Scenarios

### Scenario 1: "A stale leader keeps writing after being replaced"
**Situation:** A former leader (partitioned) keeps acting.

**Reasoning:** It thinks it's still the leader.

**What you'd do:** Use **fencing tokens** — a monotonic token the leader stamps on requests; the resource rejects stale tokens. See the Quiz above.

### Scenario 2: "Two nodes both try to run the reindexer"
**Situation:** A background job runs on multiple nodes.

**Reasoning:** No leader election — the job isn't single-runner.

**What you'd do:** Use leader election so only one node runs the job. See the Case Study above.

### Scenario 3: "Writes must be linearizable"
**Situation:** A store needs a single write order.

**Reasoning:** A leader (Raft) serializes writes; replicas apply its log.

**What you'd do:** Route all writes to the leader; on failure, elect a new one via quorum.

## Progressive Exercises
1. **Beginner:** Explain why two leaders can't both win a majority.
2. **Intermediate:** Explain what a fencing token protects against.
3. **Advanced:** Reproduce a stale-leader scenario and fix with fencing tokens.
4. **Engineering:** Design leader election for a chat app: write leader (Raft) and single-runner jobs, with fencing.

## Reasoning Quiz
<details>
<summary>1. Why can't two leaders both win a majority?</summary>
Two leaders would each require a majority of votes. Two majorities among the same set of nodes must intersect (share at least one node) — the pigeonhole principle. So it's impossible for two different nodes to both win a majority.
</details>

<details>
<summary>2. What is a fencing token, and what does it protect against?</summary>
A monotonic, increasing token a leader stamps on its requests; the resource rejects any request with a stale token. It protects against a former leader that is still alive (partitioned or delayed) and keeps acting after being replaced.
</details>

<details>
<summary>3. Why is leader election a consensus problem?</summary>
All nodes must agree on who is leader — that agreement is itself a consensus decision. It reduces to "the group must agree on one value."
</details>

<details>
<summary>4. Why is leader election used beyond databases?</summary>
For any single-writer/single-runner job — e.g., a reindexer that must run on only one node. Leader election ensures exactly one node does the work.
</details>

## Quiz
<details>
<summary>Answer</summary>
Two leaders would each require a majority of votes. Two majorities among the same set of nodes must **intersect** (share at least one node) — the pigeonhole principle. So it's impossible for two different nodes to both win a majority. Quorum-based election therefore guarantees at most one leader.
</details>

<details>
<summary>Answer</summary>
A monotonic, increasing token that a leader stamps on its requests; the resource rejects any request with a *stale* token. It protects against a **former leader** that is still alive (partitioned or delayed) and keeps acting after being replaced — it prevents stale leaders from corrupting state even though they think they are still the leader.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat reindexer job uses leader election. An old leader node is *very slow* but alive; a new leader was elected; both now believe they are leader and both run the reindex, corrupting the message index. Your team says "just remove leader election and let them both run — dedupe the writes." Evaluate whether that's safe, and design the correct fix (leader election vs idempotent workers vs both).

<details>
<summary>Answer</summary>
Simply removing leader election is NOT safe unless the work is fully idempotent AND the dedupe is guaranteed correct under duplication — reindexing is often a read-modify-write that races. Correct design: (1) keep leader election with a **fencing token**: each election term increments a token, and the index rejects any write from an older term — this *directly* solves the slow-stale-leader case. (2) Even with fencing, make the workers **idempotent** (recorded by message ID) as defense-in-depth. The combination of fencing (safety against stale leaders) + idempotency (safety against retries) is the robust answer, not dropping the leader.
</details>

## Further Reading
- Raft paper (Ongaro & Ousterhout) — leader election in detail.
- Kleppmann, *DDIA* chapter 9 — leaderless vs leader-based.

---
> [!info] Next
> [[Consensus]] · Back to [[Software Architecture Roadmap]]
