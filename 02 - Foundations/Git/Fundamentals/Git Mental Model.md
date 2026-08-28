---
title: "Git Mental Model"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Fundamentals/What is Version Control]]"
related:
  - "[[History/Git Objects]]"
  - "[[History/References and HEAD]]"
  - "[[Fundamentals/Repository]]"
tags:
  - concept
  - git
---

# Git Mental Model

> [!abstract] One-line summary
> Everything about Git is explained by one idea: Git is a **content-addressed store of immutable objects** arranged in a **DAG of commits**, manipulated by **moving lightweight references** (branches, tags, HEAD) — and every local operation happens against a local object database.

If you hold only one mental model, hold this one. Almost every Git command becomes an instance of a small set of operations: *create an object, add an object to a graph, move a pointer, or integrate two graphs.*

## The Three Pillars

### 1. Content-Addressed Immutable Objects
An object's identity is its content. Git hashes a file's bytes with SHA-1 (and optionally SHA-256) and *uses that hash as the object's name*. If you change a single byte, you get a different hash, hence a different object. Objects are **immutable** — they are never edited, only created. See [[History/Git Objects]].

**Why this matters:** It gives you *integrity for free*. You can verify history by recomputing hashes. It also gives you *deduplication*: identical content is stored once. And it means *history is append-only* — you never modify the past, you add new commits and move pointers.

### 2. History Is a DAG of Commits
A commit points to its parent commit(s). Multiple commits form a **directed acyclic graph** — directed (each commit points back to its parents), acyclic (a commit can never be its own ancestor). A merge commit has *two* parents, which is why the graph branches and rejoins. See [[History/DAG and History]].

### 3. References Are Movable Pointers
Branches, tags, and HEAD are **references** — lightweight labels pointing at a commit. Moving a branch is just changing what a label points to. This is why branching is nearly free: you're not copying anything, just writing a 40-character hash into a pointer. See [[History/References and HEAD]].

---

## The Three "Trees" (the second crucial model)

Most everyday commands manipulate one or more of three snapshots. Confusing them is the #1 source of Git accidents. Commit these to memory:

| Tree | What it is | Analogous to |
|------|-----------|--------------|
| **Working Tree** | The files you actually see and edit on disk. | Your "current view / scratch space." |
| **Index / Staging Area** | A snapshot of *intended* next commit. | The "tray" where you gather what to ship. |
| **HEAD** | The tree of the commit your branch currently points to (i.e., the last commit). | "The official last saved state." |

```mermaid
flowchart LR
    WT[("Working Tree<br/>(on disk)")]
    IDX[("Index<br/>(staging area)")]
    HEAD["HEAD<br/>(last commit)"]
    WT -->|"git add"| IDX
    IDX -->|"git commit"| HEAD
    HEAD -->|"git checkout/switch -f<br/>populates"| WT
```

The command family `reset` / `restore` / `revert` differs precisely in *which of these trees* it touches — this is the subject of [[Recovery/Reset, Restore, Revert]].

---

## The Operational Loop (commit → branch → push)

Let's trace the complete local → remote loop with the mental model in hand.

```mermaid
sequenceDiagram
    participant WT as Working Tree
    participant IDX as Index
    participant ODB as Object DB
    participant REF as Branch/HEAD
    participant R as Remote
    WT->>IDX: git add (stage snapshot of chosen files)
    IDX->>ODB: git commit (freeze index → new commit object)
    ODB->>REF: move branch ref + HEAD to new commit
    REF->>R: git push (send objects + update remote ref)
    R-->>ODB: git fetch (download objects + remote-tracking refs)
```

