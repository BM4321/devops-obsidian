---
title: "What is Version Control?"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Git]]"
  - "[[Software Development Lifecycle]]"
tags:
  - concept
  - git
---

# What is Version Control?

> [!abstract] One-line summary
> Version control is a system that records the state of your files over time so you can revisit, understand, parallelize, and recover that work — and Git is the version control system that reimagined the model as a distributed, content-addressed store of immutable snapshots.

## The Problem Before Version Control

Imagine a team of five developers, no version control, one shared file server. The pain is immediate and brutal:

- **Name proliferation:** `report_final.docx`, `report_final_v2.docx`, `report_FINAL_really.doc`, `report_final_2025_ok_this_one.docx`. Nobody can tell which is current.
- **Lost work:** Alice edits a shared file. Bob opens the old copy, edits it, saves — silently overwriting Alice's changes. Alice's work is *gone* and neither of them even knows it happened.
- **No blame, no reasoning:** When a bug appears, you can't answer "what changed?" Let alone "why?" There is no history, so there is no causal trail.
- **No parallel work:** Two people cannot productively work on the same file simultaneously. They serialize, wait, and merge by hand-copying.
- **No recovery:** There is no "undo the last week." A bad edit or a deleted directory is permanent.

Copying files into timestamped folders is *not* version control. It fails the moment two people or two experiments overlap, and it cannot answer the question *"what is the relationship between these states?"*

## What Version Control Actually Is

Version control is a system that maintains a **timeline of snapshots** of your project and gives you:

1. **History** — the ability to view any past state.
2. **Diffing** — the ability to see *exactly what changed* between two states.
3. **Attribution** — the ability to see *who changed what and when*.
4. **Concurrency** — the ability for multiple people/experiments to work simultaneously and be merged.
5. **Recovery** — the ability to undo and to reconstruct lost work.
6. **Reversibility** — the ability to try an experiment and abandon it without consequence.

The core value is not "backup." Backup preserves bytes; version control preserves *meaning* — the graph of how states relate, plus the human reasoning (commit messages) attached to each change.

## Centralized vs Distributed Version Control

### Centralized (CVS, SVN)
- **One canonical server** holds the entire history. Clients hold only a *working copy* (the current checkout).
- To commit, you must be online and have permission to write the server.
- If the server dies, so does history. If the server is unavailable, you cannot commit at all.
- History lives in one place — a single point of failure and a single point of contention.
- Branching is expensive (the server stores branches) and often discouraged.

### Distributed (Git, Mercurial)
- **Every clone is a full repository.** Each developer's local copy contains the *entire history* — all commits, all branches, all tags.
- You can commit, branch, and inspect history **offline**, locally, all day.
- The "server" (origin) is just *another peer* you exchange history with, not a gatekeeper.
- There is **no single point of failure**: any clone can reconstruct the project.
- Branching and merging are cheap and designed to be the normal workflow.

```mermaid
flowchart LR
    subgraph Centralized
        S[(Server — one history)]
        A[Client A working copy]
        B[Client B working copy]
        A -->|"commit (needs server)"| S
        B -->|"commit (needs server)"| S
    end
    subgraph Distributed
        C[(Full repo)]
        D[(Full repo)]
        E[(Full repo)]
        C <--> D
        C <--> E
        D <--> E
    end
```

## Git's Historical Design Goals

Git was created in 2005 by Linus Torvalds, initially to manage the Linux kernel, because the kernel project had outgrown the free version control tools of the time (notably BitKeeper, whose license was pulled). The design goals were:

1. **Speed.** Everything — especially branching and merging — must be fast, because the kernel's scale demanded it. Content-addressing and pointer-based branches deliver this.
2. **Distributed.** There must be no single point of failure and no central gatekeeper. Anyone can work anywhere.
3. **Data integrity.** The history must be *provably intact* — corruption must be detected, not silently accepted. This is why commits are content-addressed by hash.
4. **Support for large, nonlinear histories.** Git must handle thousands of concurrent branches and merges gracefully.
5. **Efficiency with huge repositories.** Git uses compression (packfiles) and stores only changed content, so the kernel's massive history stays manageable.

These goals explain almost every "weird" decision in Git. If something seems odd (Why hashes? Why three "trees"? Why is a branch just a pointer?), re-read this list — it is usually the answer.

## Git's Conceptual Model (preview)

- The **repository** is a database of immutable **objects**: blobs (file content), trees (directories), commits (snapshots), and tags.
- A **commit** is a snapshot that points to a tree and to its parent commit(s).
- **History** is a directed acyclic graph (DAG) of commits.
- **Branches, tags, HEAD** are *references* — pointers into that graph. They are not copies of anything.
- The **index/staging area** is an intermediate snapshot between your working tree and a commit.

Each of these is unpacked in depth later. For now, the point is: **Git is a data model, not a tool that "saves versions."** When you understand the data model, the commands become obvious.

## Explain It Yourself
> Explain to a non-technical colleague: "What problem did version control solve, and why was Git's *distributed* design a breakthrough over centralized systems?" Use the single-point-of-failure idea.

## Common Wrong Mental Models
- **Wrong:** "Version control is just backup."
  **Correct:** Backup preserves bytes; version control preserves a *graph of meaning* — history, diffs, attribution, and reasoning. Backup doesn't let two people merge work.
- **Wrong:** "With Git, the server (origin) is required to commit."
  **Correct:** In Git every commit is local. origin is just a peer you push to / fetch from. The centralized model requires the server to commit; Git does not.
- **Wrong:** "Git keeps a full copy of everything on every machine, so it's wasteful."
  **Correct:** Git is distributed in the sense that *history* is replicated, but it compresses (packfiles) and content-addressing deduplicates identical content. It is far more efficient than naive full-copy backup.

## When To Use / When NOT To Use
- **Use:** any source code, any text that benefits from history and collaboration. This is effectively always for software.
- **Not ideal for:** large binary assets (Git stores them poorly; use LFS or object storage), generated artifacts (should be reproducible, not stored), and secrets (never commit them — see [[Security/Secrets Management]]).

## Related Concepts
- [[Git]] — the section hub.
- [[Software Development Lifecycle]] — where version control sits in the process.
- [[CI-CD]] — Git's history feeds automated pipelines.

## Quiz
<details>
<summary>1. What is the single biggest operational difference between centralized (SVN) and distributed (Git) version control?</summary>
Where history lives. In centralized, history lives only on the server (a single point of failure, and commits need the server). In distributed, every clone holds the full history — no single point of failure, commits are fully local, and origin is just a peer.
</details>

<details>
<summary>2. Why was speed a primary design goal for Git?</summary>
Because Git was built to manage the Linux kernel — a huge, heavily branched, nonlinear history. Content-addressed objects and pointer-based branches make branch/create/merge operations near-instant at that scale.
</details>

<details>
<summary>3. "Git is just a way to save my files." Why is this a harmful mental model?</summary>
It hides the data model (objects, DAG, references, index). With the "just saving files" model, commands like `reset`, `rebase`, and `reflog` are mysterious and dangerous. With the data-model view, they become obvious pointer/tree manipulations.
</details>

---
> [!info] Next
> [[Fundamentals/Git Mental Model]]
