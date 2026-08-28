---
title: "Fetch"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Collaboration/Remote Repositories]]"
  - "[[History/References and HEAD]]"
related:
  - "[[Collaboration/Pull]]"
  - "[[Collaboration/Push]]"
tags:
  - concept
  - git
---

# Git Fetch

> [!abstract] One-line summary
> `git fetch` **downloads** the remote's new commits and updates your remote-tracking refs (`origin/main`), **without touching your working tree or local branches** — it's the non-destructive way to learn what's new upstream before you integrate.

## What Fetch Does

```bash
git fetch origin          # download origin's objects + update refs/remotes/origin/*
git fetch                 # fetch all configured remotes
git fetch --all           # all remotes, all branches
```

Mechanically, `fetch`:
1. Connects to the remote and identifies commits you don't have.
2. **Downloads** those objects (commits, trees, blobs) into your object database.
3. **Updates remote-tracking refs** (`refs/remotes/origin/*`) to reflect the remote's current state.
4. **Does nothing else** — no merge, no rebase, no working-tree change.

## Why Fetch Matters

Fetch is the **safe, read-only-looking** way to check on collaborators without disturbing your work. Because it never integrates, it can never cause a conflict, never change your files, and never break your working tree.

It also enables the "look before you leap" workflow:
```bash
git fetch origin
git log main..origin/main       # what's on origin/main that I don't have?
git diff main origin/main       # how do my changes differ from theirs?
```

`git status` uses the data fetch stored to tell you how your branch relates to the remote (ahead/behind).

## Fetch vs Pull vs Push — The Core Distinction

| Command | Downloads? | Uploads? | Integrates? | Changes working tree? |
|---------|:---:|:---:|:---:|:---:|
| `fetch` | ✔ | ✗ | ✗ | ✗ |
| `pull` | ✔ (via fetch) | ✗ | ✔ (merge/rebase) | ✔ (maybe) |
| `push` | ✗ | ✔ | ✗ | ✗ (on remote) |

**`pull` = `fetch` + integrate.** If you only need to *look*, fetch is the correct, safest tool. Pull is a convenience that assumes you want to integrate now.

## Scenario: "I want to see what my teammate pushed without messing up my work"

```bash
git fetch origin
git log main..origin/main        # inspect their new commits
git diff origin/main main        # see their changes vs mine
# decide whether to pull/rebase/merge — on my terms
```
Because fetch didn't touch anything, you remain free to choose your integration strategy.

## Scenario: "My branch says 'behind origin/main' — what does that mean?"

`git status` reports ahead/behind *based on the last fetch*. If you're "behind," the remote has commits you don't have yet. Fetch to update your knowledge, then integrate (pull/rebase/merge) on your terms.

## Under the Hood

Fetching updates `refs/remotes/origin/main`, which is why `origin/main` "moves" even though your `main` doesn't. The downloaded objects are added to your object database and become reachable via the remote-tracking ref (and the reflog) — so a fetch effectively also **backs up** the remote's state into your local history, which is useful for recovery (see [[History/Reflog]]).

## Explain It Yourself
> Explain to a peer: "What exactly does git fetch update, and why is it non-destructive compared to git pull?"

## Common Wrong Mental Models
- **Wrong:** "`git fetch` merges the remote changes into my branch."
  **Correct:** Fetch only downloads objects and updates remote-tracking refs. Integration (merge/rebase) is separate — that's `pull`.
- **Wrong:** "`git fetch` updates my local branches."
  **Correct:** It updates `origin/main` (remote-tracking), not your `main`. Your working tree and local branches are untouched.
- **Wrong:** "`git pull` is just a faster `git fetch`."
  **Correct:** Pull is fetch **plus integration**. They are different operations with different effects.

## Quiz
<details>
<summary>1. What three things does git fetch do?</summary>
Download the remote's new objects; update remote-tracking refs (origin/main); leave the working tree and local branches untouched.
</details>

<details>
<summary>2. What's the difference between git fetch and git pull?</summary>
Pull = fetch + integrate (merge or rebase) into your current branch, possibly changing your working tree. Fetch only downloads and updates remote-tracking refs.
</details>

<details>
<summary>3. How do you see what a teammate pushed without integrating it?</summary>
`git fetch origin`, then inspect `git log main..origin/main` and `git diff main origin/main` — all before choosing to integrate.
</details>

---
> [!info] Next
> [[Collaboration/Pull]]
