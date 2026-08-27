---
title: "Git"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Software Development Lifecycle]]"
tags:
  - concept
---

# Git

## Definition
A distributed version control system that records snapshots of a project's history, letting you branch, merge, and revert without a central server.

## Why It Exists
Code is a living artifact. Git gives reversible history, parallel work on branches, collaboration, and an audit trail — "what changed, who, when, why."

## Mental Model
Git stores a DAG (directed acyclic graph) of commits. Each commit points to its parent. A branch is just a moving label pointing at the latest commit in a line of work. You never delete history; you move pointers.

## How It Works
- **Working tree** → `git add` → **staging** → `git commit` → **history**.
- Branches label diverging lines; merge brings them back.
- `git merge` vs `git rebase`: merge preserves history, rebase rewrites it.
- Conflicts occur when two branches change the same lines.

## Example
```bash
git init
git add README.md
git commit -m "Add README"

git switch -c feature/auth      # new branch
git switch main
git merge feature/auth          # integrate

git log --oneline --graph       # visualize history
```

## Common Mistakes
- Committing secrets.
- `git push --force` on shared branches.
- Large/monolithic commits (hard to review, hard to bisect).
- Not branching for experiments.

## When To Use
Always. It's non-negotiable, even solo — it gives a reversible, explainable history.

## Related Concepts
[[Software Development Lifecycle]] · [[CI-CD]]

## Practical Exercise
Reproduce a conflict, resolve it, and explain why the conflict happened.

## Quiz
<details>
<summary>What is the difference between `git merge` and `git rebase`?</summary>
Merge creates a merge commit joining two histories, preserving the timeline. Rebase replays your commits on top of another branch, linearizing history but rewriting commit hashes (never rebase shared branches).
</details>

---
> [!info] Review
> Practice in [[LAB — Set Up the Toolchain]].

---
> [!info] Next
> [[Linux Basics]] · Back to [[Software Architecture Roadmap]]
