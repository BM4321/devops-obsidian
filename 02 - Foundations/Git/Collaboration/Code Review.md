---
title: "Code Review"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Branching/Branches]]"
  - "[[Collaboration/Workflows and Branching Strategies]]"
related:
  - "[[Advanced/Git in CI-CD]]"
  - "[[Testing & Quality/Testing Strategy]]"
  - "[[Collaboration/Push]]"
tags:
  - concept
  - git
---

# Code Review (Git Collaboration)

> [!abstract] One-line summary
> Code review is the practice of having another engineer inspect a **branch** before it's merged to the shared line — and Git's branch/diff model is what makes review-by-pull-request both natural and powerful.

## Why Git Makes Review Natural

Because a branch is just a pointer into a DAG ([[Branching/Branches]]), and Git can diff any two commits ([[History/DAG and History]]), a "pull request" is fundamentally: *"Here is a branch; please diff it against main and tell me if I may merge it."*

```bash
# A reviewer inspects exactly what a branch changes vs main:
git diff main...feature/x       # diff from merge-base to tip (what the PR adds)
git log main..feature/x         # the commits the branch introduces
```

The branch model means:
- Review is **isolated** — you inspect changes without disturbing anyone's work.
- The reviewable unit is the **diff of a branch**, which is exactly what a PR shows.
- After review, merging is a first-class, cheap operation.

## The Review Loop (typical)

1. **Create** a short-lived feature branch.
2. **Commit** small, focused, well-messaged changes.
3. **Push** and open a **pull request** (GitHub/GitLab) — the diff of `feature/x` vs `main`.
4. **Reviewers comment** on specific lines; **author** addresses feedback in follow-up commits.
5. **CI** runs on the branch (see [[Advanced/Git in CI-CD]]).
6. **Approve → merge** (with a chosen strategy: merge commit, squash, or rebase).

## What Good Reviews Actually Check

Beyond "does the code run," a reviewer should check:

- **Correctness & edge cases** — does it handle failure, empty input, concurrency?
- **Clarity & maintainability** — is the intent obvious; is it tested?
- **Security** — input validation, secrets, authz (see [[Security/Security Fundamentals]]).
- **Scope discipline** — does the PR do *one thing*? Is it too large to review?
- **Tests** — do new tests cover the change ([[Testing & Quality/Test Pyramid]])?

## The Size Tradeoff

- **Small PRs** (ideally a few hundred lines) → faster, higher-quality review, easier to reason about, less merge churn.
- **Large PRs** → overwhelming, reviewed superficially, higher conflict probability.

This is why **small, focused commits** and **short-lived branches** ([[Branching/Branches]]) matter: they make review tractable.

## Merge Strategies on a PR

| Strategy | Result | When |
|----------|--------|------|
| **Merge commit** | Preserves branch topology | Preserve feature-branch history |
| **Squash** | One commit per PR | Clean `main` history |
| **Rebase (and merge)** | Linear history, replay | Clean linear `main` |

The choice is a workflow decision (see [[Collaboration/Workflows and Branching Strategies]]). Squash keeps `main` readable but loses the branch's intermediate commits.

## Protected Branches and CI Gating

Teams often **protect** `main`:
- Require a PR + approval before merging.
- Require CI checks to pass.
- Prevent force-push.

These are enforced by the host (GitHub/GitLab), not Git itself. They operationalize the workflow: **nothing reaches the shared line without review and passing checks.**

## Scenario: "Reviewer asked me to change something in a PR"

```bash
git switch feature/x
# make the requested edits...
git add <files>
git commit -m "address review feedback: ..."
git push origin feature/x        # updates the PR
```
Adding a follow-up commit (rather than amending) keeps review history readable. If the PR policy prefers one clean commit, squash on merge (or `rebase --continue` + `--force-with-lease` on your own branch).

## Explain It Yourself
> Explain to a peer: "How does Git's branch/diff model make pull-request-based code review natural, and what is the 'reviewable unit' a reviewer actually inspects?"

## Common Wrong Mental Models
- **Wrong:** "Code review is just a formality before merging."
  **Correct:** It's a correctness, security, and maintainability gate — and one of the most effective ways to spread knowledge and catch bugs.
- **Wrong:** "Big PRs are fine; reviewers will read them all."
  **Correct:** Large PRs are reviewed superficially. Small, focused changes get better review and less churn.
- **Wrong:** "Review is only about whether the code runs."
  **Correct:** It should also cover edge cases, security, maintainability, scope, and test coverage.

## Quiz
<details>
<summary>1. What exactly does a reviewer inspect in a PR?</summary>
The diff of the feature branch against main (from merge-base to tip) — the set of changes the branch introduces — plus the commits that make them up.
</details>

<details>
<summary>2. Why do small PRs get better review than large ones?</summary>
Smaller diffs are easier to fully reason about, so reviewers actually read them; they also cause less merge churn and are more likely to get timely feedback.
</details>

<details>
<summary>3. What's the difference between merging a PR with a merge commit vs a squash?</summary>
Merge commit preserves the feature branch's topology (all its commits); squash collapses the whole PR into a single commit on main, giving cleaner but less detailed history.
</details>

<details>
<summary>4. What is a 'protected branch' and what does it enforce?</summary>
A host-level rule (e.g., on main) requiring PRs/approval and passing CI before merging, and often preventing force-push — operationalizing the review workflow.
</details>

---
> [!info] Next
> [[Advanced/Git Internals and Packfiles]]
