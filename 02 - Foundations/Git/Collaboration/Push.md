---
title: "Push"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Collaboration/Remote Repositories]]"
  - "[[History/References and HEAD]]"
related:
  - "[[Collaboration/Pull]]"
  - "[[Collaboration/Fetch]]"
  - "[[History/Reflog]]"
tags:
  - concept
  - git
---

# Git Push

> [!abstract] One-line summary
> `git push` uploads your local objects to the remote and asks it to move its branch references — and Git **refuses non-fast-forward pushes** by default to stop you from clobbering shared history, so force-pushing is the deliberately dangerous exception.

## What Push Does

```bash
git push origin main           # upload main's objects; move origin/main to match
git push -u origin feature/x   # push and set upstream (tracking)
git push --tags                # push tags too
```

Mechanically, `push`:
1. Sends the remote any objects (commits, trees, blobs) it doesn't have.
2. Asks the remote to **move its branch reference** (e.g., `refs/heads/main`) to your commit.

Push is the inverse of fetch: it **uploads** your side and updates the remote's refs. It does not touch your working tree.

## The Fast-Forward Safety Rule

Git's default behavior: **it refuses to update a remote branch if your push is not a fast-forward** — i.e., if the remote has commits you don't have locally. This prevents you from silently **overwriting** someone else's work.

```bash
# remote's main has commits you don't have:
$ git push origin main
To github.com:me/repo.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs
hint: Updates were rejected because the remote contains work that you do
hint: not have locally.
```

**This is a feature.** It forces you to integrate first:
```bash
git pull --rebase     # or git pull (merge), or fetch + merge
git push origin main
```

## Force-Push: The Dangerous Exception

`--force` (or `-f`) tells the remote to **move its branch to your commit regardless**, discarding whatever was there.

```bash
git push --force origin main        # move origin/main to your commit, clobbering
git push --force-with-lease origin main   # SAFER: only force if origin matches what you last saw
```

**Why it's dangerous:** it rewrites shared, published history. Anyone who has the old commits will now diverge permanently. If they've built on them, their work is orphaned.

**`--force-with-lease`** is the disciplined alternative: it refuses to force-push if the remote has moved since you last fetched (i.e., it only clobbers if nothing changed since you looked), preventing you from stomping on work you didn't know about. **Prefer it over bare `--force`.**

## When Is Force-Push Ever OK?

The only genuinely acceptable cases:
- **Private, never-shared branches** (your own feature branch nobody else pulls).
- **`--force-with-lease`** on a branch whose history you *know* is safe to rewrite (e.g., after a review, squashing a PR branch *before* it's merged), and where the team's workflow explicitly permits it (e.g., trunk-based with PRs, or rebasing your own PR branch).

**Never** force-push a branch others build on without explicit team agreement. The "six-month-old feature" and "clean release history" goals are handled by *workflow design*, not by clobbering — see [[Collaboration/Workflows and Branching Strategies]].

## Scenario 1: "My push was rejected — what now?"

```bash
git pull --rebase     # integrate remote changes onto your local commits
git push origin main  # retry — now a fast-forward (or clean merge)
```
Do **not** jump to `--force`. A rejection is Git protecting shared history; resolve the divergence first.

## Scenario 2: "I need to update a PR branch after review (squash/amend)"

On your **own** feature branch (not yet merged, nobody else should be pulling it):
```bash
git rebase -i main     # squash/rewrite your commits
git push --force-with-lease origin feature/x   # update the PR
```
This is the normal, accepted use of force-push: you own the branch, and `--with-lease` protects against stomping a teammate who happened to push to it.

## Scenario 3: "I accidentally committed a secret and pushed it"

**The hard truth:** pushing published a secret to *all* clones; it's compromised. Do **not** just force-push a rewritten history (that alone doesn't un-leak it, and it breaks collaborators).

1. `git revert <commit>` — remove the secret from the code going forward (safe for everyone).
2. **Rotate/revoke the secret** — treat it as leaked regardless of history rewriting (see [[Security/Secrets Management]]).
3. If you must scrub history, use `git filter-repo`/BFG and coordinate *all* clones (advanced, careful).

## Under the Hood: What the Remote Does

The remote (a bare repo) simply:
- Receives objects into its object database.
- Updates the target ref **if the update is a fast-forward** (or forced).

This is why "push" updates a remote *branch*, and why a fetch on your local machine creates `origin/main` (remote-tracking) — push and fetch are mirror-image operations on the same data model ([[Collaboration/Remote Repositories]]).

## Explain It Yourself
> Explain to a peer: "Why does Git reject a non-fast-forward push, what does --force actually do, and why is --force-with-lease safer?" Then explain why force-pushing a shared branch is dangerous.

## Common Wrong Mental Models
- **Wrong:** "`git push` never fails."
  **Correct:** Git rejects non-fast-forward pushes to protect shared history. This is a safety feature, not a bug.
- **Wrong:** "`git push --force` is a normal way to update a branch."
  **Correct:** It rewrites shared history and orphans others' work. Only acceptable on private/unshared branches, ideally with `--force-with-lease`.
- **Wrong:** "Force-pushing removes a leaked secret from history."
  **Correct:** It rewrites the branch but doesn't un-leak the secret — it's in all clones and the reflog. You must rotate/revoke the secret and use `revert` (plus, optionally, filter-repo with full coordination).
- **Wrong:** "Pushing updates my local branch."
  **Correct:** Push only updates the remote's refs. Your local branches are unaffected.

## Quiz
<details>
<summary>1. Why does git refuse a non-fast-forward push?</summary>
Because the remote has commits you don't have. Refusing prevents you from silently overwriting shared history. Integrate first (pull --rebase / pull), then push.
</details>

<details>
<summary>2. What's the difference between git push --force and --force-with-lease?</summary>
--force unconditionally clobbers the remote ref. --force-with-lease only clobbers if the remote still matches what you last fetched, so it refuses to overwrite work you didn't know about.
</details>

<details>
<summary>3. When is force-push acceptable?</summary>
On your own private/unshared branch (e.g., rewriting a not-yet-merged PR branch), ideally with --force-with-lease, and where the team's workflow permits it. Never on shared branches others build on.
</details>

<details>
<summary>4. You pushed a commit containing a secret. What's the right response?</summary>
Revert to remove it going forward, and rotate/revoke the secret (it's in all clones/history). Optionally scrub history with filter-repo/BFG only with full coordination. Force-pushing alone doesn't un-leak it.
</details>

---
> [!info] Next
> [[Collaboration/Workflows and Branching Strategies]]
