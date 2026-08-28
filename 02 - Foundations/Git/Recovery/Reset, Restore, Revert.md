---
title: "Reset, Restore, Revert"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Fundamentals/Git Mental Model]]"
  - "[[History/References and HEAD]]"
  - "[[History/DAG and History]]"
related:
  - "[[History/Reflog]]"
  - "[[Recovery/Detached HEAD]]"
  - "[[Branching/Rebase]]"
tags:
  - concept
  - git
---

# Reset, Restore, Revert

> [!abstract] One-line summary
> `git restore`, `git reset`, and `git revert` are **three different undo commands** that each touch a *different combination* of the three trees (working tree, index, HEAD/history); choosing the right one is a matter of deciding *what* you want to undo and *whether history is shared*.

## The Core Idea: Every Undo Touches a Specific Tree

Git has three "trees": the **working tree**, the **index (staging)**, and **HEAD** (the commit your branch points to). Each undo command moves a different set of them. Master this table and you understand all three.

| Command | Working Tree | Index | HEAD / branch | History |
|---------|:---:|:---:|:---:|------|
| `git restore` (file) | ✔ | optional | ✗ | unchanged |
| `git reset --soft` | ✗ | ✗ | ✔ moves | rewritten (points back) |
| `git reset --mixed` (default) | ✗ | ✔ resets | ✔ moves | rewritten |
| `git reset --hard` | ✔ overwrites | ✔ resets | ✔ moves | rewritten |
| `git revert` | ✔ (via new commit) | ✔ | ✔ (new commit) | **preserved** (appended) |

Read each row as "what this command changes."

## The Three Commands in Detail

### 1. `git restore` — undo uncommitted changes (working tree / index)
The **safe, modern** way to undo changes that have **not been committed**. It never touches HEAD or history.

```bash
git restore file.txt            # discard unstaged edits: HEAD -> working tree
git restore --staged file.txt   # unstage: HEAD -> index (file stays modified)
git restore --source=HEAD~1 file.txt  # restore file from an earlier commit
```

- It's like a "reset for files": moves content between the trees but never rewrites history.
- It **cannot** undo a commit — for that you need reset/revert.

### 2. `git reset` — move the branch pointer (and optionally index/working tree)
Moves **HEAD (your branch) to another commit**, and *optionally* resets index and/or working tree. This **rewrites history** — you're pointing your branch at a different (earlier) commit.

```bash
git reset --soft HEAD~1   # move branch back 1; keep index + working tree (staged)
git reset HEAD~1          # (--mixed) move back 1; reset index; keep working tree
git reset --hard HEAD~1   # move back 1; reset index; overwrite working tree (DESTRUCTIVE)
```

The three modes differ only in what they reset **in addition** to HEAD:
- `--soft`: only HEAD moves. Your changes remain **staged**. (Undo a commit but keep it staged.)
- `--mixed` (default): HEAD moves, index reset. Changes remain as **unstaged** modifications in the working tree.
- `--hard`: HEAD moves, index reset, **working tree overwritten** — uncommitted changes are destroyed.

### 3. `git revert` — undo a commit by adding a new commit (safe)
Creates a **new commit that reverses** the effects of an existing commit. It does **not** rewrite history — it *appends* a compensating commit.

```bash
git revert <commit-hash>    # create a new commit that undoes that one
git revert HEAD             # undo the most recent commit
```

Because it **preserves history**, it is the **only** correct choice when the commit you want to undo has already been **pushed/shared** — see below.

## Decision Guide: Which One Do I Want?

Ask two questions: **(1) Do I want to undo a commit, or just uncommitted work? (2) Is that history shared (pushed)?**

| Situation | Command |
|-----------|---------|
| Discard unstaged edits to a file | `git restore file.txt` |
| Unstage a file you staged by accident | `git restore --staged file.txt` |
| Undo the last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commits, keep changes in working tree | `git reset HEAD~N` |
| Undo a commit AND destroy the changes locally | `git reset --hard HEAD~N` |
| Undo a commit that's **already pushed/shared** | `git revert <commit>` |
| Undo many commits, keeping working tree | `git reset --mixed <base>` |

**The rule that prevents disasters:**
- **Unpublished (local) history** → `git reset` is fine (rewrite freely).
- **Published (pushed) history** → use `git revert` to append a compensating commit; never `reset --hard` + force-push on shared branches.

## Scenario 1: "I accidentally committed a secret"

