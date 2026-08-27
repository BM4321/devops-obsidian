---
title: "Data Structures"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[Algorithms]]"
tags:
  - concept
---

# Data Structures

## Definition
Organized ways to store and access data so that common operations (insert, lookup, iterate, delete) are fast enough for the job. Choosing the right one is a choice of time/space tradeoff.

## Why It Exists
How you store data determines how fast you can use it. The naive choice works at small scale and fails at scale. Understanding structures lets you predict behavior before it hurts.

## Mental Model
Each structure is a parking arrangement: an array is numbered parking spots (fast lookup by index, slow to add in the middle); a linked list is a convoy of trailers each pointing to the next; a hash map is a coat-check with a number printed on your ticket.

## How It Works
- **Array/List:** contiguous memory; O(1) index access, O(n) insert/delete in middle.
- **Hash map/dict:** hashes keys into buckets; O(1) average lookup, collisions degrade it.
- **Set:** like a map without values; deduplication.
- **Stack/Queue:** LIFO/FIFO access disciplines.
- **Tree/Graph:** hierarchical or networked relationships; traversal by walking edges.
- **Linked list:** nodes with pointers; O(1) head insertion, no random access.

## Example (choosing the right tool)
```python
# Finding whether an id exists: set is O(1), list scan is O(n)
user_ids = set()
for user in users:
    user_ids.add(user.id)

if requested_id in user_ids:   # O(1) avg
    print("exists")
```

## Architecture Example
- A **cache** is a hash map keyed by request → response.
- A **queue** is the FIFO buffer between a producer and consumer workers.
- A **counter** for trending items is a hash map keyed by item → count.
- A **bounded buffer** (ring buffer) is a queue with a fixed size.

## Tradeoffs
| Structure | Lookup | Insert | Notes |
|-----------|--------|--------|-------|
| Array | O(1) | O(n)* | *worst case shift |
| Hash map | O(1) | O(1) | amortized, non-ordered |
| Tree | O(log n) | O(log n) | ordered, searchable |
| Linked list | O(n) | O(1) head | poor locality |

## Common Mistakes
- Using O(n) scans where a set/map gives O(1).
- Assuming order from a hash map (unordered by contract).
- Premature micro-optimization without measuring.

## When To Use
- Understand your operations before choosing: do you index, dedupe, order, or poll?

## Related Concepts
[[Algorithms]] · [[Redis]] (hash maps, sorted sets in production)

## Practical Exercise
Implement LRU cache eviction and justify your choice of structures.

## Quiz
<details>
<summary>Why is a hash map bad for sorted output?</summary>
Hash tables scatter entries across buckets by hash value, not by sort order; to iterate in order you must sort separately or use a tree.
</details>

---
> [!info] Review
> Pair with [[Algorithms]].

---
> [!info] Next
> [[Algorithms]] · Back to [[Software Architecture Roadmap]]
