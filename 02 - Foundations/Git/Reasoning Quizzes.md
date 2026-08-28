---
title: "Reasoning Quizzes"
type: quiz
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Git]]"
related:
  - "[[Scenarios and Exercises]]"
tags:
  - quiz
  - git
---

# Git — Reasoning Quizzes

> [!abstract] Purpose
> These questions test **understanding, tradeoffs, and failure handling** — not memorization. Answer from memory first, then reveal. If you can't answer confidently, revisit the linked notes before moving on.

---

## Beginner

<details>
<summary>1. Why is version control more than "backup"?</summary>
Backup preserves bytes; version control preserves *meaning* — the graph of states, diffs, attribution, and reasoning (commit messages). It also enables parallel work and merging, which backup can't.
</details>

<details>
<summary>2. What is the difference between the working tree, the index, and HEAD?</summary>
Working tree = files on disk. Index = staged snapshot of the next commit. HEAD = the commit your branch points to. `git add` moves working tree → index; `git commit` freezes index → HEAD/branch.
</details>

---

## Intermediate

<details>
<summary>3. Why does changing a commit's message change its hash?</summary>
A commit's hash is derived from its content, which includes the message. Change any field → different content → different hash. That's why `--amend` creates a new commit.
</details>

<details>
<summary>4. Why does `git pull` sometimes fail while `git fetch` never does?</summary>
Fetch only downloads and updates remote-tracking refs — non-destructive. Pull adds integration (merge/rebase), which can conflict when your branch and the remote changed the same lines.
</details>

<details>
<summary>5. What makes a branch "just a pointer," and why is that both powerful and dangerous?</summary>
A branch is a named reference to a commit — O(1) to create, no copying. Powerful: cheap parallel work. Dangerous: rewriting published history (which others have) diverges everyone's foundation.
</details>

---

## Advanced

<details>
<summary>6. When must you use `git revert` instead of `git reset`?</summary>
When the commit to undo has been pushed/shared. `reset` rewrites history (moves the branch pointer) and would diverge collaborators; `revert` appends a compensating commit, preserving history and keeping everyone in sync.
</details>

<details>
<summary>7. Why does `git rebase` change the hashes of your commits, and why is that safe only on unpublished branches?</summary>
Each replayed commit's content includes its parent chain; rebasing changes the parents, so every commit gets a new hash. Unpublished = only you have the old hashes, so rewriting affects no one. Published = others have the old hashes and would permanently diverge.
</details>

<details>
<summary>8. How would you recover a commit you deleted with `git reset --hard`?</summary>
The commits aren't gone — they're unreachable from refs but still in the object DB. `git reflog` shows where your branch pointed; `git reset --hard <hash>` (or `git branch <name> <hash>`) restores them. Do this before gc expires the reflog.
</details>

<details>
<summary>9. Why can a conflict happen during a cherry-pick, and how do you resolve it?</summary>
If your branch changed the same lines as the cherry-picked commit, Git can't auto-merge. Resolve the `<<<<<<<`/`>>>>>>>` markers, `git add`, then `git commit` (or `git cherry-pick --continue`).
</details>

---

## Scenario & Debugging

<details>
<summary>10. A production bug was introduced 10 commits ago. How do you find it fast?</summary>
`git bisect`: mark current (bad) and a known-good ancestor (good), then `git bisect run ./repro` to binary-search to the culprit commit in ~4 steps. Inspect that commit's diff to fix it.
</details>

<details>
<summary>11. You accidentally committed a secret locally (not pushed). How do you fix it?</summary>
`git reset --soft HEAD~1` (or `--mixed`) to un-commit, remove the secret, recommit. Since it's local/unpublished, rewriting is safe. (If it were pushed, you'd `revert` + rotate the secret.)
</details>

<details>
<summary>12. A teammate force-pushed a shared branch and "lost" a commit. Can you recover it?</summary>
Only if someone has the old commit — e.g., a teammate's local copy or remote-tracking ref/reflog. If nobody has it and it's been gc'd, it's unrecoverable. This is why force-push to shared branches is dangerous.
</details>

<details>
<summary>13. You're 5 commits into a rebase and want to stop. What's the safest move?</summary>
`git rebase --abort` — returns your branch to exactly the pre-rebase state. Better than flailing or guessing.
</details>

<details>
<summary>14. How do you inspect what a teammate pushed without disturbing your work?</summary>
`git fetch origin`, then `git log main..origin/main` and `git diff main origin/main`. Fetch is non-destructive; you decide when to integrate.
</details>

---

## Architecture & Design

<details>
<summary>15. How would you design a clean, linear `main` history for a team?</summary>
Short-lived feature branches; rebase onto `main` (or squash) before merge; `--ff-only` on `main`; small meaningful commits. Never rewrite published `main` — use revert for mistakes.
</details>

<details>
<summary>16. When is GitFlow's extra branching justified vs GitHub Flow?</summary>
GitFlow suits scheduled/versioned releases needing strict separation of dev vs released code and a team big enough to absorb the ceremony. For continuous delivery with a small team, GitHub Flow / trunk-based is simpler and lower overhead.
</details>

<details>
<summary>17. How does Git's history support CI/CD reliability?</summary>
The commit SHA is the build identity (reproducible, traceable); PRs trigger pre-merge checks; tags drive reproducible releases; `git bisect` quickly isolates regressions. Git is the substrate of a trustworthy delivery system.
</details>

<details>
<summary>18. Why are hooks not a reliable enforcement mechanism, and what is?</summary>
Hooks live in `.git/hooks/` (per-clone, not versioned), can be bypassed with `--no-verify`, and must be installed per developer. Enforcement is CI + protected branches; hooks are a convenience/quality layer.
</details>

---

## Final Check
Can you now, from memory: explain the object model, compare reset/restore/revert, justify when to rebase vs merge, recover a lost commit via reflog, and design a team workflow? If yes, you're at the depth standard this section targets. If not, revisit the weak areas before proceeding to [[Git]].

---
> [!info] Back to
> [[Git]] · [[Scenarios and Exercises]]
