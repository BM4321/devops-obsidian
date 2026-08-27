---
title: "Algorithms"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Data Structures]]"
related:
  - "[[Data Structures]]"
tags:
  - concept
---

# Algorithms

## Definition
A finite sequence of well-defined steps that transforms inputs into outputs. Complexity analysis (Big-O) predicts how time/space grows with input size, independent of machine.

## Why It Exists
Two correct solutions differ hugely in cost. Algorithmic thinking is what turns "it works on my laptop" into "it survives production load."

## Mental Model
Big-O is a growth rate, not a speed. O(n log n) beats O(n²) the same way a compound-interest curve beats a quadratic — trivially at first, explosively later.

## How It Works
- **Search:** linear O(n), binary O(log n) on sorted data.
- **Sort:** comparison sorts O(n log n) best, e.g. merge/quick.
- **Graph:** BFS/DFS, shortest-path (Dijkstra/BFS for unweighted).
- **Complexity classes:** O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ).

## Example
```python
# Binary search: O(log n) vs linear scan O(n)
def binary_search(sorted_arr, target):
    lo, hi = 0, len(sorted_arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if sorted_arr[mid] == target:
            return mid
        elif sorted_arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

## Common Mistakes
- Optimizing before measuring (profile first).
- Forgetting worst-case vs average case (hash collisions).
- O(n²) nested loops where a map gives O(n).

## When NOT To Use
- Premature optimization. Prefer clarity first; optimize the measured bottleneck.

## Related Concepts
[[Data Structures]] · [[Capacity Estimation]]

## Quiz
<details>
<summary>Why is a set lookup O(1) while an unsorted array scan is O(n)?</summary>
The set hashes the key to a bucket directly; the array must compare every element until it finds a match (or exhausts the list).
</details>

---
> [!info] Review
> Practice with sorting + search implementations in your language.

---
> [!info] Next
> [[Git]] · Back to [[Software Architecture Roadmap]]
