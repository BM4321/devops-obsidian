---
title: "Detached HEAD"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/References and HEAD]]"
  - "[[History/DAG and History]]"
related:
  - "[[History/Reflog]]"
  - "[[Recovery/Reset, Restore, Revert]]"
  - "[[Branching/Branches]]"
tags:
  - concept
  - git
---

# Detached HEAD

> [!abstract] One-line summary
> Detached HEAD means `HEAD` points **directly at a commit instead of a branch**; you can inspect and even commit here, but those commits have **no branch protecting them** and can be lost — so you must either attach a branch or lose the work.

## What Detached HEAD Is

Normally `HEAD` is a *symbolic* reference to a branch (`ref: refs/heads/main`). When you "detach," `HEAD` points **directly at a commit hash** instead. This happens most often when you check out a commit or tag directly:

```bash
git checkout <commit-hash>   # detach: HEAD -> hash
git checkout v1.2.0          # detach: HEAD -> the tagged commit
git switch <commit-hash>     # same idea
```

`git status` warns you clearly: *"You are in 'detached HEAD' state."*

```mermaid
flowchart TD
    subgraph Attached
        HEAD_A["HEAD<br/>(ref: refs/heads/main)"] --> MAIN["refs/heads/main"] --> C3((C3))
    end
    subgraph Detached
        HEAD_D["HEAD<br/>(direct: hash)"] --> C2b((C2))
    end
```

## Why It's Dangerous (and When It's Not)

**The danger:** In detached HEAD, a branch is *not* tracking you. If you create commits here and then switch away, **those commits have no reference pointing at them** — they become unreachable and (after the reflog expires and gc) can be lost.

```bash
git checkout <hash>
git commit -m "work with no branch"   # creates a commit, but nothing points to it
git switch main                       # you leave; that commit is now unreachable
```

**When it's fine:** Detached HEAD is perfect for **inspection** — `git log`, `git show`, checking out a tag or an old commit to read code. As long as you don't commit and leave, there's nothing to lose.

## How to Recover

If you've committed in detached HEAD and want to keep the work, **attach a branch** before leaving:

```bash
git switch -c rescue-branch     # or: git branch rescue-branch
```
This points a branch at your detached commit, making it reachable again.

If you already left (no branch was created), the commit still exists in the **reflog** until gc:

```bash
git reflog                      # find the detached commit's hash
git switch -c rescue-branch <hash>
```
See [[History/Reflog]].

## Scenario: "I checked out a tag, made changes, and now can't find them"

**Situation:** `git checkout v1.2.0`, edited files, committed. Now you `git switch main` and your changes seem gone.

**Recovery:**
```bash
git reflog                      # the detached commit is in the HEAD reflog
git switch -c my-changes <hash> # recreate a branch at it
```
The work was never lost — it just had no branch. Re-attach it.

## Scenario: "I want to experiment on an old commit without touching a branch"

Detached HEAD is actually a clean way to explore:
```bash
git checkout HEAD~10        # detached, inspecting the past
# read code, run it, experiment...
git switch -c experiment    # if you want to keep changes as a branch
git switch main             # or just leave, discarding nothing
```

## The Golden Rule

> **Never create commits in detached HEAD unless you intend to (immediately) attach a branch to them.**

If you're unsure whether a branch is tracking you, check `git status` — Git will say if you're detached.

## Explain It Yourself
> Explain to a peer: "What does detached HEAD mean, why can committing there be dangerous, and how do you recover work created in detached HEAD?" 

## Common Wrong Mental Models
- **Wrong:** "Detached HEAD is a broken/corrupt state."
  **Correct:** It's a normal state (checking out a commit/tag) that's fine for inspection. The risk is only *committing and leaving* without a branch.
- **Wrong:** "My detached-HEAD commits are gone forever."
  **Correct:** They survive in the reflog until gc. Attach a branch (or `git switch -c`) to make them reachable again.
- **Wrong:** "`git checkout <commit>` is the same as `git checkout <branch>`."
  **Correct:** Checking out a commit detaches HEAD (points at a hash); checking out a branch attaches HEAD (symbolic ref to that branch).

## Quiz
<details>
<summary>1. What causes detached HEAD, and how is it different from being on a branch?</summary>
Checking out a commit hash or tag makes HEAD point directly at the commit instead of symbolically to a branch. On a branch, commits are protected by the branch pointer; detached, they're not.
</details>

<details>
<summary>2. Why is it dangerous to commit in detached HEAD and then switch away?</summary>
No branch references your new commits, so they become unreachable. They survive in the reflog temporarily but can be lost after expiry/gc.
</details>

<details>
<summary>3. You made commits in detached HEAD and already switched away. How do you recover them?</summary>
Use `git reflog` to find the commit hash, then attach a branch: `git switch -c rescue-branch <hash>`.
</details>

<details>
<summary>4. When is detached HEAD perfectly fine?</summary>
When you're only inspecting (git log/show/checkout a commit or tag) and don't commit-and-leave. Reading old code in detached HEAD loses nothing.
</details>

---
> [!info] Next
> [[Collaboration/Remote Repositories]]
