---
title: "Git Hooks"
type: concept
stage: "1 - Engineering Foundations"
difficulty: advanced
status: learning
prerequisites:
  - "[[Fundamentals/Commits]]"
  - "[[Collaboration/Push]]"
related:
  - "[[Advanced/Git in CI-CD]]"
  - "[[16 - Testing & Quality/Testing Strategy]]"
tags:
  - concept
  - git
---

# Git Hooks

> [!abstract] One-line summary
> Git hooks are **scripts Git runs automatically at key points** in its lifecycle (before/after commit, push, merge), letting you enforce conventions locally — a lightweight complement to CI.

## What Hooks Are

Hooks are executable scripts in `.git/hooks/` that Git invokes at defined events. They're the *client-side* automation layer. Each hook is just a file (shell, Python, etc.) with a reserved name. If it's present and executable, Git runs it.

```bash
ls .git/hooks/            # shows the sample hooks (e.g., pre-commit.sample)
# To enable one: remove the .sample suffix and make it executable
chmod +x .git/hooks/pre-commit
```

The most useful ones:

| Hook | When it runs | Typical use |
|------|-------------|-------------|
| `pre-commit` | Before a commit | Lint/format, run tests, block secrets |
| `commit-msg` | After message is entered | Enforce message format |
| `pre-push` | Before pushing | Run full checks before anything leaves |
| `post-commit` | After commit | Notify, update caches |
| `pre-merge-commit` | Before a merge commit | Verify before merging |

```mermaid
flowchart LR
    W["working tree"] -->|"git add"| I["index"]
    I -->|"git commit"| PRE["pre-commit hook"]
    PRE -->|"pass"| MSG["commit-msg hook"]
    MSG -->|"pass"| C["commit created"]
    C -->|"git push"| PUSH["pre-push hook"]
    PUSH -->|"pass"| P["pushed"]
    PRE -. "fail (exit != 0)" .-> X["commit aborted"]
```

## How a Hook Gates an Operation

A hook **blocks** the operation if it exits with a non-zero status:
- `pre-commit` exits non-zero → the commit is **aborted**.
- `pre-push` exits non-zero → the push is **aborted**.

This is how hooks enforce conventions *before* bad things happen, locally, without a server.

## Why Hooks Are Limited (and What to Do About It)

Hooks live in `.git/hooks/` which is **not versioned** — it's per-clone, per-developer. Consequences:
- A fresh clone has no custom hooks.
- They're **not shared** with teammates automatically.
- They can be **bypassed** (`git commit --no-verify`).

**Mitigations:**
- Version your hooks and install them via a script, a tool like **Husky**, or **pre-commit framework** (a popular, shareable hook manager).
- Don't rely on hooks for *enforcement* — that's CI's job ([[Advanced/Git in CI-CD]]). Hooks are a convenience/quality layer; CI is the gate of record.
- Server-side hooks (on the remote) *can* enforce rules, but the practical enforcement lives in CI / protected branches ([[Collaboration/Code Review]]).

## Scenario: "I want to block committing secrets"

A `pre-commit` hook that scans staged files for suspicious patterns (API keys, passwords) and fails if found:

```bash
#!/bin/sh
# .git/hooks/pre-commit
if git diff --cached --name-only -z | xargs -0 grep -nE "(AKIA[0-9A-Z]{16}|password\s*=|secret\s*=)" 2>/dev/null; then
  echo "Potential secret detected — refusing to commit."
  exit 1
fi
exit 0
```
This is defense-in-depth: even if a secret slips through, CI and rotation remain ([[Security/Secrets Management]], [[Recovery/Reset, Restore, Revert]]).

## Scenario: "I want every commit to pass lint + tests before it exists"

Use the **pre-commit framework** (shareable, declarative):

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: check-added-large-files
```
```bash
pre-commit install    # installs the hooks into .git/hooks/
```
Every commit now runs these checks locally, for every developer, from a versioned config.

## Explain It Yourself
> Explain to a peer: "What is a Git hook, how does a pre-commit hook abort a commit, and why are hooks not a substitute for CI?"

## Common Wrong Mental Models
- **Wrong:** "Hooks are shared with my teammates automatically."
  **Correct:** Hooks live in `.git/hooks/`, which is per-clone and not versioned. Share them via a manager (pre-commit framework / Husky) and an install step.
- **Wrong:** "Hooks can enforce rules reliably."
  **Correct:** They can be bypassed (`--no-verify`) and are per-developer. Use them for convenience/quality; CI + protected branches are the enforcement gate.
- **Wrong:** "A hook failing means Git is broken."
  **Correct:** A non-zero exit from a pre-commit hook is the hook *deliberately aborting* the commit — that's how it gates the operation.

## Quiz
<details>
<summary>1. How does a pre-commit hook block a commit?</summary>
If it exits non-zero, Git aborts the commit. Hooks gate operations via their exit status.
</details>

<details>
<summary>2. Why aren't hooks a reliable enforcement mechanism?</summary>
They're per-clone (not versioned), can be bypassed with --no-verify, and must be installed per developer. CI and protected branches are the enforceable gate.
</details>

<details>
<summary>3. What does the pre-commit framework (Husky/pre-commit) solve?</summary>
It versions and shares hooks declaratively and installs them per developer, making consistent local checks practical across a team.
</details>

---
> [!info] Next
> [[Advanced/Git in CI-CD]]
