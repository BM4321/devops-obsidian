---
title: "Reflog"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/References and HEAD]]"
  - "[[History/DAG and History]]"
related:
  - "[[Recovery/Reset, Restore, Revert]]"
  - "[[Recovery/Detached HEAD]]"
  - "[[Advanced/Git Internals and Packfiles]]"
tags:
  - concept
  - git
---

# Reflog

> [!abstract] One-line summary
> The reflog is a local, append-only **journal of every time a reference (and HEAD) moved** — a safety net that lets you recover commits and branches that other commands appear to have destroyed.

## What the Reflog Is

The reflog (reference log) records **every movement of a reference** — including HEAD. Each entry says: "at this time, HEAD (or `refs/heads/main`) was moved *from* hash X *to* hash Y by command Z."

Where it lives:

```
.git/logs/
├── HEAD                 # every HEAD movement
└── refs/
    └── heads/
        └── main         # every main movement
```

It is **local to your machine** — it is *not* pushed or cloned. That's a crucial property: the reflog is your personal safety net, invisible to others.

## Why It Exists (and why it saves you)

Many Git operations *appear* to destroy commits: `git reset --hard`, a deleted branch, a bad `rebase`, a force-push, a `cherry-pick` that went wrong. But **none of them actually delete objects immediately.** They just move references so the old commits become *unreachable from refs*. The reflog still points at them, so they remain reachable *from the reflog* — and therefore survive until garbage collection.

This is the foundation of almost every Git recovery: **find the lost commit's hash in the reflog, then point something at it.**

## Reading the Reflog

```bash
git reflog                    # history of HEAD movements
git reflog show main          # history of a specific branch's movements
git reflog --all              # all refs (branches + HEAD)
```

Output looks like:
```
a1b2c3d HEAD@{0}: commit: fix: correct token refresh race
f4e5d6c HEAD@{1}: commit: feat: add export
9a8b7c6 HEAD@{2}: reset: moving to HEAD~1
...
```

Each entry has:
- a **hash** (the state after the operation),
- an **index** (`HEAD@{n}` — n steps ago),
- a **description** (what command moved it).

`HEAD@{0}` is the most recent. `HEAD@{1}` is the previous, and so on. You can reference any of these: `git show HEAD@{1}`, `git reset HEAD@{2}`, etc.

## Reflog Expiry and Garbage Collection

The reflog does not grow forever:

- Entries expire by default: **90 days** for entries "reachable" and **30 days** for unreachable ones.
- `git gc` runs periodically and prunes expired reflog entries and unreachable objects.

**Practical implication:** your recovery window is roughly the reflog retention window (default 90 days). After that, and after `git gc`, lost commits are truly gone. Don't procrastinate on recovery.

## Scenario 1: "I accidentally hard-reset and lost my work"

**Situation:** You ran `git reset --hard HEAD~5` on `main`, discarding 5 commits that you hadn't pushed.

**Recovery:**
```bash
git reflog                  # find the commit that was at HEAD before the reset
git reset --hard <hash>     # move main back to it
```
The 5 "lost" commits are all still there, just unreachable. The reflog shows where `main` was before you reset. Point `main` back there.

## Scenario 2: "I deleted a branch by mistake"

**Situation:** `git branch -D feature/delivery` — the branch is gone from `refs/heads/`.

**Recovery:**
```bash
git reflog                  # find the commit the deleted branch pointed to
git branch feature/delivery <hash>   # recreate the branch at that commit
```
The reflog records that the branch pointed at `<hash>` before deletion. Recreate the branch there, and its entire history is reachable again.

## Scenario 3: "A bad rebase messed up my branch"

**Situation:** You rebased and the result is a mess; you want the pre-rebase state back.

**Recovery:**
```bash
git reflog                  # find the branch's position before the rebase
git reset --hard <hash>     # or: git branch -f feature <hash>
```
Because rebase created *new* commits, the old commits are still in the reflog. Reset back to the pre-rebase tip.

## Scenario 4: "I force-pushed and now the remote history is wrong"

**Situation:** You or a teammate force-pushed, clobbering shared history.

**Recovery depends on who has the old commits:**
- If you (or anyone) had fetched/pulled the old state, their local `refs/remotes/origin/branch` or reflog has the old hashes. Recover and re-push.
- If *nobody* has the old commits (not in anyone's reflog or remote-tracking refs), and it's been garbage-collected, they may be unrecoverable. **This is why force-push to shared branches is dangerous.** See [[Collaboration/Push]].

## Important Caveats

- **Reflog ≠ remote.** It's local. If your `.git` is cloned fresh (no history of your commands), the reflog is empty. Recovery is only possible where the reflog (or a peer's copy) exists.
- **Reflog records pointer moves, not file content.** It helps you find *commits*, not magically restore unstaged working-tree edits that were never committed. Committed work is recoverable; uncommitted edits are not (see [[Recovery/Detached HEAD]] for the related trap).

## Explain It Yourself
> Explain to a peer: "What is the reflog, why is it local-only, and how does it let you recover a commit you thought was deleted?" Walk through the deleted-branch scenario.

## Common Wrong Mental Models
- **Wrong:** "Git deletes commits when I reset/delete a branch."
  **Correct:** Git only makes them unreachable from refs. They survive in the reflog until expiry/`git gc`. The reflog is the safety net.
- **Wrong:** "The reflog is shared with the remote / other developers."
  **Correct:** The reflog is purely local and never transferred. Only you can use yours.
- **Wrong:** "The reflog is a backup of my files."
  **Correct:** It records *pointer movements* (commit hashes over time). It helps recover commits, not uncommitted working-tree edits.

## Quiz
<details>
<summary>1. What exactly does the reflog record?</summary>
Every movement of a reference (branches, tags, remote-tracking refs, and HEAD): the old hash, new hash, timestamp, and the command that moved it.
</details>

<details>
<summary>2. Why can a deleted branch's commits be recovered via the reflog?</summary>
Deleting a branch only removes a pointer. The commits are still in the object DB, reachable via the reflog entry that records the branch's last position. Recreate the branch at that hash.
</details>

<details>
<summary>3. When does the reflog stop protecting a lost commit?</summary>
When the reflog entry expires (default 90 days for reachable, 30 for unreachable) and is pruned by git gc, at which point the commit becomes truly unreachable and collectable.
</details>

<details>
<summary>4. Your teammate force-pushed a shared branch. Why can't you always rely on your reflog to recover it?</summary>
The reflog is local to you. If you never had the old commits locally (never fetched/pulled them), your reflog and remote-tracking refs won't contain them, and they may be unrecoverable after remote gc.
</details>

---
> [!info] Next
> [[Branching/Branches]]
