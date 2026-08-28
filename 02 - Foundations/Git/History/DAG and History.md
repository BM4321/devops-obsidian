---
title: "DAG and History"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/Git Objects]]"
  - "[[Fundamentals/Commits]]"
related:
  - "[[History/References and HEAD]]"
  - "[[Branching/Branches]]"
  - "[[Branching/Rebase]]"
tags:
  - concept
  - git
---

# DAG and History

> [!abstract] One-line summary
> Git history is a **directed acyclic graph (DAG) of commit objects**, where each commit points back to its parent(s); understanding this graph is the key to why merge, rebase, revert, and history rewriting work the way they do.

## What the DAG Is

Each commit points to its **parent(s)**. Following those pointers forms a graph. It is:

- **Directed** — pointers go backward in time, from child to parent. You can never "go forward"; you only walk back.
- **Acyclic** — a commit can never be its own ancestor, so there are no loops. (Git enforces this; you cannot make a commit its own parent.)
- **A graph** — not a straight line, because branches create divergence and merges create convergence.

```mermaid
flowchart LR
    C0((C0)) --> C1((C1)) --> C2((C2))
    C2 --> C3((C3))
    C1 --> F1((F1))
    F1 --> F2((F2))
    C3 --> M((M merge)) 
    F2 --> M
```

Here `C0→C1→C2→C3` is `main`; a feature forked from `C1` as `F1→F2`; `M` is a merge commit with two parents (`C3` and `F2`). This is a tiny DAG.

## Why a Graph and Not a List?

Because real work **diverges and rejoins**. Multiple developers and experiments branch off at different points and are merged back. A linear list cannot represent "two things happened in parallel"; a DAG can. This is exactly the "support for nonlinear history" design goal from [[Fundamentals/What is Version Control]].

## Why Commits Have Hashes, and Why Changing a Commit Changes Its Hash

This is the linchpin of the whole model. Re-read [[History/Git Objects]] if needed.

- A commit's hash is computed from **its entire content**: its tree, its parents, its author, its message, its timestamps.
- Therefore **any change to a commit (or to anything it depends on) changes its hash.**
- Most importantly: **the parents are part of the content.** So if you change a *parent*, every descendant's hash changes.

This has a profound consequence you must grasp:

> **Because a commit's identity includes its parent, history is a chain of trust. Rewriting a parent rewrites every commit after it — their hashes all change.**

This is *why* `git rebase` "rewrites history," *why* it changes hashes, and *why* it's dangerous on shared branches (see [[Branching/Rebase]]). And it's why `--amend` creates a *new* commit (its content differs) rather than editing the old one.

### Illustration: rewrite one parent, all descendants change

```mermaid
flowchart LR
    subgraph before["Before rebase"]
        A0((A)) --> B0((B)) --> C0((C))
    end
    subgraph after["After rebase onto new base"]
        A1((A')) --> B1((B')) --> C1((C'))
    end
    note["Same logical changes, but A', B', C' are brand-new commits<br/>because their parent chain changed → hashes all differ"]
```

The *content of the changes* may be identical, but the commits are new objects because their parents (and thus content) differ.

## Merge Commits and the Graph

A **merge commit** has two (or more) parents. It's the point where divergent lines rejoin. Unlike a normal commit, a merge commit's tree is a combination of both parents' trees. This is how Git records "these two histories were combined here" — see [[Branching/Merge]].

## The "Reachability" Concept

An object is **reachable** if you can reach it by walking pointers from a reference (branch, tag, HEAD, reflog). Reachability determines survival:

- **Reachable objects** are kept.
- **Unreachable objects** (e.g., a commit whose branch was deleted and which isn't in any reflog) are eligible for **garbage collection** (`git gc`).

This is central to recovery: a commit isn't truly lost while it's reachable *from anywhere*, including the reflog (see [[History/Reflog]]). "Deleted" usually means "made unreachable from refs," not "gone from disk immediately."

## The Golden Rule

> **History you've published (pushed) and shared is a contract. Rewriting it rewrites everyone else's foundation. Only rewrite unpublished local history freely.**

## Explain It Yourself
> Explain to a peer: "Why is Git history a *graph* rather than a list, and why does rewriting a commit's parent force every descendant's hash to change?" Then explain what makes a commit 'reachable' and why that matters for recovery.

## Common Wrong Mental Models
- **Wrong:** "Git history is a list of saved versions."
  **Correct:** It's a DAG of commits linked by parent pointers, allowing parallel branches and merges.
- **Wrong:** "Rebasing keeps the same commits, just reorders them."
  **Correct:** Rebase creates brand-new commits with new hashes, because the parent chain changed.
- **Wrong:** "A deleted commit is gone forever immediately."
  **Correct:** It's gone from references but often still reachable via the reflog until garbage-collected. Reachability, not deletion, governs survival.

## Quiz
<details>
<summary>1. Why can a commit never be its own ancestor?</summary>
Because Git history is a DAG (directed acyclic graph). A commit's hash includes its parent chain, so creating a cycle would require a commit to be part of its own content — impossible.
</details>

<details>
<summary>2. What is a merge commit, and how many parents can it have?</summary>
A merge commit is where two (or more) divergent histories rejoin; it has two or more parents, and its tree is a combination of those parents' trees.
</details>

<details>
<summary>3. When you rebase a 5-commit branch, what happens to those 5 commits' hashes?</summary>
All 5 get new hashes, because each commit's content includes its parent chain, and rebasing changes the base (parents). They are new commits with identical logical changes.
</details>

---
> [!info] Next
> [[History/References and HEAD]]
