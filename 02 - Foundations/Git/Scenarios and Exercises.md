---
title: "Scenarios and Exercises"
type: practice
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Git]]"
related:
  - "[[Reasoning Quizzes]]"
  - "[[Fundamentals/Commits]]"
  - "[[Branching/Merge]]"
  - "[[History/Reflog]]"
tags:
  - practice
  - git
---

# Git — Scenarios and Exercises

> [!abstract] Purpose
> Real understanding of Git is *performance*: when a situation arises, you reason to the right move without looking it up. This note is a progressive series of scenarios and exercises, designed to be **performed in a scratch repository**, not skimmed. Attempt each one *before* reading the reasoning. Use `git log --graph`, `git reflog`, and `git status` liberally to observe what you're doing.

**Setup (once):**
```bash
mkdir /tmp/git-lab && cd /tmp/git-lab && git init
```

---

## Beginner

### Exercise 1 — The basic loop
Create a file, commit it, branch, make a change, merge.

**Your task:** end with `main` containing the change, and a clean `git status`.
> Try it. Then check the reasoning.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
echo "hello" > hello.txt
git add hello.txt
git commit -m "init: add hello.txt"
git switch -c feature/greet
echo "hi from feature" >> hello.txt
git add hello.txt
git commit -m "feat: greet"
git switch main
git merge feature/greet
git status     # clean; main now has the greeting
```
This fast-forwards `main` to the feature commit because they never diverged ([[Branching/Merge]]).
</details>

### Exercise 2 — Selective commit
Edit **two** files, but commit them **separately**.

**Your task:** two commits, one per file. Then verify each with `git show --stat HEAD` and `HEAD~1`.
> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
echo "a" > a.txt; echo "b" > b.txt
git add a.txt && git commit -m "add a"
git add b.txt && git commit -m "add b"
```
The staging area lets you choose what goes in each commit ([[Fundamentals/Working Tree and Staging Area]]). `git show --stat` confirms each commit's scope.
</details>

---

## Intermediate

### Exercise 3 — Create and resolve a merge conflict
**Task:** two branches edit the **same line** of the same file differently, then merge, producing a conflict you resolve correctly.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
echo "line1" > shared.txt && git add shared.txt && git commit -m "init"
git switch -c feature/a
sed -i '' 's/line1/A-line1/' shared.txt && git commit -am "A changes"
git switch main
sed -i '' 's/line1/B-line1/' shared.txt && git commit -am "B changes"
git merge feature/a    # CONFLICT: both changed shared.txt
```
Git cannot merge both edits of the same line. Resolve:
```bash
# edit shared.txt to the correct final line, removing <<<<<<< ======= >>>>>>> markers
git add shared.txt
git commit    # completes the merge
```
The conflict is a *decision*, not an error ([[Branching/Merge Conflicts]]).
</details>

### Exercise 4 — Recover a deleted branch with reflog
**Task:** create a branch with commits, delete it, then recover it using `git reflog`.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
git switch -c feature/lost
echo "precious" > data.txt && git add . && git commit -m "important work"
git switch main
git branch -D feature/lost     # pointer removed
git reflog                     # feature/lost's last position is recorded
git branch feature/lost <hash-from-reflog>   # recreate the branch
```
Deleting a branch only removes the pointer; the commits survive until gc ([[History/Reflog]], [[Advanced/Git Internals and Packfiles]]).
</details>

### Exercise 5 — Undo the last local commit, keep changes
**Task:** commit, then "un-commit" while **keeping** the changes staged.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
echo "work" >> a.txt && git add a.txt && git commit -m "oops"
git reset --soft HEAD~1
git status    # change is still staged
```
`reset --soft` moves HEAD back but keeps index and working tree ([[Recovery/Reset, Restore, Revert]]).
</details>

---

## Advanced

### Exercise 6 — Use bisect to locate a regression
**Task:** build a history where a bug appears somewhere in the last 8 commits, then use `git bisect run` to find the culprit.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
# Build 8 commits where an intentional bug lands at commit 4
for i in 1 2 3 5 6 7 8; do echo $i > num.txt; git add .; git commit -m "c$i"; done
echo "BUG" > num.txt; git add .; git commit -m "c4-bug"   # insert the bug

# A reproducer script: exit 1 if the bug is present
cat > check.sh <<'EOF'
#!/bin/sh
grep -q BUG num.txt && exit 1 || exit 0
EOF
chmod +x check.sh

git bisect start
git bisect bad HEAD
git bisect good HEAD~7
git bisect run ./check.sh
git bisect reset
```
Bisect binary-searches to the exact commit ([[Advanced/Git Bisect]]).
</details>

