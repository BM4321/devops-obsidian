---
title: "Git Bisect"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[History/DAG and History]]"
  - "[[Fundamentals/Commits]]"
related:
  - "[[Advanced/Git in CI-CD]]"
  - "[[16 - Testing & Quality/Testing Strategy]]"
tags:
  - concept
  - git
---

# Git Bisect

> [!abstract] One-line summary
> `git bisect` performs a **binary search over your commit history** to find the exact commit that introduced a regression, turning a "bug appeared somewhere in the last 50 commits" problem into ~6 yes/no checks.

## The Problem It Solves

You have a regression: "this worked a month ago, now it's broken." You don't know which commit caused it. Manual bisection means checking out commit by commit — slow and error-prone. `git bisect` automates the **binary search**: it walks the history, letting you mark each checked-out commit as **good** (bug absent) or **bad** (bug present), and narrows to the offending commit in O(log n) steps.

```mermaid
flowchart TD
    Start["git bisect start<br/>bad = broken commit, good = known-good commit"] --> Mid1["checkout mid commit"]
    Mid1 -->|"mark good"| Mid2["checkout mid of upper half"]
    Mid1 -->|"mark bad"| Mid3["checkout mid of lower half"]
    Mid2 --> Mid4["... halve again ..."]
    Mid3 --> Mid4
    Mid4 --> Found["bisect finds first bad commit"]
```

**Why log(n)?** 50 commits → ~6 steps. 1,000 commits → ~10 steps. Because each "good/bad" answer eliminates half the remaining search space.

## The Basic Workflow

```bash
git bisect start
git bisect bad            # mark current (broken) state as bad
git bisect good <tag-or-commit>   # a known-good earlier commit
# Git checks out the midpoint. You test, then:
git bisect good           # bug still absent here → bug is later
# or
git bisect bad            # bug present here → bug is earlier
# Repeat until Git reports the first bad commit, e.g.:
# "d3f4... is the first bad commit"
```

When done:
```bash
git bisect reset          # return to your original branch/state
```

## Automating: `git bisect run`

If you have a command that returns non-zero when the bug is present, bisect can **run automatically** — no manual testing of each midpoint:

```bash
git bisect start
git bisect bad
git bisect good v1.0
git bisect run ./run-tests.sh        # run tests; script returns nonzero on failure
```

This is enormously powerful with a test suite or a reproducer script: Git itself checks out, runs, reads the exit code, and narrows the search. Combined with CI, it can even be triggered automatically on a flaky/broken build (see [[Advanced/Git in CI-CD]]).

## Prerequisites for Effective Bisecting

- **A good reproducer** — a reliable way to detect the bug at a commit (a failing test, a script, a manual repro). Without one, you can't mark good/bad.
- **A known-good commit** — an anchor older than the regression.
- **Reasonable history hygiene** — small, focused commits ([[Fundamentals/Commits]]) make the culprit obvious. A monolithic 5,000-line commit is the same as *any* commit in the search but leaves you with a huge diff to inspect.

## Scenario: "A production bug was introduced sometime in the last 10 commits"

```bash
git bisect start
git bisect bad HEAD
git bisect good HEAD~10
git bisect run ./run-tests.sh   # or manual good/bad checks
git bisect reset
```
In ~4 steps you've identified the commit. Then `git show <commit>` reveals exactly what changed and why — the starting point for the fix.

## Why This Connects to Everything

- It's the reason **commit messages and small commits** matter ([[Fundamentals/Commits]]) — a good history makes bisecting fast and the culprit readable.
- It's the reason **tests** matter ([[Testing & Quality/Testing Strategy]]) — `bisect run` needs a detection signal.
- It's part of **incident response** ([[17 - Observability & Reliability/Incident Management]]): quickly isolating *when* a regression was introduced.

## Explain It Yourself
> Explain to a peer: "How does git bisect find a regression, why is it a binary search (log n steps), and why do small commits and tests make it far more effective?"

## Common Wrong Mental Models
- **Wrong:** "Bisect checks every commit in order."
  **Correct:** It's a binary search — each good/bad answer halves the space, so it's O(log n), not O(n).
- **Wrong:** "Bisect only works with a test suite."
  **Correct:** It works with *any* reliable detection signal — a manual repro, a script, or a test. `bisect run` just automates it.
- **Wrong:** "Bisect can find the bug on its own."
  **Correct:** It finds the *commit* where behavior changed. You still need to inspect that commit to understand and fix the bug.

## Quiz
<details>
<summary>1. Why is bisect called a binary search, and how many steps for 1000 commits?</summary>
Each good/bad verdict halves the remaining candidates. ~log2(1000) ≈ 10 steps.
</details>

<details>
<summary>2. What does git bisect run need to work?</summary>
A command/script whose exit code reflects whether the bug is present (non-zero when broken). Git checks out midpoints, runs it, and reads the verdict.
</details>

<details>
<summary>3. Why do small, focused commits improve bisecting?</summary>
When bisect finds the culprit, a small commit's diff is readable and the root cause obvious. A monolithic commit is unhelpful — you're stuck reading a huge diff.
</details>

---
> [!info] Next
> [[Advanced/Git Hooks]]
