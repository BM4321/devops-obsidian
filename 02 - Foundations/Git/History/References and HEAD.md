---
title: "References and HEAD"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[History/DAG and History]]"
  - "[[Fundamentals/Git Mental Model]]"
related:
  - "[[Branching/Branches]]"
  - "[[Recovery/Detached HEAD]]"
  - "[[History/Reflog]]"
tags:
  - concept
  - git
---

# References and HEAD

> [!abstract] One-line summary
> Branches, tags, and HEAD are **references** — small named pointers to commits — not copies of the repository; HEAD is a special reference telling Git which branch you're on (or, when detached, a specific commit).

## What a Reference Is

A reference (ref) is a file (or packed entry) that stores a commit hash. It's a **named pointer**. There are three main kinds, organized by namespace in `.git/refs/`:

| Namespace | Kind | Example | What it points to |
|-----------|------|---------|-------------------|
| `refs/heads/` | **Branch** | `main`, `feature/x` | A commit; moves forward as you commit |
| `refs/tags/` | **Tag** | `v1.2.0` | A commit (annotated tags point via a tag object) |
| `refs/remotes/` | **Remote-tracking ref** | `origin/main` | A commit, mirroring what the remote last reported |

Plus the special `HEAD`.

Because a ref is just a pointer, **creating or moving a branch is O(1)** — no copying of project content. This is the whole reason branching is cheap. See [[Branching/Branches]].

## HEAD — the "where am I" pointer

`HEAD` is a special ref. Two states:

1. **Attached (normal):** `HEAD` is a *symbolic* reference to a branch — it contains text like `ref: refs/heads/main`. It says "I'm on branch main." When you commit, `main` moves (and HEAD follows, because it points to main).
2. **Detached:** `HEAD` points *directly* at a commit hash, not a branch. You're at a specific commit with no branch tracking you. See [[Recovery/Detached HEAD]].

```mermaid
flowchart TD
    HEAD["HEAD<br/>(ref: refs/heads/main)"] --> MAIN["refs/heads/main"]
    MAIN --> C3["Commit C3"]
    C3 --> C2["Commit C2"]
    C2 --> C1["Commit C1"]

    DTACH["Detached HEAD<br/>(points directly at a hash)"] --> C2b["Commit C2 (no branch)"]
```

## Branches as Moving Pointers

When you're on `main` and commit, this happens:

1. Git creates the new commit object (tree + parent + metadata).
2. Git moves `refs/heads/main` to the new commit's hash.
3. `HEAD` follows automatically because it points to `main`.

So "committing on a branch" = "moving that branch's pointer." The branch never *stores* your changes — it just *names* the latest commit you've made; the commits themselves form the history. This is the correct mental model: **the branch is the tip; the DAG is the history.**

```mermaid
flowchart LR
    C1((C1)) --> C2((C2))
    C2 --> C3((C3))
    MAIN[main → C3]
    MAIN -. "after commit" .-> C3
    C3 --> C4((C4))
    MAIN2[main → C4]
    style MAIN2 stroke:#f00
```

## Tags as Fixed Pointers

A **tag** names a specific commit and, by convention, does **not** move when you commit. You use tags for releases, milestones, or "this exact state is important." Two forms:

- **Lightweight tag:** just a name → hash (a bare reference).
- **Annotated tag:** a tag *object* pointing to a commit, with a message + tagger. Prefer for releases because it carries metadata.

Because tags are fixed, they give you a stable, unambiguous handle: `git checkout v1.2.0` takes you to a known release regardless of how branches have moved since.

## Remote-Tracking Refs

When you `git fetch`, Git updates `refs/remotes/origin/main` to reflect what the remote reported — **without touching your working tree or local branches**. These refs are your local memory of "what did I last see on the remote." They let you compare (`main` vs `origin/main`) before integrating. See [[Collaboration/Fetch]] and [[Collaboration/Pull]].

## The Special Pseudo-Refs You'll Meet

- `HEAD` — where you are.
- `ORIG_HEAD` — a safety copy of where HEAD was before some risky operations (like `reset`/`merge`), used for quick undo.
- `FETCH_HEAD` — records what the last `git fetch` pulled.
- `MERGE_HEAD` — exists during an in-progress merge (the other side).

These exist to make recovery and conflict resolution practical. They're ordinary files in `.git/` you rarely touch directly.

## How Git Resolves a Short Name to a Commit

When you type `git show main` or `git show HEAD~2`, Git:

1. Looks up the ref name → hash.
2. Resolves **`~N`** (N-th ancestor: follow first-parent N times) and **`^N`** (N-th parent; `^` = first parent, `^2` = second parent of a merge) syntax.
3. Returns the commit.

Mastering `~`/`^` is essential for navigating history precisely (and for `git reset` / `git bisect` / review).

## Explain It Yourself
> Explain to a peer: "What is a reference, why is a branch 'just a pointer', and how is HEAD different from a branch?" Then explain what `~` and `^` mean when resolving a commit.

## Common Wrong Mental Models
- **Wrong:** "HEAD is a branch."
  **Correct:** HEAD is a symbolic pointer to *the branch you're on*. In detached state it points directly at a commit instead.
- **Wrong:** "A branch stores my changes."
  **Correct:** The commits store changes; a branch is just a pointer naming the latest commit. History is the DAG, not the branch.
- **Wrong:** "Tags are just like branches."
  **Correct:** Tags are fixed pointers to a specific commit and don't move on commit (annotated tags also carry a message + tagger).
- **Wrong:** "`origin/main` is the same as my `main`."
  **Correct:** `origin/main` is a *remote-tracking ref* — your local memory of the remote's state after the last fetch. It updates only on fetch, independent of your `main`.

## Quiz
<details>
<summary>1. When you git commit on main, what actually moves?</summary>
refs/heads/main moves to the new commit's hash; HEAD follows automatically because it symbolically points to main. No content is copied; only pointers move.
</details>

<details>
<summary>2. What is the difference between HEAD attached and HEAD detached?</summary>
Attached: HEAD is a symbolic ref to a branch (e.g. `ref: refs/heads/main`). Detached: HEAD points directly at a commit hash with no branch tracking you.
</details>

<details>
<summary>3. What does HEAD~2 vs HEAD^2 mean?</summary>
HEAD~2 = the commit's 2nd-generation ancestor following first parents (2 steps back). HEAD^2 = the second parent of a merge commit. Different meanings for merges.
</details>

<details>
<summary>4. Why don't tags move when you commit?</summary>
By design a tag is a fixed pointer naming a specific commit (a release/milestone). Unlike branches, committing does not advance a tag.
</details>

---
> [!info] Next
> [[History/Reflog]]
