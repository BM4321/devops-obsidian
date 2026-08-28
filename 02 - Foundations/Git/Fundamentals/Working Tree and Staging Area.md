---
title: "Working Tree and Staging Area"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Fundamentals/Git Mental Model]]"
  - "[[Fundamentals/Repository]]"
related:
  - "[[Fundamentals/Commits]]"
  - "[[Recovery/Reset, Restore, Revert]]"
tags:
  - concept
  - git
---

# Working Tree and Staging Area

> [!abstract] One-line summary
> The working tree is the files on disk you edit; the staging area (index) is an intermediate snapshot of *intended* changes; `git add` moves content from the first into the second, and `git commit` freezes the second. Staging is what lets you craft a commit from only *part* of your changes.

## The Two Trees

| | Working Tree | Index / Staging Area |
|---|---|---|
| What it is | The actual files on disk, as your editor sees them | A snapshot of what your *next commit* will contain |
| Changes with | Your edits (save in editor) | `git add` (stage) / `git restore` (unstage) |
| `git commit` reads | ✗ (ignored) | ✓ (this is what gets committed) |
| Analogy | Scratch space / current view | The "tray" of things you intend to ship |

```mermaid
flowchart LR
    WT[("Working Tree")]
    IDX[("Index / Staging")]
    C[("Commit snapshot")]
    WT -->|"git add"| IDX
    IDX -->|"git commit"| C
    IDX -->|"git restore --staged"| WT
    WT -->|"git restore (discard)"| WT
```

## Why Does Staging Exist at All?

This is the "WHY" question that separates real understanding from rote commands. The index exists because **you rarely want a commit to be a literal dump of your working tree**. Staging gives you three superpowers:

1. **Selective commits.** You fix a bug in file A and a typo in file B during one editing session. With staging, you `git add` A and commit "fix: ...", then `git add` B and commit "docs: ...". Each commit is a coherent, reviewable unit of change.
2. **Partial staging.** `git add -p` lets you stage only *some hunks* of a file. You can split one messy edit into two clean commits.
3. **Review before commit.** `git diff` (working vs index) and `git diff --staged` (index vs HEAD) let you inspect exactly what you're about to commit before you freeze it.

Without staging, every commit would be "whatever I last edited," which is exactly how you get the messy, unreviewable, hard-to-bisect history that senior engineers hate.

## The `git status` States

`git status` tells you where each change sits. The vocabulary is essential:

- **Untracked:** a file Git has never seen. It lives in the working tree but not in the index or any commit. `git add` makes it tracked.
- **Staged:** a change in the index, not yet committed.
- **Modified (unstaged):** a change in the working tree, relative to the index.
- **Tracked, unmodified:** clean.

```mermaid
stateDiagram-v2
    [*] --> Untracked
    Untracked --> Staged: git add
    [*] --> Modified: edit tracked file
    Modified --> Staged: git add
    Staged --> Modified: git restore --staged
    Staged --> [*]: git commit
    Staged --> [*]: git restore (discard)
```

## Core Commands With What Each Touches

```bash
git add file.txt        # working tree -> index (stage the change)
git add -p file.txt     # stage only selected hunks
git restore file.txt    # index -> working tree (discard unstaged edits)
git restore --staged file.txt  # HEAD -> index (unstage; file stays)
git diff                # working tree vs index (what's NOT yet staged)
git diff --staged       # index vs HEAD (what WOULD be committed)
git diff HEAD           # working tree vs HEAD (both changes combined)
```

### Reading the diff correctly
- `git diff` shows unstaged changes (working vs index).
- `git diff --staged` (a.k.a. `--cached`) shows what you've staged (index vs last commit).
- If you `git add` then `git diff` shows *nothing* — because working and index now agree. This trips everyone up. The change is staged; view it with `--staged`.

## Realistic Scenario: Splitting a Session Into Clean Commits

**Situation:** You fixed a bug in `auth.py` and, in the same sitting, added a feature to `report.py`. `git status` shows both modified.

**Desired:** two commits, one per concern.

```bash
git add auth.py
git commit -m "fix: correct token refresh race"
git add report.py
git commit -m "feat: add quarterly report export"
git status   # clean
```

**What if one file has two unrelated changes?** Use `git add -p auth.py`, then `h`/`s` to select the hunks belonging to the bug fix, commit them, then `git add auth.py` (the rest) and commit the remainder. This is a genuinely senior habit.

## Under the Hood: What `git add` Actually Does

`git add` does three things:

1. **Blob-izes** the file content into the object database (creating/ reusing a blob).
2. **Updates the index** entry for that path to point to the new blob, with the new file metadata (mode, mtime, size).
3. Records the pre-image so Git knows what changed.

Crucially, **`git add` does not touch HEAD or any commit.** It only stages. This is why `git add` + `git commit` must both happen — add prepares the index, commit freezes it.

## Explain It Yourself
> Explain to a peer: "Why does Git have a staging area at all, and what would be lost (in terms of commit quality) if every commit were just a dump of the working tree?" Then explain what `git diff` vs `git diff --staged` show and why.

## Common Wrong Mental Models
- **Wrong:** "`git commit` saves my current files."
  **Correct:** It saves the *index*. Edited-but-unstaged files are excluded.
- **Wrong:** "`git add` commits my work."
  **Correct:** `git add` only stages. Nothing is committed until `git commit`.
- **Wrong:** "After `git add`, `git diff` shows my change."
  **Correct:** After `git add`, working and index agree, so `git diff` (working vs index) is empty. The change is now staged; view it with `git diff --staged`.

## Quiz
<details>
<summary>1. You edited two files. You git add only one and commit. What happens to the other file's edit?</summary>
It stays as an unstaged modification in the working tree — not committed. The commit contains only the staged file's change. This is selective commit in action.
</details>

<details>
<summary>2. After git add file.txt, why does git diff show nothing?</summary>
Because `git diff` compares working tree vs index. Staging made them agree, so there's no unstaged difference. To see the staged change, use `git diff --staged`.
</details>

<details>
<summary>3. What is the point of git add -p?</summary>
It lets you stage only selected hunks of a file, so you can split one editing session with mixed changes into multiple clean, coherent commits.
</details>

---
> [!info] Next
> [[Fundamentals/Commits]]
