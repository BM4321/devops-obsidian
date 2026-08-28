---
title: "Cherry Pick"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/Git Objects]]"
  - "[[History/DAG and History]]"
related:
  - "[[Branching/Merge]]"
  - "[[Branching/Rebase]]"
tags:
  - concept
  - git
---

# Cherry Pick

> [!abstract] One-line summary
> `git cherry-pick` applies the **change** from one specific commit onto your current branch as a **brand-new commit** — useful for transplanting a single fix without merging an entire branch.

## What It Does

```bash
git switch main
git cherry-pick <commit-hash>
```

Git:
1. Computes the **diff** of the target commit against its parent (i.e., *what that commit changed*).
2. Applies that diff to your current branch's tip.
3. Creates a **new commit** on your current branch with the same message (by default) and the same logical change, but a **new hash** (different parent, possibly adjusted content).

```mermaid
flowchart LR
    subgraph source["feature"]
        A((C1)) --> B((C2 -- the bugfix you want))
        B --> C((C3))
    end
    subgraph dest["main"]
        M1((M1)) --> M2((M2))
    end
    B -. "apply its diff" .-> M2
    M2 --> CP((C2' -- new commit on main))
    style CP fill:#ddf
```

The `'` marks the new commit: same change, new identity.

## Why Cherry-Pick Exists

Not every useful change should arrive via a full merge:

- **Hotfix to a release branch.** A bug is fixed on `main`; you want *only that fix* on the `v1.0` release branch, not the whole feature set.
- **Pick a specific commit out of a branch** whose other commits you don't want.
- **Port a change** across long-lived branches where merging is awkward.

## Cherry-Pick vs Merge vs Rebase

| Operation | What it transfers | Creates | Rewrites hashes |
|-----------|------------------|---------|-----------------|
| **Merge** | An entire line of history | merge commit | no |
| **Rebase** | A whole series, replayed | new commits | yes |
| **Cherry-pick** | A *single* commit's change | one new commit | new commit (others untouched) |

Use cherry-pick when you want **one specific change**, not a whole branch.

## Caveats and Conflicts

- Cherry-pick can **conflict** if your branch changed the same lines. Resolve like a merge conflict ([[Branching/Merge Conflicts]]), then `git commit` (or `git cherry-pick --continue`).
- **Duplicate commits:** cherry-picking a commit that's *already* in your history (e.g., from a branch you later merge) creates a duplicate change and can cause conflicts later. Track what you've picked.
- By default it copies the message and authorship (author, committer). Use `-n` to stage the change *without* committing, or `-x` to append a note of the source commit.

## Scenario: Port a hotfix to a release branch

**Situation:** The fix for a production bug is commit `abc123` on `main`. You need it on the `release/v1.0` branch, but you do *not* want `main`'s other unreleased changes.

```bash
git switch release/v1.0
git cherry-pick abc123
git push origin release/v1.0
```
Now `release/v1.0` has the fix and nothing else from `main`. This is a standard release-branch workflow.

## Scenario: "I accidentally committed a fix on the wrong branch"

**Situation:** You made a bugfix on `feature/x` but it belongs on `main`.

**Approach:**
```bash
git switch main
git cherry-pick <the-fix-commit>
git switch feature/x
git reset --hard HEAD~1     # remove the fix from feature (it's now on main)
```
Cherry-pick copies the change to `main`; `reset --hard HEAD~1` removes it from `feature/x`. (Confirm the commit is exactly the one you want before resetting — see [[Recovery/Reset, Restore, Revert]] and [[History/Reflog]].)

## Explain It Yourself
> Explain to a peer: "What is the difference between cherry-picking a commit and merging a branch, and in what scenario would you cherry-pick instead of merge?" Then explain why the cherry-picked commit has a new hash.

## Common Wrong Mental Models
- **Wrong:** "Cherry-pick moves a commit."
  **Correct:** It applies the commit's *change* as a brand-new commit. The original stays in place.
- **Wrong:** "Cherry-pick is the same as merge."
  **Correct:** Merge brings over an entire line of history; cherry-pick brings over a single commit's diff. Different scope, different use.
- **Wrong:** "Cherry-picked commits keep their original hash."
  **Correct:** They get a new hash (new parent, possibly new content), because commits are content-addressed.

## Quiz
<details>
<summary>1. What exactly does git cherry-pick apply to your current branch?</summary>
The diff of the target commit against its parent — i.e., that commit's specific change — as a brand-new commit with a new hash.
</details>

<details>
<summary>2. Give a realistic scenario where cherry-pick is the right tool and merge is wrong.</summary>
Porting a single hotfix from main to a release branch without bringing over all of main's unreleased features. Merge would bring the whole line; cherry-pick brings one change.
</details>

<details>
<summary>3. Why can cherry-picking cause duplicate-commit conflicts?</summary>
If you cherry-pick a commit that's already effectively in your history (e.g., later merged), applying it again creates a duplicate change that can conflict. Track what you've picked.
</details>

---
> [!info] Next
> [[Recovery/Reset, Restore, Revert]]