This is the classic. **The commit is on a local branch, not yet pushed.**

```bash
# Local & unpublished: you can rewrite history
git reset --soft HEAD~1        # un-commit, keep the file staged
# (or --mixed to also unstage) — now the secret is in your working tree, not committed
# remove the secret from the file, then recommit cleanly:
# edit the file to remove the secret...
git add <file>
git commit -m "fix: remove accidentally committed secret"
```
**Why this works:** the commit never left your machine, so rewriting is safe.

### But if the commit is ALREADY pushed...
Rewriting alone is not enough — the secret is in the remote history and in anyone's clone.

1. `git revert <the-commit>` — append a commit that removes the secret from the code going forward.
2. **Rotate the secret** — even after revert, the secret is still in history and in clones; treat it as compromised (see [[Security/Secrets Management]]).
3. Optionally scrub history with `filter-repo`/BFG **if** you control all clones (risky on shared repos) — this is an advanced, careful operation.

## Scenario 2: "I committed locally but haven't pushed"

```bash
git reset --soft HEAD~1    # undo the commit, keep changes staged
```
You can redo the commit, split it, or amend it. Since it never left your machine, `reset` (history rewrite) is completely safe.

## Scenario 3: "I pushed the bad commit to a shared branch"

```bash
git revert <bad-commit>    # append a commit undoing it — safe for everyone
git push origin main
```
Do **not** `reset --hard` + force-push on a shared branch. Revert preserves history and keeps all collaborators in sync. This is the "safe undo for the whole team" tool.

## Scenario 4: "I need to recover a deleted branch"

`reset` moves pointers, but the reflog records every pointer move. If a branch was deleted or reset, recover via:

```bash
git reflog                 # find the commit the branch pointed to
git branch <name> <hash>   # recreate the branch there
```
See [[History/Reflog]]. The reflog is your recovery map.

## The `ORIG_HEAD` Safety Net

`git reset`/`merge` record your previous HEAD in `ORIG_HEAD`. A quick "oops, undo my reset":
```bash
git reset --hard ORIG_HEAD   # (careful: this is another reset)
```
Usually you'll use the **reflog** instead ([[History/Reflog]]), which keeps many steps of history.

## Explain It Yourself
> Explain to a peer: "What is the difference between reset, restore, and revert, in terms of which of the three trees each touches?" Then explain why you use revert (not reset) for a commit that's already been pushed.

## Common Wrong Mental Models
- **Wrong:** "`git reset` and `git revert` are interchangeable ways to undo."
  **Correct:** `reset` moves the branch pointer and *rewrites history*; `revert` *appends* a new commit that reverses a change, *preserving* history. Revert is the safe choice for shared history.
- **Wrong:** "`git reset --hard` is a safe way to undo."
  **Correct:** It's destructive — it overwrites the working tree and index, destroying uncommitted changes. Never use it casually.
- **Wrong:** "`git restore` and `git reset --hard` do the same thing."
  **Correct:** `restore` operates on files (working tree/index) and never moves HEAD or rewrites history. `reset --hard` moves HEAD and overwrites the working tree.
- **Wrong:** "After a reset, my commits are gone forever."
  **Correct:** They're still in the object DB and reflog until gc; you can recover via reflog.

## Quiz
<details>
<summary>1. Which command rewrites history: reset, restore, or revert?</summary>
`reset` — it moves the branch/HEAD pointer to another commit. `revert` preserves history (appends a new commit). `restore` never touches history.
</details>

<details>
<summary>2. A bad commit was pushed to a shared branch. What's the correct command and why?</summary>
`git revert <commit>`. It appends a compensating commit that undoes the change while preserving history, keeping all collaborators in sync. `reset --hard` + force-push would diverge everyone's history.
</details>

<details>
<summary>3. What's the difference between reset --soft, --mixed, and --hard?</summary>
All move HEAD. --soft keeps index and working tree (changes remain staged); --mixed (default) resets index, keeps working tree (changes unstaged); --hard resets index and overwrites working tree (destroys uncommitted changes).
</details>

<details>
<summary>4. You committed a secret locally, haven't pushed. How do you remove it from the commit?</summary>
`git reset --soft HEAD~1` (or --mixed) to un-commit, remove the secret from the file, then recommit. Since it's local and unpublished, rewriting is safe. (If pushed, you'd revert + rotate the secret.)
</details>

---
> [!info] Next
> [[Recovery/Detached HEAD]]
