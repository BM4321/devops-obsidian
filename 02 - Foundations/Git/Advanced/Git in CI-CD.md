---
title: "Git in CI-CD"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Branching/Branches]]"
  - "[[Collaboration/Workflows and Branching Strategies]]"
  - "[[Collaboration/Push]]"
related:
  - "[[DevOps/CI-CD]]"
  - "[[DevOps/GitHub Actions]]"
  - "[[Advanced/Git Bisect]]"
tags:
  - concept
  - git
---

# Git in CI-CD

> [!abstract] One-line summary
> CI/CD systems are **event-driven pipelines triggered by Git events** — they treat commits, branches, tags, and pull requests as the signal, and use the commit's SHA as the unique, reproducible identity of a build.

## How Git Drives Pipelines

A CI system (GitHub Actions, GitLab CI, Jenkins) watches a repository and reacts to Git events:

- **Push to a branch** → build + test the new commits.
- **Pull request / merge request** → run checks on the proposed diff *before* merge.
- **Tag / release** → build, package, and deploy.
- **Schedule** → nightly jobs, e.g., regression or dependency checks.

The **commit SHA is the build identity.** Every run is tied to a specific commit, so a build is reproducible and traceable: "build `a1b2c3d` came from commit `a1b2c3d` on `main`." This is why commits must be meaningful and why history matters ([[Fundamentals/Commits]]).

```mermaid
flowchart LR
    DEV[developer pushes to feature/x] --> CI[CI runs on the branch]
    CI -->|tests pass| PR[pull request]
    PR -->|review + approve| MERGE[merge to main]
    MERGE --> CI2[CI runs on main]
    CI2 -->|pass| DEPLOY[deploy]
    DEPLOY --> TAG[tag v1.0.0]
    TAG --> CI3[release pipeline]
```

## The Check-on-Branch Model

The key idea: **CI checks a branch, not "the project."** Because a branch is a pointer into the DAG ([[Branching/Branches]]), CI can check out any commit/ref, run tests, and report a pass/fail verdict *before* anything merges.

```yaml
# Example (GitHub Actions, conceptual):
on:
  push:
    branches: [ main, "feature/*" ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4      # check out the commit being tested
      - run: make test
```
The checkout step materializes the commit; CI then runs against that exact state.

## How CI Uses Git Internals

- **Checkout** — CI clones/checks out the specific SHA or ref.
- **Diff** — a PR pipeline uses the diff between the branch and its merge base to decide what to test or which checks to run (e.g., "only run these if backend files changed").
- **Refs** — protected branches and required status checks ([[Collaboration/Code Review]]) gate merges on CI results.
- **Tags** — release pipelines trigger on tags; the tag names a deployable commit.

## The Feedback Loop It Creates

Git + CI together create the discipline loop:
1. Commit (small, focused) → CI runs → verdict.
2. PR → review + CI → merge.
3. Merge to `main` → CI → deploy.
4. Regression → **`git bisect`** ([[Advanced/Git Bisect]]) finds the commit → fix → repeat.

This is why the whole curriculum keeps returning to Git: **Git is the substrate of a trustworthy, reproducible delivery system.**

## Scenario: "CI failed on my branch — what now?"

```bash
# CI gives you the failing commit + logs. Fix on your branch:
git switch feature/x
# make the fix...
git add <files> && git commit -m "fix: make CI green"
git push origin feature/x        # CI re-runs on the updated branch
```
The loop is commit → push → CI verdict. Keep the branch green; don't merge red.

## Scenario: "I want to deploy only from tags"

A release workflow keyed on annotated tags:
```yaml
on:
  push:
    tags: ["v*"]
# builds, tests, then deploys the tagged commit
git tag -a v1.0.0 -m "release v1.0.0"
git push origin v1.0.0           # triggers the release pipeline
```
Because tags are fixed pointers ([[History/References and HEAD]]), a tag unambiguously identifies the deployed state — enabling reproducible releases and rollback.

## Explain It Yourself
> Explain to a peer: "How does a CI system use Git events and the commit SHA as its input, and why is 'CI checks a branch' the right way to think about it?"

## Common Wrong Mental Models
- **Wrong:** "CI is a separate tool unrelated to Git."
  **Correct:** CI is *triggered by* Git events and *checks out* Git refs/commits. The commit SHA is the build's identity.
- **Wrong:** "CI only runs on merge to main."
  **Correct:** CI typically runs on every push/PR *before* merge, gating merges via required checks — that's how it prevents bad merges.
- **Wrong:** "A tag is just for humans."
  **Correct:** Tags trigger release pipelines and unambiguously identify deployable commits, enabling reproducible releases and rollback.

## Quiz
<details>
<summary>1. What Git events commonly trigger CI?</summary>
Push to a branch, pull/merge request, tag/release, and scheduled runs. Each maps to a pipeline action (test, review-check, deploy, nightly).
</details>

<details>
<summary>2. Why is the commit SHA the build's identity?</summary>
It uniquely and reproducibly identifies the exact code state being tested/deployed, so a build is traceable to a commit and reproducible.
</details>

<details>
<summary>3. How do tags support the release workflow?</summary>
Tagging triggers a release pipeline and names a fixed, unambiguous commit, enabling reproducible releases and rollback to a known good state.
</details>

<details>
<summary>4. Your push triggered CI and it failed. What's the corrective loop?</summary>
Fix on your branch, commit, push — CI re-runs on the updated branch. Keep your branch green; don't merge a failing build.
</details>

---
> [!info] Next
> [[Scenarios and Exercises]]
