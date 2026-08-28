---
title: "Stash and Worktrees"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Branching/Branches]]"
  - "[[Fundamentals/Working Tree and Staging Area]]"
related:
  - "[[Fundamentals/Working Tree and Staging Area]]"
  - "[[History/Reflog]]"
tags:
  - concept
  - git
---

# Stash and Worktrees

> [!abstract] One-line summary
> `git stash` shelves uncommitted changes so you can switch branches cleanly, and `git worktree` lets you check out multiple branches **simultaneously** — two tools for managing work-in-progress across contexts.

## The Problem: You Have Uncommitted Work and Need to Switch

Switching branches with uncommitted changes can fail (if it would overwrite them) or entangle your WIP with the wrong branch ([[Branching/Branches]]). Two clean solutions:

- **Stash** — set the WIP aside, switch, come back later.
- **Worktree** — don't switch at all; work on both branches at once.

## Stash: Shelve Uncommitted Changes

```bash
git stash                 # save tracked, staged + unstaged changes; working tree clean
git stash list            # list saved stashes
git stash pop             # restore the most recent stash and remove it
git stash apply           # restore it but keep the stash (for reuse)
git stash show -p stash@{0}  # inspect a stash
```

Under the hood, a stash is implemented as commits (it reuses the same object model) stored on a special `stash` ref. This is why the reflog can even help with stashes ([[History/Reflog]]).

**Gotchas:**
- By default `git stash` stashes *tracked* files. Use `-u` to include untracked, `-a` to include ignored.
- `git stash pop` can **conflict** if the branch has since changed the same lines — resolve like a merge conflict ([[Branching/Merge Conflicts]]).
- A stash is **local** (not pushed); it survives until popped/applied, and like reflog, has a retention window before gc.

### Scenario: "I'm mid-edit and need to switch to fix a bug on main"

```bash
git stash push -m "WIP: payment refactor"
git switch main
# fix the urgent bug...
git switch feature/payment
git stash pop
```
Your WIP is preserved and restored to the right branch.

## Worktrees: Work on Multiple Branches at Once

A **linked worktree** is a second working tree, checked out at a different branch, sharing the same repository/object database:

```bash
git worktree add ../repo-hotfix hotfix/urgent   # new worktree on branch hotfix/urgent
git worktree list
git worktree remove ../repo-hotfix             # clean up when done
```

**Why use worktrees:**
- No stashing, no switching — you can build/test a hotfix in one worktree while continuing feature work in another.
- Isolated working trees prevent WIP from entangling across branches.

**Caveat:** a branch can only be checked out in **one** worktree at a time (Git refuses to check out the same branch twice — the same rule that makes pushing to a non-bare repo awkward).

## Stash vs Worktree: The Tradeoff

| | Stash | Worktree |
|---|---|---|
| Scope | Shelves one set of changes | Multiple simultaneous working trees |
| Switching context | Required | Not required |
| Best for | Quick context switch | Long-running parallel work |
| Complexity | Low | Higher (more directories) |

## Explain It Yourself
> Explain to a peer: "What does git stash do under the hood, and when would you choose a worktree over stashing?"

## Common Wrong Mental Models
- **Wrong:** "`git stash` only saves committed work."
  **Correct:** It saves *uncommitted* (staged + unstaged, tracked) changes, leaving your working tree clean. Add `-u` for untracked.
- **Wrong:** "Stashes are shared with the remote."
  **Correct:** Stashes are local and never pushed.
- **Wrong:** "You can check out a branch in two worktrees at once."
  **Correct:** A branch can be checked out in only one worktree at a time.

## Quiz
<details>
<summary>1. What does git stash save, and how do you restore it?</summary>
Uncommitted tracked changes (staged + unstaged), leaving the working tree clean. Restore with `git stash pop` (applies and removes) or `git stash apply` (keeps it).
</details>

<details>
<summary>2. Why is a worktree useful compared to stashing?</summary>
It lets you work on two branches simultaneously without switching or stashing — ideal for long-running parallel work like maintaining a hotfix while developing features.
</details>

<details>
<summary>3. What happens if git stash pop conflicts with branch changes?</summary>
You get a merge conflict and must resolve it manually — the stash's changes and the branch both modified the same lines.
</details>

---
> [!info] Back
> To [[Branching/Branches]] (context: switching branches with WIP).