1. **Working Tree → Index (`git add`).** You declare "these files are ready to be part of the next snapshot." Git copies their content into the index. Nothing is committed yet.
2. **Index → Object DB (`git commit`).** Git freezes the *index* (not the working tree!) into a new commit object, which records: author, committer, timestamp, message, the tree (the directory structure of the snapshot), and the parent commit. See [[Fundamentals/Commits]].
3. **Object DB → References.** Git moves your current branch pointer (and HEAD) to the new commit. **No file is copied; a pointer moves.**
4. **Local → Remote (`git push`).** Git sends the new objects to the remote and asks it to move the remote branch pointer. If the remote has commits you don't, the push is rejected (non-fast-forward) — this is the safety mechanism that prevents clobbering. See [[Collaboration/Push]].
5. **Remote → Local (`git fetch`).** Git downloads the remote's new objects and updates *remote-tracking refs* (`origin/main`) — without touching your working tree. `git pull` adds an integration step on top. See [[Collaboration/Fetch]] and [[Collaboration/Pull]].

---

## Why "Just a Pointer" Makes Git Powerful (and Dangerous)

Because a branch is just a pointer:

- **Branching/merging is cheap** — O(1) pointer writes and object creation, regardless of repository size.
- **History is rewritable** — a pointer can point to a *different* set of commits (`git rebase`, `git reset --hard`, `force-push`). This is powerful for crafting clean history and *dangerous* because it changes what others see. Once you *publish* a commit and others build on it, rewriting is rewriting *their* foundation.
- **Nothing is truly lost while reachable or logged** — as long as an object is referenced (by a branch, tag, reflog, or even an in-flight operation) it survives. The [[History/Reflog]] is the emergency map of pointer movements.

The mental model therefore carries an ethical rule of thumb:

> **Local history is yours to rewrite. Published history is a shared contract — rewrite it only with discipline and consent.**

---

## The Data-Model Command Map

Keep this map in mind as you read the whole section:

| Command family | Core mental operation |
|----------------|----------------------|
| `add` / `restore` (index) | Move content between Working Tree and Index |
| `commit` | Freeze Index → new commit object; move branch/HEAD |
| `branch` / `switch` / `tag` | Create or move a pointer |
| `merge` / `rebase` / `cherry-pick` | Integrate graphs |
| `reset` / `revert` | Move HEAD / create compensating commit |
| `fetch` / `pull` / `push` | Exchange objects and refs with a remote |

If a command confuses you, ask: *"What objects does it create? What pointer(s) does it move? Which of the three trees does it touch?"* Answering that turns an opaque command into a predictable operation.

## Explain It Yourself
> Explain to a peer: "Why is a Git branch just a pointer, and what does that imply about the cost of branching and the danger of rewriting published history?"

## Common Wrong Mental Models
- **Wrong:** "A branch is a copy of my code."
  **Correct:** A branch is a reference to a commit. No code is copied.
- **Wrong:** "`git commit` saves my current files."
  **Correct:** `git commit` saves the *index* — the snapshot you staged. Files you edited but never `git add`ed are *not* in the commit.
- **Wrong:** "Git keeps every version of every file fully duplicated."
  **Correct:** Git stores immutable, content-addressed objects and reuses identical content (dedup) plus compression. Only changed content is stored anew.
- **Wrong:** "Rewriting history is always bad."
  **Correct:** Rewriting *unpublished local* history is normal and good (it's how you craft clean commits). Rewriting *published shared* history is the dangerous case.

## Quiz
<details>
<summary>1. You edited a file but did not run git add. Does git commit save your edit?</summary>
No. `git commit` freezes the *index*, not the working tree. Unstaged edits are excluded. This is why `add` is a required, meaningful step.
</details>

<details>
<summary>2. Why is creating a branch nearly instant regardless of repository size?</summary>
Because a branch is just a pointer (a file containing a commit hash). Creating one is an O(1) pointer write — no copying of any project content.
</details>

<details>
<summary>3. What does "content-addressed" mean and what two benefits does it give Git?</summary>
It means an object's identity is derived from its content (its hash). Benefits: (1) integrity — you can verify history by recomputing hashes; (2) deduplication — identical content is stored once.
</details>

---
> [!info] Next
> [[Fundamentals/Repository]]
