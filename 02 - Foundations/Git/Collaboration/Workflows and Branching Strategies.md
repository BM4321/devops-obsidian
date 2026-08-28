---
title: "Workflows and Branching Strategies"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Branching/Branches]]"
  - "[[Branching/Merge]]"
  - "[[Branching/Rebase]]"
  - "[[Collaboration/Push]]"
related:
  - "[[Collaboration/Code Review]]"
  - "[[Advanced/Git in CI-CD]]"
tags:
  - concept
  - git
---

# Workflows and Branching Strategies

> [!abstract] One-line summary
> A branching strategy is a **team decision about which branches exist, when they're created and merged, and who may write to them** — and choosing well means weighing team size, release cadence, and deployment model, not "which strategy is objectively best."

## Branching Is a Social Contract, Not a Technical Problem

Git gives you cheap, safe branching. But *how* a team uses branches is a **workflow decision** — and a wrong decision causes merge churn, history chaos, and release pain. The three mainstream strategies differ in how they answer:

- How long do branches live?
- How do features reach the mainline?
- How do releases get cut?
- Who can force-push / merge?

## The Three Main Strategies

### 1. GitHub Flow — simple, continuous
- One long-lived `main`.
- **Feature branches** for everything: short-lived, merged via **pull request** + review.
- Deploy from `main` on every merge.
- **Best for:** small teams, continuous deployment, simple release model.

```mermaid
gitGraph
    commit
    branch feat/a
    commit
    commit
    checkout main
    merge feat/a
    branch feat/b
    commit
    checkout main
    merge feat/b
```

### 2. GitFlow — heavier, release-oriented
- Two long-lived branches: `main` (production) and `develop` (integration).
- Feature branches off `develop`; release branches off `develop`; hotfix branches off `main`.
- **Best for:** scheduled/versioned releases, larger teams needing strict separation of "in development" vs "released."

```mermaid
gitGraph
    commit
    branch develop
    checkout develop
    branch feat/a
    commit
    commit
    checkout develop
    merge feat/a
    branch release/1.0
    checkout main
    merge release/1.0 tag:"v1.0"
```

### 3. Trunk-Based Development — minimal branches
- Everyone commits to a **single trunk** (`main`) frequently, in small increments.
- Short-lived feature branches (hours–days) or direct commits, behind feature flags for incomplete work.
- **Best for:** large-scale / CI-driven orgs wanting continuous integration and low merge cost; scales with many developers.

## Choosing: The Tradeoff Table

| Criterion | GitHub Flow | GitFlow | Trunk-Based |
|-----------|:---:|:---:|:---:|
| Complexity | Low | High | Low |
| Long-lived branches | 1 | 3+ | 1 |
| Feature isolation | Good | Strong | Weak (uses flags) |
| Merge cost | Low | Medium | Lowest |
| Release control | Continuous | Scheduled/versioned | Continuous |
| CI/CD fit | Excellent | Good (with release branches) | Excellent |
| Team size fit | Small–med | Med–large, versioned | Large / high cadence |

**There is no universal "best."** The right choice depends on:
- **Release model:** continuous deploy → GitHub/Trunk; versioned releases → GitFlow.
- **Team size & cadence:** small/continuous → simpler is better; many devs → trunk-based minimizes integration pain.
- **Operational overhead:** GitFlow's branch ceremony can become overhead for a small team; don't adopt ceremony you don't need.

## Release Branching and Hotfixes (the real use case for GitFlow)

The one thing GitFlow genuinely solves well: **fixing a production bug without pulling in all unreleased work.**

```bash
# Hotfix: branch off main, fix, merge back to both main and develop
git switch -c hotfix/1.0.1 main
# fix code...
git switch main && git merge hotfix/1.0.1
git tag v1.0.1
git switch develop && git merge hotfix/1.0.1
```
This is also where **cherry-pick** shines ([[Branching/Cherry Pick]]) — porting a single fix to a release branch without a full merge.

## The "Clean Release History" Scenario

**Goal:** a `main` whose history reads like a clean changelog for releases.

**Approach (rebase/merge strategy):**
- Keep feature branches short-lived; **rebase** them onto `main` before merging (linear history).
- Or use **squash merges** / `--no-ff` to record one integration commit per feature.
- Never rewrite published `main`; use revert for mistakes ([[Recovery/Reset, Restore, Revert]]).

The point: **clean history is a workflow property.** It comes from discipline (small commits, rebase/squash before merge, meaningful messages) — not from any single command.

## The "Six-Month-Old Feature Branch" Scenario

```bash
git switch feature/old-work
git fetch origin
git rebase origin/main      # or: git merge origin/main
```
Long-lived branches collide with everything. Either **integrate frequently** (rebase on each fetch) or **break the work into smaller, mergeable increments**. Old branches are a workflow smell, not a command problem.

## Explain It Yourself
> Explain to a peer: "What factors should drive a team's choice between GitHub Flow, GitFlow, and trunk-based development, and why is there no objectively 'best' strategy?"

## Common Wrong Mental Models
- **Wrong:** "There's one correct branching strategy to use everywhere."
  **Correct:** The right strategy depends on release model, team size, and cadence. What's right for a deploy-every-merge startup differs from a versioned-release enterprise.
- **Wrong:** "More branches = more control = better."
  **Correct:** Branch ceremony has real overhead (merge churn, coordination). Choose the simplest strategy that meets your release needs.
- **Wrong:** "Rebase/squash always gives clean history, so use it on main."
  **Correct:** Rewriting published history (main) is dangerous. Clean history comes from *pre-push* discipline on feature branches, not rewriting shared branches.

## Quiz
<details>
<summary>1. When is GitFlow's branching ceremony actually justified?</summary>
When you have scheduled/versioned releases needing strict separation between in-development and released code, and a team large enough to absorb the overhead. For simple continuous deployment it's often overkill.
</details>

<details>
<summary>2. How does trunk-based development handle incomplete features without branches?</summary>
Via feature flags — incomplete work is merged to the trunk but disabled behind a flag until ready. This keeps integration continuous.
</details>

<details>
<summary>3. Why is 'clean release history' a workflow property rather than a single command?</summary>
Because it comes from sustained discipline: small meaningful commits, rebase/squash before merge, meaningful messages, and not rewriting published history — across the whole team, not one command.
</details>

<details>
<summary>4. What's the correct first move for a feature branch that's diverged badly from main?</summary>
Fetch and integrate frequently (rebase/merge on each fetch), and prefer breaking the work into smaller, mergeable increments rather than one giant long-lived branch.
</details>

---
> [!info] Next
> [[Collaboration/Code Review]]
