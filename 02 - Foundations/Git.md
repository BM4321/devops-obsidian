---
title: "Git"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Command Line]]"
  - "[[Linux Basics]]"
related:
  - "[[Software Development Lifecycle]]"
  - "[[CI-CD]]"
  - "[[Linux Basics]]"
tags:
  - concept
  - git
---

# Git — The Complete Self-Teaching Section

> [!abstract] Purpose
> Git is not a command list. It is an **object database plus a graph of history plus a set of pointer-moving commands**. This section teaches Git the way you should understand a production system: what it is, why it exists, how it works internally, what can go wrong, and how to make design decisions with it. Work through the notes in order. Every note is interconnected, ends with retrieval practice, and assumes you can reproduce — not just recognize — the concepts.

**Depth target:** Level 4 (Architectural Understanding). You will be able to design a Git-based workflow and CI/CD pipeline for a real team, not just type commands.

---

## The One-Sentence Mental Model You Must Internalize

> **Git is a content-addressed store of immutable objects, arranged in a directed acyclic graph (DAG) of commits, where **branches and HEAD are just lightweight movable pointers** into that graph, and every local operation happens first against a local object database before anything ever reaches a remote.**

If you can truly hold that sentence and unpack each clause, you already understand more about Git than most working developers. The rest of this section teaches you how to unpack it, and how to make it operational.

---

## What Version Control Actually Is

Version control (VC) is a system that records the state of a set of files over time, so that you can:

- Revisit any past state.
- Understand **what** changed, **when**, and **why**.
- **Parallelize** work (multiple people, multiple experiments) without stepping on each other.
- **Recover** from mistakes and catastrophic loss.
- Attribute changes to authors, enabling review and accountability.

