---
title: "Commits"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Fundamentals/Git Mental Model]]"
  - "[[Fundamentals/Working Tree and Staging Area]]"
related:
  - "[[History/Git Objects]]"
  - "[[History/DAG and History]]"
  - "[[Advanced/Git Bisect]]"
tags:
  - concept
  - git
---

# Commits

> [!abstract] One-line summary
> A commit is an **immutable snapshot object** that records the tree of your project at that moment, plus author/committer, message, and one or more parents — and its content-derived hash is what makes history trustworthy and branching possible.

## What a Commit Actually Is

A commit is not a "difference." It is a **full snapshot** of your project's state, stored as an object that points to a tree (the directory structure) and to its parent commit(s). Let's look inside one.

### The anatomy of a commit object

```mermaid
flowchart LR
    C["Commit object<br/>tree hash<br/>parent hash(es)<br/>author + committer<br/>message<br/>timestamp"] --> T["Tree object<br/>(directory structure)"]
    C --> P["Parent commit(s)"]
    T --> B1["blob: src/app.py"]
    T --> B2["blob: README.md"]
    T --> SUB["subtree: src/utils"]
    SUB --> B3["blob: helper.py"]
```

Each commit stores:
- **`tree`** — the hash of the root tree, which recursively captures the entire project's file structure and content at that moment.
- **`parent`** — the hash(es) of the commit(s) before it. The first commit has none; a merge commit has two or more.
- **`author` and `committer`** — who wrote it and who applied it (these can differ in email workflows).
- **`message`** — the human reasoning: what and why.
- **timestamps** — authored and committed time.

### Why a commit is immutable
The commit's **hash is computed from all of the above** (tree + parents + message + author + timestamps). Change any byte — even just the message — and you get a *different* commit with a different hash. Git never edits commits; it creates new ones. This is the foundation of history integrity.

## Commits Are Snapshots, Not Diffs (Under the Hood)

A common misconception is that a commit stores "what changed." In reality:

- Each commit points to a **complete tree** — the full state of every file at that point.
- Git *derives* diffs when you ask (`git show`, `git log -p`, `git diff`) by comparing a commit's tree to its parent's tree.
- Identical content is stored once (content-addressing), so snapshots don't blow up storage.

This design is why Git can show you "the state of the whole project on March 3rd" and why cherry-picking, bisecting, and comparing arbitrary commits all work: they just walk and compare trees.

### Visualizing commit → tree → blobs

```mermaid
flowchart TD
    subgraph Commit1["Commit A (root)"]
        T1["Tree: <br/>README.blob, src/app.blob"]
    end
    subgraph Commit2["Commit B"]
        T2["Tree: <br/>README.blob, src/app.blob (changed)"]
    end
    Commit1 --> Commit2
    note["Both trees reuse identical blobs<br/>only changed content stored anew"]
```

## What Makes a Good Commit Message

The message is the *reasoning* attached to a snapshot — it's what turns raw history into an explainable record. A strong message answers **why** and **what**, not just **that something changed**.

Good pattern (Conventional Commits):
```
type(scope): summary

body — context, motivation, what and why
```
- `feat:` new feature · `fix:` bug fix · `refactor:` · `docs:` · `test:` · `chore:` · `perf:`
- Keep the summary imperative and ≤ ~50 chars ("fix: correct token refresh race").
- Add a body explaining the *why* when non-obvious.

**Why it matters beyond politeness:**
- `git log` becomes a readable changelog.
- **Bisecting** ([[Advanced/Git Bisect]]) requires you to find *which* commit changed behavior; clear messages make that faster.
- Code review, blame, and archaeology all depend on the message.

## Amending: The One "Edit" of the Latest Commit

You can change the *last* commit (message or content) — but only *before* it's published — with:

```bash
git commit --amend          # edit the message interactively
git commit --amend -m "fix: better message"
git add file.txt && git commit --amend   # fold new changes into last commit
```

**Under the hood:** `--amend` does **not** edit the old commit. It creates a *new* commit with the same parent, and moves your branch pointer to it. The old commit still exists in the object database (see [[History/Reflog]]). This is why:

- It's safe **before** you push — you're just replacing an unpublished local commit.
- It's **dangerous after** you push — anyone who pulled the old commit now has a divergent history (see [[Collaboration/Push]] and [[Branching/Rebase]]).

## Scenario: "I made a typo in the commit message"

**Situation:** You committed `fix: correct tokne refresh race` (typo), not yet pushed.

**What you'd do:**
```bash
git commit --amend -m "fix: correct token refresh race"
```

**Why safe:** It's local and unpublished. You replaced one local commit with an equivalent new one; no collaborator is affected.

## Scenario: "I forgot to include a file in my last commit"

```bash
git add missing.txt
git commit --amend -m "feat: add export with missing dependency"
```
Same reasoning — amend folds the missing file into a new snapshot, replacing the old local commit.

## Explain It Yourself
> Explain to a peer: "What is actually stored inside a commit object, and why is a commit called a *snapshot* rather than a *diff*?" Then explain why changing a commit message changes the commit's hash.

## Common Wrong Mental Models
- **Wrong:** "A commit stores the changes/diff from the previous version."
  **Correct:** A commit stores a *full snapshot* (a tree). Diffs are derived by comparing a commit's tree with its parent's.
- **Wrong:** "`git commit --amend` edits the last commit."
  **Correct:** It creates a *new* commit with the same parent and moves your branch to it. The old commit still exists (in reflog).
- **Wrong:** "The commit hash has no meaning; it's just a random ID."
  **Correct:** The hash is *derived from the commit's entire content* (content-addressing). It encodes the snapshot and its parents, giving integrity and enabling the history DAG.

## When To Use / NOT
- **Use `--amend`:** only for local, unpublished commits (message typos, forgotten files, squashing minor fixes into the prior commit).
- **Never `--amend`:** a commit others have already pulled/pushed. That rewrites published history.

## Quiz
<details>
<summary>1. Name the fields a commit object stores, and explain why the hash is derived from them.</summary>
tree hash, parent hash(es), author, committer, message, timestamps. The hash is computed from all of them (content-addressing), which makes the commit immutable and its history verifiable.
</details>

<details>
<summary>2. Why is a commit a snapshot and not a diff?</summary>
Each commit points to a complete tree representing the entire project at that moment. Diffs are computed on demand by comparing a commit's tree to its parent's, not stored in the commit.
</details>

<details>
<summary>3. When is git commit --amend safe, and what does it actually do?</summary>
Safe only for unpublished local commits. It creates a new commit with the same parent and moves the branch to it (the old commit remains, in reflog). Unsafe once others have pulled the original commit.
</details>

---
> [!info] Next
> [[History/Git Objects]] (how blobs, trees, and commits are stored) — and see the whole section hub at [[Git]].
