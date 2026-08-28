---
title: "Pull"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Collaboration/Fetch]]"
  - "[[Branching/Merge]]"
  - "[[Branching/Rebase]]"
related:
  - "[[Collaboration/Push]]"
  - "[[Collaboration/Remote Repositories]]"
tags:
  - concept
  - git
---

# Git Pull

> [!abstract] One-line summary
> `git pull` is **`git fetch` followed by an integration step** — by default a merge, or with `--rebase`, a rebase — and choosing the right integration strategy (and its `--ff-only` guardrails) is a real engineering decision.

## What Pull Actually Is

```bash
git pull origin main     # fetch + merge origin/main into current branch (default)
git pull --rebase        # fetch + rebase current branch onto origin/main
git pull --ff-only       # fetch + fast-forward only; fail if a merge would be needed
```

`pull` is **two operations chained**: it fetches the remote's changes, then integrates them into your current branch. Because of the integration step, `pull` **can change your working tree and produce conflicts** — it is *not* the safe read-only operation that fetch is (see [[Collaboration/Fetch]]).

```mermaid
flowchart LR
    subgraph pull["git pull"]
        FETCH["git fetch<br/>(download + update origin/main)"] --> INTEG["integrate<br/>(merge OR rebase)"]
        INTEG --> WT["your branch + working tree updated"]
    end
```

## The Integration Strategy Decision

The default `git pull` uses **merge**. `git pull --rebase` uses **rebase**. This choice shapes your history (see [[Branching/Merge]] and [[Branching/Rebase]]):

- **`git pull` (merge):** non-destructive; creates merge commits if diverged. Safe default.
- **`git pull --rebase`:** replays your local commits on top of the remote's, giving linear history. Cleaner, but **rewrites your local commits** — fine because they're yours, but requires care if you have unpushed work that conflicts.
- **`git pull --ff-only`:** only fast-forward; **fails** if you've diverged. Use it to guarantee you never create a merge commit accidentally.

### Setting a default
You can set a per-branch or global default so you don't have to remember the flag:
```bash
git config --global pull.rebase true    # always rebase on pull
git config branch.main.mergeoptions "--ff-only"
```

## The `--rebase` on pull and Your Unpushed Commits

`git pull --rebase` replays **your** local (unpushed) commits on top of the newly fetched `origin/main`. If your local work conflicts with the remote's, you resolve (like any rebase — [[Branching/Rebase]], [[Branching/Merge Conflicts]]), then `git rebase --continue`. You can always `git rebase --abort`.

**Safety note:** rebasing your *local unpublished* commits during a pull is safe — they're yours and not shared. The danger only arises if you rebase *published* history (see [[Branching/Rebase]]).

## Scenario: "I want to get latest main, keeping my history linear"

```bash
git switch main
git pull --ff-only origin main    # get main's updates, linear, refuse merge
git switch feature/x
git rebase main                    # replay my feature on the new main
```
Here `--ff-only` on `main` guarantees `main` stays linear (fails loudly rather than silently creating a merge commit), and you keep your feature branch linear by rebasing onto it.

## Scenario: "My teammate pushed while I was working"

```bash
git fetch origin
git status            # "Your branch is behind 'origin/main'"
git pull --rebase     # replay my unpushed commits on top of the latest
```
Rebasing your unpushed commits is the idiomatic way to stay linear and up to date without a merge commit.

## Scenario: "git pull failed with 'rejected, non-fast-forward'"

This message appears when your *local* branch has diverged from `origin/main` and the integration strategy you chose can't proceed (e.g., `--ff-only`). You must choose how to integrate:
```bash
git pull                    # merge (safe)
# or
git pull --rebase           # replay yours on top
```
The error is Git telling you *"your pull strategy can't apply; decide how to reconcile."* It is not data loss — your commits are intact.

## Explain It Yourself
> Explain to a peer: "What is git pull really doing, and what does choosing merge vs --rebase vs --ff-only actually control?" Then explain why pull can produce conflicts but fetch cannot.

## Common Wrong Mental Models
- **Wrong:** "`git pull` is just a faster `git fetch`."
  **Correct:** Pull = fetch + integrate. The integration step can change your working tree and cause conflicts; fetch cannot.
- **Wrong:** "`git pull` and `git pull --rebase` give the same history."
  **Correct:** Pull (merge) creates merge commits if diverged; `--rebase` replays your commits for linear history (rewriting your local unpushed commits).
- **Wrong:** "`git pull --ff-only` is the same as `git pull`."
  **Correct:** `--ff-only` refuses to create a merge commit — it fails if a merge would be needed, guaranteeing linear history. `git pull` (default) will merge.
- **Wrong:** "A non-fast-forward error means I lost work."
  **Correct:** It means your branch diverged and your chosen strategy can't apply. Your commits are intact; choose merge or rebase.

## Quiz
<details>
<summary>1. What are the two steps git pull performs, and which one is safe (non-destructive)?</summary>
fetch (downloads + updates origin/main, safe/non-destructive) and integration (merge or rebase, which can change your working tree and cause conflicts).
</details>

<details>
<summary>2. What does git pull --rebase do to your local unpushed commits?</summary>
Replays them on top of the freshly fetched remote commits, producing linear history but rewriting your local commits (new hashes). Safe because they're unpublished.
</details>

<details>
<summary>3. When would you use git pull --ff-only and what happens if it can't fast-forward?</summary>
To guarantee linear history — it only fast-forwards and fails loudly (instead of silently merging) if your branch diverged. You then choose merge or rebase.
</details>

<details>
<summary>4. Why can git pull cause a conflict but git fetch never can?</summary>
Because pull adds an integration step (merge/rebase) that reconciles your changes with the remote's. Fetch only downloads and updates remote-tracking refs — no integration, no conflict.
</details>

---
> [!info] Next
> [[Collaboration/Push]]
