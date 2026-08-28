---
title: "Rebase"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[History/DAG and History]]"
  - "[[Branching/Merge]]"
related:
  - "[[Branching/Merge Conflicts]]"
  - "[[History/Reflog]]"
  - "[[Collaboration/Push]]"
tags:
  - concept
  - git
---

# Rebase

> [!abstract] One-line summary
> Rebasing **replays** your commits onto a new base, creating *brand-new commits* with new hashes; it produces clean, linear history but **rewrites history**, which is safe only on unpublished local branches.

## What Rebase Does

Rebase takes your commits and **re-applies** them one by one on top of a different base commit. The result looks as if your work had been done *on top of* the new base all along.

```bash
# You are on feature, replaying feature's commits onto main:
git switch feature
git rebase main
```

1. Git finds the **merge base** of `feature` and `main` — where they diverged.
2. Git collects the commits that exist on `feature` but not on `main` (your commits since the fork).
3. Git **replays** those commits, one at a time, on top of `main`'s tip.
4. Each replayed commit is a **new commit object** with a **new hash** — because its parent (and thus its content) changed.

```mermaid
flowchart LR
    subgraph before["Before: feature forked from C1"]
        C0((C0)) --> C1((C1)) --> C2((C2)) --> C3((main tip))
        C1 --> F1((F1)) --> F2((F2)) --> F3((F3))
        subgraph feature["feature"]
            F1 --> F3
        end
    end
    subgraph after["After: feature replayed onto C3"]
        A0((C0)) --> A1((C1)) --> A2((C2)) --> A3((C3))
        A3 --> N1((F1' )) --> N2((F2' )) --> N3((F3' ))
        subgraph feature2["feature (rewritten)"]
            N1 --> N3
        end
    end
```

The `'` denotes new commits: **same logical changes, new hashes.**

## Why Hashes Change (The Core Why)

Re-read [[History/DAG and History]]. A commit's hash is computed from its *content*, which **includes its parent hash**. Rebase changes the parent chain, so:

- The first replayed commit gets a new parent → new hash.
- Every subsequent commit's hash changes because its (rewritten) parent changed.

**The logical content is preserved; the commit identity is new.** This is why rebase "rewrites history."

## Rebase vs Merge — The Tradeoff

| | Merge | Rebase |
|---|---|---|
| History shape | Non-linear (branch topology preserved) | Linear (as if work was serial) |
| Rewrites hashes | No | Yes |
| Creates merge commit | Yes (when diverged) | No |
| Preserves "parallel work happened" | Yes | No |
| Safety on shared branches | Safe | **Dangerous** |
| Result | Records integration points | Clean, reviewable linear history |

**When to prefer rebase:**
- Cleaning up your *own unpublished* feature branch before merging.
- Keeping a linear, readable `main` history.
- `git pull --rebase` to integrate remote changes without merge commits.

**When to prefer merge:**
- Shared branches (rebase would rewrite others' foundation).
- You want to preserve the explicit fact that a branch existed and was integrated (`--no-ff`).

## The Golden Rule: Never Rebase Shared (Published) History

The moment a commit is pushed and others have it, **its hash is part of their history too**. Rebase creates *new* commits with new hashes. If you force-push the rewritten branch:

- Everyone else still has the *old* commits.
- Their and your histories now **diverge permanently**.
- They must do a forced reset to match you, which breaks *their* unpublished work.

This is the #1 cause of "we lost commits / history is a mess." The rule:

> **Rebase freely on branches only you touch. Never rebase commits others have already pulled.**

See [[Collaboration/Push]] for force-push dangers and recovery.

## Interactive Rebase — The Power Tool

`git rebase -i <base>` opens an editor listing your commits with verbs. You can:

- **`pick`** — keep a commit.
- **`reword`** — change a commit's message.
- **`squash` / `fixup`** — combine commits into one.
- **`edit`** — pause to amend.
- **`drop`** — remove a commit.

```bash
git rebase -i HEAD~3        # clean up your last 3 (unpublished) commits
```
This is how you turn a messy local commit history into a clean, reviewable series *before* pushing. It rewrites your local commits — safe because they're unpublished.

## Conflict During Rebase

Because rebase replays commits one at a time, a conflict can occur on *any* replayed commit. Resolution is like a merge conflict ([[Branching/Merge Conflicts]]) but you complete with:

```bash
# resolve <<<<<<< markers, then:
git add <file>
git rebase --continue        # keep replaying the remaining commits
# or abandon everything:
git rebase --abort           # back to exactly the pre-rebase state
```

`git rebase --abort` is the safest escape hatch — it fully restores your branch as it was before the rebase.

## Scenario 1: "My feature branch is six months old"

```bash
git switch feature/x
git rebase main
```
Replays your (presumably unshared) feature commits onto the latest `main`. Linear history, but expect conflicts given how far behind you were. Resolve, continue. **Only safe if `feature/x` is unpublished.**

## Scenario 2: "A rebase went wrong and I want my old commits back"

Because rebase *creates new commits*, the old ones still exist in the object DB, reachable via the **reflog** ([[History/Reflog]]):

```bash
git reflog          # find feature/x's position before the rebase
git reset --hard <old-hash>
```
This moves your branch back to the pre-rebase commits. Nothing is truly lost.

## Scenario 3: "Someone force-pushed a rewritten shared branch"

This is the disaster case. Recovery:
1. Anyone with the old commits (from before the rewrite) can recover and re-push.
2. If **nobody** has them locally (they were only on the remote, which got force-pushed and gc'd), they may be unrecoverable.
This is why the golden rule exists. See [[Collaboration/Push]] and [[History/Reflog]].

## Explain It Yourself
> Explain to a peer: "What does rebase do mechanically, why do the commit hashes change, and why is rebasing safe locally but dangerous once history is shared?" Use the parent-chain-in-content idea.

## Common Wrong Mental Models
- **Wrong:** "Rebase just reorders existing commits."
  **Correct:** It *replays* them as brand-new commits with new hashes, because the parent chain changed.
- **Wrong:** "Rebase and merge produce the same history."
  **Correct:** Merge preserves branch topology with a merge commit; rebase linearizes history and rewrites hashes.
- **Wrong:** "It's fine to rebase a shared branch and force-push."
  **Correct:** That permanently diverges everyone else's history and can lose work. Only rebase unpublished local branches.
- **Wrong:** "A bad rebase loses my commits forever."
  **Correct:** The old commits survive in the reflog until gc; you can `git reset --hard` back to them.

## Quiz
<details>
<summary>1. Why does rebase change commit hashes even though the file changes are identical?</summary>
A commit's hash includes its parent hash (part of its content). Rebase changes the parent chain, so every replayed commit gets a new hash — same logical content, new identity.
</details>

<details>
<summary>2. What's the golden rule of rebase?</summary>
Never rebase published/shared history. Rewriting shared commits and force-pushing permanently diverges collaborators' histories and risks losing their work. Rebase only on branches only you touch.
</details>

<details>
<summary>3. You're mid-rebase and want to stop entirely. What command?</summary>
`git rebase --abort` — restores your branch to exactly its pre-rebase state.
</details>

<details>
<summary>4. What can interactive rebase (git rebase -i) do?</summary>
Replay your unpublished commits with per-commit verbs: pick, reword, squash/fixup (combine), edit, drop — to clean up local history before pushing.
</details>

---
> [!info] Next
> [[Branching/Cherry Pick]]
