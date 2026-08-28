---
title: "Branches"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/References and HEAD]]"
  - "[[History/DAG and History]]"
related:
  - "[[Branching/Merge]]"
  - "[[Branching/Rebase]]"
  - "[[Collaboration/Workflows and Branching Strategies]]"
tags:
  - concept
  - git
---

# Branches

> [!abstract] One-line summary
> A Git branch is a **lightweight, movable pointer to a commit**; creating or switching branches is O(1), which makes parallel lines of work the normal, cheap workflow — not a heavyweight operation.

## What a Branch Is (and Is Not)

A branch is a reference — a name in `refs/heads/` pointing at a commit. That's it.

- **It is NOT a copy of the repository.**
- **It is NOT a separate storage area.**
- It does **not** contain files or commits; it *names* the tip of a line of work.

Because a branch is just a pointer, creating one is nearly free and instant — regardless of repository size. This is Git's superpower and the direct result of its design goals ([[Fundamentals/What is Version Control]]).

## Creating and Switching

```bash
git branch feature/x        # create branch 'feature/x' pointing at current HEAD
git switch feature/x        # move HEAD to it and update working tree
# or, combined:
git switch -c feature/x     # create + switch in one step
git checkout feature/x      # older spellings; git switch is preferred in modern Git
```

**What `git switch -c feature/x` does:**
1. Creates `refs/heads/feature/x` pointing at HEAD's commit.
2. Updates `HEAD` to point at the new branch (attached state).
3. Updates your working tree to match the branch's commit.

Step 3 is important: switching branches **changes your working tree** to match the target commit. Uncommitted changes can block a switch (or be carried over) — see the caveats below.

## Why Branching Is Nearly Free

Compare with the centralized model (SVN), where branches are stored server-side and copying is expensive. In Git:

- Creating a branch = writing a 40-hex (or 64-hex) hash into a file. **O(1).**
- The *history* is shared via content-addressing ([[History/Git Objects]]) — you're not duplicating data.

This is why the Git workflow encourages *many* short-lived branches (experiments, features, bug fixes), each isolated, merged, and deleted. The cost is trivial, and the isolation is real.

## The Life of a Branch

```mermaid
flowchart LR
    subgraph main
        C0((C0)) --> C1((C1))
    end
    C1 --> F1((F1)) --> F2((F2)) --> F3((F3))
    subgraph feature
        F1 --> F3
    end
```

- `feature/x` forked from `C1`, added `F1→F2→F3`, while `main` advanced to `C1` (or beyond).
- Two divergent lines now exist in the DAG.
- Eventually you **integrate** them: merge ([[Branching/Merge]]) or rebase ([[Branching/Rebase]]).

## Naming and Hygiene

- Use **descriptive, slash-separated** names: `feature/payment-webhook`, `bugfix/duplicate-orders`, `chore/upgrade-deps`.
- **Short-lived branches** should be the norm (feature/bugfix), kept up to date, and deleted after merge.
- Long-lived branches (a "release" branch) are a workflow decision — see [[Collaboration/Workflows and Branching Strategies]].

## The "Uncommitted changes" Gotcha

Switching branches with uncommitted changes:

- Git **refuses** to switch if it would *overwrite* uncommitted changes (to avoid losing your work): `error: Your local changes to the following files would be overwritten by checkout`.
- **Safe options:**
  - `git stash` to save the work temporarily, switch, then `git stash pop` to restore (see [[Advanced/Git Stash and Worktrees]]).
  - Commit first.
  - `git switch -f` to discard (dangerous — loses uncommitted work).

## Scenario: Isolated experiment

**Situation:** You want to try a risky refactor without disturbing `main`.

```bash
git switch -c experiment/lazy-loading
# ... make a mess ...
git switch main            # experiment untouched, isolated
# experiment still exists; you can return, keep, or delete it
git branch -D experiment/lazy-loading   # discard it entirely
```
Because `experiment/lazy-loading` is a pointer, deleting it (with `-D`) simply removes the pointer. Its commits become unreachable (recoverable via reflog until gc — see [[History/Reflog]]).

## Explain It Yourself
> Explain to a peer: "Why is a branch 'just a pointer' and why does that make branching nearly free?" Then describe what happens to your working tree when you `git switch` to a different branch.

## Common Wrong Mental Models
- **Wrong:** "A branch is a copy of the repository/code."
  **Correct:** A branch is a reference to a commit. No copying happens.
- **Wrong:** "Branches store my changes."
  **Correct:** Commits store changes; a branch just names the latest commit. History is the DAG, not the branch.
- **Wrong:** "Creating a branch is expensive, like in SVN."
  **Correct:** It's an O(1) pointer write, nearly free at any repository size.
- **Wrong:** "git branch and git checkout do the same thing."
  **Correct:** `git branch` *creates* a pointer; `git switch`/`checkout` *moves HEAD to* a branch and updates the working tree. `git switch -c` does both.

## Quiz
<details>
<summary>1. What two things does git switch -c feature/x do?</summary>
(1) Creates a new branch reference pointing at current HEAD. (2) Moves HEAD to it (attached) and updates the working tree to match that commit.
</details>

<details>
<summary>2. Why is creating a branch nearly free regardless of repo size?</summary>
Because it's just writing a commit hash into a pointer file — O(1). No project content is copied; history is shared via content-addressing.
</details>

<details>
<summary>3. Why might git switch refuse to switch branches?</summary>
If it would overwrite uncommitted working-tree changes. Git protects your work: either stash, commit, or (carefully) discard.
</details>

<details>
<summary>4. What happens to a branch's commits when you git branch -D it?</summary>
The pointer is removed. The commits become unreachable from refs but survive in the reflog until expiry/gc, so they're recoverable.
</details>

---
> [!info] Next
> [[Branching/Merge]]