See [[Fundamentals/What is Version Control]] for the full treatment: the problems that existed *before* version control (copies of folders named `backup_final_v2`, overwriting a colleague's work, "works on my machine" divergence), and why Git's **distributed** model won over centralized ones like SVN and CVS.

**The critical insight:** version control is not "backup." Backup preserves bytes; version control preserves *meaning* — the relationship between states and the reasoning behind them (commit messages). Git optimizes for that meaning over raw storage.

---

## The Complete Workflow, At A Glance

This is the pipeline every `git` command you type participates in. Read it, then study the individual notes.

```mermaid
flowchart LR
    subgraph Local
        WT[("Working Tree")]
        IDX[("Index / Staging Area")]
        ODB[("Object Database<br/>commits · trees · blobs")]
        REF[("References<br/>branches · tags · HEAD")]
    end

    WT -->|"git add"| IDX
    IDX -->|"git commit"| ODB
    ODB -->|"git branch / git update-ref"| REF

    subgraph Remote
        REM[(("Remote Object DB"))]
    end

    REF -->|"git push"| REM
    REM -->|"git fetch"| ODB
    REM -->|"git pull (fetch + merge/rebase)"| ODB
```

Each arrow is covered in detail:

| Transition | Command | Changes what | Note |
|-----------|---------|--------------|------|
| Working Tree → Index | `git add` | **Index** (staging area snapshot) | [[Fundamentals/Working Tree and Staging Area]] |
| Index → Object DB | `git commit` | **New commit object + branch/HEAD moves** | [[Fundamentals/Commits]] |
| Object DB → References | `git branch` / `git switch` | **Pointers move** (no new data) | [[Branching/Branches]] |
| Local → Remote | `git push` | **Remote refs + remote objects** | [[Collaboration/Remote Repositories]] · [[Collaboration/Push]] |
| Remote → Local | `git fetch` | **Local objects + remote-tracking refs** | [[Collaboration/Fetch]] |
| Remote → Local + integrate | `git pull` | fetch + merge/rebase | [[Collaboration/Pull]] |

**What is actually happening at each step** is the subject of the section. Do not skip the "Under the Hood" parts — that is where the mental model forms.

---

## The Section Map (read in this order)

### 1. Fundamentals — what Git is and the core pipeline
- [[Fundamentals/What is Version Control]] — the problem Git solves; centralized vs distributed.
- [[Fundamentals/Git Mental Model]] — content-addressing, immutable objects, pointers.
- [[Fundamentals/Repository]] — what a `.git` directory actually is; local vs bare vs remote.
- [[Fundamentals/Working Tree and Staging Area]] — the three "trees" and why staging exists.
- [[Fundamentals/Commits]] — what a commit is, what it captures, why messages matter.

### 2. History — the object model that makes it all work
- [[History/Git Objects]] — blobs, trees, commits, tags; content-addressing and hashes.
- [[History/DAG and History]] — why history is a directed acyclic graph, and why hashes change.
- [[History/References and HEAD]] — branches/tags/HEAD as movable pointers; detached HEAD.
- [[History/Reflog]] — the safety net; every pointer move is logged.

### 3. Branching — diverging and integrating work
- [[Branching/Branches]] — cheap, parallel lines of work.
- [[Branching/Merge]] — integrating histories; fast-forward vs three-way merge.
- [[Branching/Merge Conflicts]] — what a conflict is, why it happens, how to resolve.
- [[Branching/Rebase]] — rewriting history; when safe, when catastrophic.
- [[Branching/Cherry Pick]] — transplanting individual commits.

### 4. Recovery — undoing and reconstructing
- [[Recovery/Reset, Restore, Revert]] — the three undo commands compared; which tree each touches.
- [[Recovery/Detached HEAD]] — what it is, why it's dangerous, how to recover.

### 5. Collaboration — sharing work with a team
- [[Collaboration/Remote Repositories]] — bare remotes, remotes, remote-tracking refs.
- [[Collaboration/Fetch]] — downloading objects without integrating.
- [[Collaboration/Pull]] — fetch + integrate; `--rebase` vs `--ff-only`.
- [[Collaboration/Push]] — uploading; the dangers of force-push.
- [[Collaboration/Workflows and Branching Strategies]] — GitFlow, GitHub Flow, Trunk-Based; when to use which.
- [[Collaboration/Git in Team Settings]] — code review, protected branches, etiquette.

### 6. Advanced — beyond daily use
- [[Advanced/Git Internals and Packfiles]] — object storage, `.git` layout, compression.
- [[Advanced/Git Bisect]] — finding the commit that introduced a bug.
- [[Advanced/Git Hooks]] — automation and gating.
- [[Advanced/Git in CI-CD]] — how Git drives pipelines, SHAs as build artifacts.

### 7. Practice — make it stick
- [[Scenarios and Exercises]] — realistic, progressive scenarios with reasoning.
- [[Reasoning Quizzes]] — questions that test understanding, not memorization.

---

## The Failure Modes You Will Eventually Hit (all covered later)

- Corrupted repository / lost commit → [[History/Reflog]] · [[Advanced/Git Internals and Packfiles]]
- Accidental force-push of a shared branch → [[Collaboration/Push]] · [[History/Reflog]]
- A secret committed → [[Recovery/Reset, Restore, Revert]] · [[Collaboration/Push]] · [[Security/Secrets Management]]
- A six-month-old feature branch → [[Branching/Merge]] · [[Branching/Rebase]]
- A merge conflict you can't untangle → [[Branching/Merge Conflicts]]
- A bad rebase → [[History/Reflog]] · [[Recovery/Detached HEAD]]
- A regression introduced 10 commits ago → [[Advanced/Git Bisect]]

Do not read these "when you need them" — read them *now*, so that when something breaks you already know the shape of the recovery, instead of frantically searching.

---

## How to Use This Section for Maximum Retention

1. **Read actively.** After each note, close the file and answer its **Explain It Yourself** prompt from memory (retrieval practice). Write your answer down.
2. **Do the commands yourself.** Git cannot be learned by reading. Every note with commands assumes you run them in a scratch repo. The [[Scenarios and Exercises]] note is designed to be *performed*, not skimmed.
3. **Use the comparison tables.** Many notes reduce to "which pointer moves and which tree changes." Being able to rebuild those tables from memory is a strong signal you understand.
4. **Connect to the rest of the curriculum.** Git is the substrate of [[Software Development Lifecycle]] and [[CI-CD]]. Your Git discipline directly determines your deployability, your ability to bisect production regressions, and your team's ability to review work. See the graph view for the surrounding context.

---

## Explain It Yourself
> Without looking at any note, explain: "Why is a branch just a pointer, and why does that make branching nearly free in Git?" Then explain what changes internally when you run `git commit`.

## Common Wrong Mental Models
- **Wrong:** "A branch is a copy of the code."
  **Correct:** A branch is a named reference pointing to a commit. Copying the code would be storage- and time-expensive; pointing is O(1). See [[Branching/Branches]].
- **Wrong:** "Git stores a full copy of every file for every commit."
  **Correct:** Git stores immutable *objects* (blobs for content, trees for structure) and reuses identical content via content-addressing. See [[History/Git Objects]].
- **Wrong:** "`git pull` is just `git fetch`."
  **Correct:** `git pull` = `git fetch` **plus** integration (merge or rebase). They operate on different things. See [[Collaboration/Pull]].

---

## Related Concepts
- [[Software Development Lifecycle]] — where version control fits in the process.
- [[CI-CD]] — Git feeds pipelines; SHAs identify builds.
- [[Command Line]] · [[Linux Basics]] — the environment Git runs in.
- [[Security/Secrets Management]] — why committed secrets are dangerous.

---

> [!info] Review
> Practice in [[LAB — Set Up the Toolchain]]. Perform the [[Scenarios and Exercises]] note, then take the [[Reasoning Quizzes]].

---
> [!info] Next
> [[Linux Basics]] · Back to [[Software Architecture Roadmap]]
