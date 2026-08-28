---
title: "Git Internals and Packfiles"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[History/Git Objects]]"
  - "[[Fundamentals/Repository]]"
related:
  - "[[History/Reflog]]"
  - "[[Advanced/Git Bisect]]"
tags:
  - concept
  - git
---

# Git Internals and Packfiles

> [!abstract] One-line summary
> Git's object database grows; **packfiles** are how Git compresses and stores many objects as one delta-encoded bundle, and **garbage collection** (gc) is how unreachable objects are finally removed — understanding this explains Git's speed, efficiency, and recovery window.

## Why Git Needs Packfiles

Naively, every object is stored as a **loose object** — one gzip-compressed file per object in `.git/objects/xx/…`. As history grows, loose objects become wasteful: thousands of tiny files, each gzipped independently, with no cross-object compression.

**Packfiles** solve this:
- Many objects are combined into a single `.pack` file (plus a `.idx` index for fast lookup).
- Git **delta-compresses**: it stores the *difference* between similar objects (e.g., a file's successive versions) rather than full copies, plus the full "base" object. This is why Git can hold huge histories compactly.

```mermaid
flowchart LR
    subgraph Loose
        L1["object a2b3…<br/>(gzip, full content)"]
        L2["object f9e8…<br/>(gzip, full content)"]
    end
    subgraph Packed
        P["single .pack file<br/>delta-encoded chain"]
        PI[".idx index"]
    end
    Loose -->|"git gc / repack"| Packed
```

## When Packing Happens

- **`git gc`** (automatic housekeeping, or run manually) repacks loose objects into packfiles and prunes unreachable objects.
- **`git repack -a -d`** forces a full repack.
- Git auto-runs gc periodically; you rarely need to invoke it, but understanding it matters for the recovery window.

## Garbage Collection and the Recovery Window

This connects directly to [[History/Reflog]]:

- **Reachable** objects (from refs, reflog, index, etc.) are kept.
- **Unreachable** objects (e.g., a deleted branch's commits not in any reflog) are candidates for removal.
- `git gc` prunes unreachable objects that are **older than a grace period** (default 2 weeks), and expires reflog entries (90 days reachable / 30 days unreachable).

**Practical implication:** a "deleted" commit is recoverable via the reflog **until gc prunes it**. After that, it's gone. This is why you should act quickly on recovery and never assume the reflog protects forever.

## The `.git` Layout (Full View)

```
.git/
├── HEAD                     # current pointer (symbolic or detached)
├── config                   # repo-local settings
├── description              # used by hosting tools
├── index                    # staging area (binary snapshot)
├── hooks/                   # client-side hook scripts (Advanced/Git Hooks)
├── objects/
│   ├── xx/                  # loose objects (2-hex dir)
│   └── pack/                # .pack + .idx files
├── refs/
│   ├── heads/               # local branches
│   ├── remotes/             # remote-tracking refs
│   └── tags/                # tags
└── logs/                    # reflogs (History/Reflog)
```

## Inspecting Internals (proof, not theory)

```bash
git cat-file -p HEAD          # what's in the commit object
git cat-file -t HEAD          # its type
git count-objects -v          # loose + packed object counts
git verify-pack -v .git/objects/pack/*.idx  # inspect the pack
```

These let you *observe* the object database directly, reinforcing the mental model ([[History/Git Objects]]).

## Corruption and Integrity

Because objects are content-addressed ([[History/Git Objects]]), Git detects corruption automatically:
```bash
git fsck                       # verify object database integrity
```
If an object's content doesn't match its hash, `fsck` reports it. This is the integrity guarantee that comes from content-addressing.

## Explain It Yourself
> Explain to a peer: "Why does Git use packfiles, how does delta-encoding reduce storage, and why does garbage collection define your recovery window?"

## Common Wrong Mental Models
- **Wrong:** "Git stores a full copy of every file in every commit."
  **Correct:** Git stores content-addressed objects and delta-encodes them in packfiles, so only changed content is stored and similar objects share storage.
- **Wrong:** "A 'deleted' commit is gone as soon as I delete the branch."
  **Correct:** It stays as an unreachable object until gc prunes it (default 2+ weeks). Recoverable via reflog until then.
- **Wrong:** "I must run git gc regularly to keep my repo working."
  **Correct:** Git auto-runs gc. Manual gc is mostly for housekeeping/recovery timing, not ongoing operation.

## Quiz
<details>
<summary>1. What problem do packfiles solve and how?</summary>
Loose objects are many tiny, independently-compressed files. Packfiles bundle objects into one file and delta-compress similar ones, drastically reducing storage and lookup overhead.
</details>

<details>
<summary>2. What does git gc do to unreachable objects, and why does that matter?</summary>
After a grace period, it prunes unreachable objects (and expires reflog entries). This defines how long a 'deleted' commit remains recoverable — act within the window.
</details>

<details>
<summary>3. How does Git detect a corrupted object?</summary>
By content-addressing: it recomputes the object's hash and checks it matches its name. `git fsck` runs this verification across the database.
</details>

---
> [!info] Next
> [[Advanced/Git Bisect]]
