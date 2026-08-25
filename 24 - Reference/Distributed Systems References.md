---
title: "Distributed Systems References"
type: reference
related:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consistency Models]]"
  - "[[Replication]]"
tags:
  - reference
  - distributed-systems
---

# Distributed Systems References

> [!abstract] What this covers
> The primary sources for the theory and practice of distributed systems: the CAP theorem, the Raft consensus algorithm, the Spanner paper, and the books and papers on data systems and CRDTs. Consult these when reasoning about consistency, replication, and coordination.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| CAP Theorem (Brewer) | https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/ | Brewer's own retrospective on CAP, correcting common misconceptions. Consult it to understand what CAP actually claims (and what it does not). |
| Raft Paper (Ongaro & Ousterhout) | https://raft.github.io/ | The Raft consensus algorithm paper plus the interactive visualization. The clearest way to understand consensus — consult before implementing or reasoning about replicated logs. |
| Designing Data-Intensive Applications (Kleppmann) | https://martin.kleppmann.com/ | The unifying book on data systems: replication, partitioning, transactions, and consistency. The best single source for the tradeoffs behind distributed data. |
| Google Spanner Paper | https://research.google/pubs/pub39966/ | The paper describing Spanner's globally distributed, externally consistent database. Consult it as the canonical example of a production distributed database. |
| Kafka Paper | https://kafka.apache.org/documentation/ | The official Kafka documentation covering its log-based, distributed messaging model. Consult when designing event streaming and message queues. |
| CRDTs (Shapiro et al.) | https://pages.lip6.fr/Marc.Shapiro/papers/RR-6956.pdf | The foundational paper on Conflict-Free Replicated Data Types. Consult when you need eventually-consistent data that converges without coordination. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Raft Visualization | https://raft.github.io/ | The interactive Raft demo. The fastest way to *see* leader election and log replication in action. |
| The Part-Time Parliament (Paxos, Lamport) | https://lamport.azurewebsites.net/pubs/paxos-simple.pdf | Lamport's original Paxos paper. Historical and foundational; read after Raft for the deeper theory. |

## When to Consult

- **Choosing a consistency model:** Kleppmann's book and the CAP retrospective.
- **Implementing or understanding consensus:** the Raft paper and visualization.
- **Designing a globally distributed store:** the Spanner paper.
- **Building event streaming:** the Kafka docs.
- **Designing offline-first sync:** the CRDT paper.

## Related

- [[Distributed Systems Fundamentals]] · [[Consistency Models]] · [[Replication]]
