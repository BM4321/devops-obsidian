---
title: "NoSQL"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[Database Fundamentals]]"
related:
  - "[[Redis]]"
  - "[[Caching]]"
  - "[[Relational Databases]]"
  - "[[Distributed Systems Fundamentals]]"
tags:
  - concept
---

# NoSQL

## Definition
"NoSQL" (Not Only SQL) is a broad umbrella for databases that deliberately relax or abandon the relational model to gain specific properties: document stores (MongoDB), key-value stores (Redis, DynamoDB), wide-column stores (Cassandra, Bigtable), and graph databases (Neo4j). They trade ACID/joins/rigid schema for **horizontal scalability, schema flexibility, or specialized query shapes**.

## Why It Exists
Relational databases are great but not universal: (a) they scale horizontally poorly without complex sharding; (b) their rigid schema is painful for rapidly-changing document-like data; (c) they're heavy for simple key-value or high-throughput telemetry; (d) graph traversal over relational joins is slow. NoSQL stores sacrifice relational guarantees where those guarantees aren't the bottleneck, buying scale, flexibility, or specialized speed.

## Mental Model
Think of the four main types as **different tools in a toolbox** — each shaped for one job:
- **Key-value (Redis):** a giant, lightning-fast hashtable. Great for caches, sessions, counters.
- **Document (MongoDB):** a box of JSON files with their own structure. Great for flexible, nested, self-contained records.
- **Wide-column (Cassandra):** a sparse, sorted spreadsheet spanning many machines. Great for massive time-series/events and write scale.
- **Graph (Neo4j):** nodes and edges. Great for relationship-heavy traversal (friends of friends).

## How It Works

### Key-value (Redis, DynamoDB)
Simple `GET`/`SET` by key; sub-ms; in-memory or fast disk. No joins, no ad-hoc querying.

### Document (MongoDB)
Stores JSON-like documents in collections. Each doc can have a different shape. Queries by field, nested objects, arrays. Good where the whole record is read together (a profile), bad where data is inherently relational.

### Wide-column (Cassandra, Bigtable)
Rows have many optional columns, grouped by "column families." Optimized for **append-heavy writes across many partitions**; queries must be planned around the partition key (a single query is over one partition).

### Graph (Neo4j)
Nodes + edges with properties; traversal queries (friends-of-friends, shortest path) are natural and fast.

## Example — document store for flexible profiles
```js
// MongoDB: a user profile whose shape can vary
db.users.insertOne({
  username: "alice",
  contact: { email: "a@x.com", phone: "555" },  // nested object
  settings: ["dark", "notifications"],
});
```

## Code Example (Python vs a key-value + document store)
```python
# Redis (key-value) — a session, fast and ephemeral
import redis
r = redis.Redis(host="localhost")
r.setex("session:alice", 3600, '{"online": true}')

# Notion of document store via pymongo
from pymongo import MongoClient
db = MongoClient().chat
db.users.insert_one({"username": "alice", "email": "a@x.com"})
```

## Architecture Example — where each fits in a chat system
```mermaid
flowchart TB
    API[API] --> PG[(PostgreSQL: durable users/rooms/messages)]
    API --> R[(Redis: cache, presence, pub/sub)]
    API --> MD[(Mongo: user profiles / flexible prefs)]
    Ingest[(event telemetry)] --> C[(Cassandra: analytics events)]
    API --> G[(Neo4j: social graph — who follows who)]
```
Each store owns the workload it's best at; PostgreSQL remains the source of truth for core business data.

## Tradeoffs
| Criterion | Relational | NoSQL (aggregate) |
|-----------|-----------|-------------------|
| Scale-out | Hard (sharding) | Designed for scale-out |
| Joins / relationships | First-class | Weak / avoided |
| Transactions / ACID | Strong | Weakened or single-record |
| Schema | Rigid, enforced | Flexible, often none |
| Ad-hoc query | Rich SQL | Limited / query-model-bound |
| Consistency | Strong | Often eventual |
| Best for | Relational, relational-query workloads | Scale-out, flexible schema, specialized models |

