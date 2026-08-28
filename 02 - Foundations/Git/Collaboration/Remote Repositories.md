---
title: "Remote Repositories"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Fundamentals/Repository]]"
  - "[[History/References and HEAD]]"
related:
  - "[[Collaboration/Fetch]]"
  - "[[Collaboration/Push]]"
  - "[[Collaboration/Pull]]"
tags:
  - concept
  - git
---

# Remote Repositories

> [!abstract] One-line summary
> A remote is **another Git repository** (usually a bare repo on a server) that you exchange history with via `fetch`/`push`; `origin` is the conventional name for it, and remote-tracking refs (`origin/main`) record what you last saw there.

## What a "Remote" Actually Is

A remote is simply **another repository** — same objects, same references — that you synchronize with. It is not special software; it's a peer. "Remote" just means "not on this machine."

- **Local** — your repo (usually non-bare, with a working tree).
- **Remote** — a repo elsewhere (usually **bare**, so it can accept pushes without a working tree — see [[Fundamentals/Repository]]).

Git talks to remotes over protocols: SSH, HTTPS, or a local path. When you `git clone`, you copy the remote's object database and references into a new local repo, and record the source as a remote.

## `origin` and Named Remotes

- `git clone <url>` automatically names the source **`origin`**.
- A remote is just a named entry in `.git/config` holding a URL (and optionally fetch/push refspecs).
- You can add others: `git remote add upstream <url>` (the common "fork + upstream" pattern).

```bash
git remote -v                 # list remotes and their URLs
git remote add upstream <url> # add a second remote
```

## Remote-Tracking Refs

When Git talks to a remote, it records what it saw there in **remote-tracking refs** under `refs/remotes/<remote>/`. For example, `refs/remotes/origin/main`:

- Holds the commit hash that the remote's `main` pointed to **the last time you fetched**.
- Is **local** — it's your memory, not live state.
- Updates only when you run `git fetch` (or `git pull`, which fetches).
- Is *not* the same as your `main` branch. `git status` uses the difference between `main` and `origin/main` to tell you "your branch is ahead of/behind origin/main."

```mermaid
flowchart LR
    subgraph You[Your local repo]
        LOCAL_MAIN["main"]
        O_M["refs/remotes/origin/main<br/>(your memory of remote)"]
    end
    subgraph Server[Remote (origin)]
        R_MAIN["main"]
    end
    O_M -. "git fetch updates this" .-> R_MAIN
    LOCAL_MAIN -. "git push updates" .-> R_MAIN
    LOCAL_MAIN <-. "git pull / merge/rebase" .-> O_M
```

## Bare Remotes and Why They're Bare

A **bare repository** has no working tree — only the object database and refs. Remotes (GitHub, GitLab, a VPS) are bare because:

- Pushing to a repo *with* a checked-out branch is refused ("cannot update the current branch" / non-fast-forward). There's no one sitting there to resolve conflicts or check out files.
- A bare repo simply stores and serves objects/refs — exactly what a shared host needs.

When you `git push`, the server updates its `main` ref and its object database; it never checks out files.

## The Core Synchronization Model

```mermaid
sequenceDiagram
    participant You as Your repo
    participant Origin as Remote (origin)
    You->>Origin: git push (send objects + update remote refs)
    Origin-->>You: git fetch (download objects + update refs/remotes/origin/*)
    You->>Origin: git pull (fetch + merge/rebase into your branch)
```

- **`fetch`**: download the remote's new objects and update remote-tracking refs. Doesn't touch your working tree or branches.
- **`pull`**: `fetch` + integrate (merge or rebase) into your current branch.
- **`push`**: upload your objects and ask the remote to move its refs.

Each is covered in its own note — see [[Collaboration/Fetch]], [[Collaboration/Pull]], [[Collaboration/Push]].

## Scenario: The "fork + upstream" pattern

**Situation:** You forked a project on GitHub. You have your fork as `origin` and want to track the original as `upstream`.

```bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git checkout main
git merge upstream/main        # or: git pull upstream main
# later, sync your fork's main with upstream's latest
git push origin main
```
The two remotes let you pull from the original while pushing only to your fork.

## Explain It Yourself
> Explain to a peer: "What is a remote, why is it usually bare, and what is a remote-tracking ref (origin/main) as opposed to your local main?"

## Common Wrong Mental Models
- **Wrong:** "A remote is a special kind of Git software that behaves differently."
  **Correct:** A remote is just another Git repository you exchange history with. Same data model.
- **Wrong:** "`origin/main` is the same as my `main` branch."
  **Correct:** `origin/main` is a *local remote-tracking ref* — your memory of the remote's state after the last fetch. It updates only on fetch, independent of your `main`.
- **Wrong:** "You must be online to work with Git."
  **Correct:** All commits/branches are local. You only need the remote to push/pull (fetch). You can work fully offline.
- **Wrong:** "Pushing updates both the remote and your local branches."
  **Correct:** Push only sends to the remote. Your local `main` is unchanged by a push (unless it's the same branch you're on).

## Quiz
<details>
<summary>1. Why are shared remotes almost always bare repositories?</summary>
A bare repo has no working tree, so it can accept pushes without trying to check out files. Pushing to a non-bare repo with the branch checked out is refused.
</details>

<details>
<summary>2. What is origin/main, and when does it update?</summary>
It's a local remote-tracking ref recording where the remote's main pointed at the last fetch. It updates only when you fetch (or pull).
</details>

<details>
<summary>3. Can you commit and branch while offline?</summary>
Yes. All commits and branches are local. You only need the remote for push/fetch (pull). Offline work is fully supported.
</details>

<details>
<summary>4. What does git remote add upstream do, and when would you use it?</summary>
Adds a second remote named 'upstream' pointing at another URL. Used in the fork pattern to track the original repo while pushing only to your fork (origin).
</details>

---
> [!info] Next
> [[Collaboration/Fetch]]
