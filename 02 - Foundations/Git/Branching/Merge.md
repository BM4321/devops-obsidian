---
title: "Merge"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Branching/Branches]]"
  - "[[History/DAG and History]]"
related:
  - "[[Branching/Merge Conflicts]]"
  - "[[Branching/Rebase]]"
  - "[[History/References and HEAD]]"
tags:
  - concept
  - git
---

# Merge

> [!abstract] One-line summary
> Merging integrates two divergent lines of history into one; depending on whether they've diverged, Git performs a **fast-forward** (just moves a pointer) or a **three-way merge** (combines two histories into a merge commit, resolving by comparing against the common ancestor).

## The Two Kinds of Merge

Whether Git creates a merge commit depends entirely on whether the histories have **diverged**.

### 1. Fast-forward (no divergence)

If the branch you're merging is *ahead of* your current branch and your current branch hasn't moved since they diverged, Git can simply **move your pointer forward** — no new commit needed.

```mermaid
flowchart LR
    C0((C0)) --> C1((C1))
    C1 --> C2((C2))
    main_before[main → C1] -. fast-forward .-> main_after[main → C2]
    feature[feature → C2]
```

Your branch just *fast-forwards* to the tip. History stays linear. No merge commit is created.

### 2. Three-way merge (divergence)

If **both** branches have new commits since they diverged, Git must combine them. This uses a **merge base** — the common ancestor commit — and produces a **merge commit** with two parents.

```mermaid
flowchart LR
    C0((C0)) --> C1((base))
    C1 --> M1((main: A)) --> M2((main: B))
    C1 --> F1((feature: X)) --> F2((feature: Y))
    M2 --> M((M))
    F2 --> M
    style M fill:#ddf
```

Git computes the merged result by comparing all three: **the base (common ancestor), your branch (theirs), and the other branch (ours)** — hence *three-way*.

```bash
git switch main
git merge feature/x
```

## What Git Does Internally During a Three-Way Merge

1. Find the **merge base** — the most recent common ancestor of `main` and `feature/x` (the commit where they last shared history).
2. Diff **base vs feature** ("what did feature change?") and **base vs main** ("what did main change?").
3. **Apply both sets of changes** to the base to produce the merged tree:
   - **Both changed a file in the same way** → keep it (no conflict).
   - **Only one side changed a file** → take that side's change.
   - **Both changed the same lines differently** → **conflict** (see [[Branching/Merge Conflicts]]).
4. If no conflicts: create a **merge commit** with two parents (the two branch tips), and move your branch pointer to it.
5. If conflicts: merge stops, Git marks the conflicted files, and **you** resolve them, then finish with `git commit`.

## Fast-Forward vs Merge Commit: Tradeoffs

| | Fast-forward | Merge commit |
|---|---|---|
| History | Linear (no "diamond") | Non-linear (records the branch's existence) |
| Merge commit created | No | Yes |
| Preserves branch topology | No | Yes |
| Good for | Short-lived local branches, keeping clean linear history | Preserving "this work happened in parallel" / feature-branch context |

**The `--no-ff` flag** forces a merge commit even when fast-forward is possible. Teams often use it on shared branches so that a feature's integration point is explicit (even if the feature branch only fast-forwarded). This is a *workflow* decision — see [[Collaboration/Workflows and Branching Strategies]].

## The `--no-ff` / `--ff-only` Decisions

- `git merge feature/x` — default: fast-forward if possible, else merge commit.
- `git merge --no-ff feature/x` — always create a merge commit (preserve branch topology).
- `git merge --ff-only feature/x` — only fast-forward; fail if it can't (refuses to create a merge commit). Useful to guarantee linear history.

## Scenario: "My feature branch is six months old"

**Situation:** `feature/x` diverged from `main` long ago. `main` moved a lot.

**Options:**
```bash
# A) Merge main into feature (integrate latest, keep both histories)
git switch feature/x
git merge main

# B) Rebase feature onto main (replay, linear, rewrite history)
git switch feature/x
git rebase main
```
Merge keeps the branch's existence and is non-destructive to the feature's commits. Rebase produces linear history but rewrites the feature's commit hashes and can be dangerous if shared. See [[Branching/Rebase]] for the full tradeoff. The older the branch, the higher the chance of conflicts either way — but merge is usually the lower-risk first move on an old, unshared branch.

## Scenario: "Two developers modified the same file"

**Situation:** Both `main` (via another dev) and `feature/x` changed `auth.py` on the same lines.

When you `git merge feature/x`, Git will stop with a **merge conflict**. This is *expected and normal* — Git can't know which version you want. See [[Branching/Merge Conflicts]] for the full walkthrough of resolving it. The key principle: **conflicts are not errors; they're an honest signal that humans must decide.**

## Under the Hood: Why Three-Way Beats Two-Way

A naive "just apply the other branch's changes" (two-way) fails because it can't tell whether a side *removed* a line or just didn't touch it. By diffing both sides against the **common ancestor**, Git knows the *intent* of each side and can combine them correctly. This is why "Git can auto-merge most things" — the three-way diff against the base is the mechanism.

## Explain It Yourself
> Explain to a peer: "What is the difference between a fast-forward merge and a three-way merge, and what role does the merge base play?" Then explain what the `--no-ff` flag does and why a team might want it.

## Common Wrong Mental Models
- **Wrong:** "Merging always creates a merge commit."
  **Correct:** Only when histories have *diverged*. If the other branch is strictly ahead, Git fast-forwards (moves the pointer, no commit).
- **Wrong:** "A merge conflict means Git broke something."
  **Correct:** A conflict is Git's honest signal that two sides changed the same lines differently and a human must decide. It's a normal part of parallel work.
- **Wrong:** "git merge only affects the branch you're merging in."
  **Correct:** It integrates into the branch you're *currently on*. The other branch is unchanged.

## Quiz
<details>
<summary>1. When does Git do a fast-forward merge instead of a three-way merge?</summary>
When the branch being merged is strictly ahead of your current branch (no divergence since they split). Git just moves your pointer forward, no merge commit.
</details>

<details>
<summary>2. What is the merge base and why does it matter?</summary>
The most recent common ancestor of the two branches. The three-way diff compares base-vs-ours and base-vs-theirs to determine each side's intent and combine them correctly.
</details>

<details>
<summary>3. What does git merge --ff-only do and when would you use it?</summary>
It fast-forwards only; if the merge would need a merge commit, it fails instead. Use it to guarantee linear history (e.g., only integrating already-up-to-date branches).
</details>

<details>
<summary>4. You run git merge feature/x while on main. What happens to feature/x?</summary>
Nothing. Merge integrates feature/x into main (the current branch). feature/x's pointer is unchanged.
</details>

---
> [!info] Next
> [[Branching/Merge Conflicts]]