## Common Mistakes
- **Adopting NoSQL "for scale" when you have no scale** — you give up joins/transactions for a problem you don't have.
- Using a document store for data that is fundamentally relational (users↔orders↔items) → denormalized duplication and consistency pain.
- Assuming all NoSQL is the same; key-value vs column vs graph are wildly different tools.
- Sacrificing ACID without understanding the failure modes (losing committed data, eventual-consistency windows).
- Storing critical relational data in a cache-tool like Redis ([[Redis]]) as if it were durable.

## When To Use
- **Document:** flexible, self-contained records read whole (profiles, catalogs, CMS).
- **Key-value:** hot caching, sessions, presence ([[Redis]], [[Caching]]).
- **Wide-column:** massive, append-heavy, time-series/events, write scale across partitions.
- **Graph:** relationship traversal, recommendation/referral/fraud-link analysis.

## When NOT To Use
- Core relational data requiring joins and ACID → stay relational.
- When you need ad-hoc/analytic queries → relational.
- When correctness/consistency across entities is paramount → relational.
- When you lack the team skill to operate a new store → relational wins by ops simplicity.

## Related Concepts
[[Relational Databases]] · [[Redis]] · [[Caching]] · [[Distributed Systems Fundamentals]] · [[PostgreSQL]]

## Case Study
The chat app uses NoSQL surgically: **Redis** for presence/cache/pub-sub (high-churn ephemeral), and keeps **users/rooms/messages in PostgreSQL** because they are durable, relational, and must be consistent. The team rejects switching messages to a document store — losing transactions/durability isn't worth a read-path win that a cache solves. If they later need relationship-heavy features (friend graphs), a graph DB becomes a candidate — but only for that subproblem.

## Quiz
<details>
<summary>What is the single most common misuse of NoSQL?</summary>
Adopting it to "go faster" without a scale or flexibility requirement, giving up joins, transactions, and ACID for a problem you don't have. The right order is: use a relational DB by default, add a cache for hot reads, and reach for a specific NoSQL tool only when a measured requirement (scale-out, flexible schema, huge time-series, graph traversal) justifies the lost guarantees.
</details>

<details>
<summary>What does "eventual consistency" mean and when is it acceptable?</summary>
After a write, different nodes may briefly return stale data, converging later. It's acceptable for ephemeral/cache/analytics (presence, trending) where a moment of staleness is harmless, and NOT acceptable for money, inventory, or any place a user must see their own latest committed write immediately (that's read-your-writes, requiring stronger consistency).
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A product team insists "we're going to have millions of users, let's use MongoDB for everything" — including messages and accounts. Walk through your pushback, and identify the one workload where you'd actually reach for a NoSQL store.

<details>
<summary>Reference approach</summary>
Pushback: (1) Millions of users is not millions of writes to a single entity — relational handles it with indexes and read replicas; "scale" alone doesn't justify dropping joins/ACID. (2) Messages/accounts need durability, ordering, relationships, transactions — MongoDB's model makes joins/consistency painful and loses things you need. (3) The "slow" concern is a read-path/caching problem, solved with Redis. The one place NoSQL genuinely fits: if you had truly massive, multi-machine write throughput of high-churn ephemeral/telemetry data (event logs, presence), a wide-column or key-value store scales horizontally in a way a single-writer relational DB can't match. Adopt NoSQL only for the specific subproblem it dominates, keep the source of truth relational.
</details>

## Further Reading
- *NoSQL Distilled* (Sadalage & Fowler) — the classic, clears up when each NoSQL type fits.
- *Designing Data-Intensive Applications* — the definitive comparison of storage models and their tradeoffs.

---
> [!info] Next
> [[Redis]] · Back to [[Software Architecture Roadmap]]