### Exercise 7 — Simulate a bad rebase and recover
**Task:** rebase a branch, produce a mess, then use `git reflog` to return to the pre-rebase state.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

```bash
git switch main; echo "m1" > main.txt; git add .; git commit -m "main work"
git switch -c feature/rb
echo "f1" > f.txt; git add .; git commit -m "feat 1"
echo "f2" > f2.txt; git add .; git commit -m "feat 2"
git switch main; echo "m2" >> main.txt; git add .; git commit -m "main move"
git switch feature/rb
git rebase main          # replay; simulate a conflict, then abort or resolve
git reflog               # find feature/rb before the rebase
git reset --hard <pre-rebase-hash>
```
Rebase creates *new* commits; the old ones stay in the reflog ([[Branching/Rebase]], [[History/Reflog]]).
</details>

### Exercise 8 — Extract only desired changes from a mixed branch
**Task:** a branch has 5 commits; you want the changes from only 2 of them, applied to main, *without* a full merge.

> Try it. Then check.

<details>
<summary>Reasoning & walkthrough</summary>

Use `git cherry-pick` for each commit you want ([[Branching/Cherry Pick]]):
```bash
git switch main
git cherry-pick <commit-1> <commit-2>
```
This applies only those commits' changes as new commits on main. Alternatively `git cherry-pick <1>..<2>` for a range. You avoid pulling the branch's other work.
</details>

---

## Engineering (Design)

### Exercise 9 — Design a Git workflow for a 5-person team
**Task:** a 5-person product team, continuous delivery, occasional hotfixes. Propose the branching strategy, merge policy, review process, and CI gate. Write it down as if for the team.

> Try it. Then compare.

<details>
<summary>A defensible design</summary>

- **Strategy:** GitHub Flow — short-lived feature branches off `main`, merged via pull request + review. Simple fits 5 people shipping continuously ([[Collaboration/Workflows and Branching Strategies]]).
- **Merge policy:** squash or rebase-merge to keep `main` linear and reviewable; small, focused PRs.
- **Review:** required PR approval; protected `main` (no direct push, no force-push).
- **CI gate:** required status checks (lint + tests) on every PR and on `main`; deploy on merge to `main`; `git bisect` + CI for regressions ([[Advanced/Git in CI-CD]]).
- **Hotfix:** branch off `main`, fix, merge back + tag; cherry-pick to a release branch if you maintain one.
</details>

### Exercise 10 — Design a Git-based CI/CD workflow for production
**Task:** production app deployed from `main`. Design the pipeline: on push → test; on merge → build+deploy; on tag → release artifact; regression response uses bisect. Draw the flow.

> Try it. Then compare.

<details>
<summary>A defensible design</summary>

```mermaid
flowchart LR
    P[push to feature] --> T[CI: lint + tests]
    T --> PR[PR + review]
    PR --> M[merge to main]
    M --> B[CI on main: build + deploy to staging]
    B --> TAG[tag vX] 
    TAG --> R[release pipeline: promote to prod]
    M --> F[failure → git bisect → fix]
```
- Commit SHA = build identity (reproducible).
- Tags drive production releases (rollback = redeploy a tag).
- `git bisect` + CI locates regressions fast.
This connects Git, CI, and deployment into one trustworthy loop ([[Advanced/Git in CI-CD]]).
</details>

---

## Explain It Yourself (retrieval practice)
After doing the exercises, close everything and explain from memory:
1. Why is a branch "just a pointer," and what does that imply for cost and for rewriting shared history?
2. What does `git commit` do internally, and why does amending create a new commit?
3. Why does rebase change hashes but merge doesn't?
4. Which of the three trees does each of reset/restore/revert touch, and when must you choose revert over reset?

## Engineering Journal Prompts
After Exercises 9–10, answer in your journal:
- What did I assume about the team/release model?
- What architectural decision did I make about branching/merging?
- What alternatives did I reject, and why?
- What would change if the team grew to 50, or releases became versioned?

---
> [!info] Next
> [[Reasoning Quizzes]] · Back to [[Git]]
