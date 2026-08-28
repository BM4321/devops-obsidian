---
title: "Merge Conflicts"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Branching/Merge]]"
related:
  - "[[Branching/Rebase]]"
  - "[[Collaboration/Code Review]]"
tags:
  - concept
  - git
---

# Merge Conflicts

> [!abstract] One-line summary
> A merge conflict happens when two branches change the **same lines** of the same file **differently**; Git cannot decide which version is correct, so it stops, marks the file, and asks a human to resolve it — a conflict is a signal to reason, not an error.

## Why Conflicts Happen (and Why They're Inevitable)

Conflicts are not failures. They are Git's honest statement: *"Two people made different decisions about the same place, and I am not allowed to guess."*

A conflict occurs when the **three-way merge** ([[Branching/Merge]]) finds that both branches changed the same region of the same file, and the changes are *different*. The common cases:

- Both edited the same lines.
- One deleted a file while the other edited it.
- Both added content at the same location.
- Rename + modification collisions.

The more your team edits shared regions, the more conflicts. Good practices (small commits, communication, frequent integration) *reduce but never eliminate* them — parallel work inherently collides sometimes.

## What a Conflict Looks Like

When a merge stops, Git:
1. Reports `CONFLICT (content): Merge conflict in <file>`.
2. Leaves the conflicted file on disk with **conflict markers**.
3. Sets `MERGE_HEAD` and leaves the merge **in progress** — nothing is committed until you resolve.

The file contains markers:
```
<<<<<<< HEAD
your version (ours)   ← the branch you're merging INTO
=======
their version (theirs) ← the branch you're merging IN
>>>>>>> feature/x
```

You must **edit the file** to a correct final version, removing the markers, then stage it and complete the merge.

## The Resolution Workflow

```bash
# You are on main, merging feature/x; a conflict stops the merge.
# 1. Find conflicted files
git status          # "Unmerged paths" / both modified
git diff            # shows the conflict markers

# 2. Open each conflicted file, decide the correct content, remove markers.

# 3. Mark resolved + finish the merge
git add <resolved-file>
git commit          # completes the merge with the message Git prepared
```

### What "resolve" means — the decision
You are the arbiter. You must decide *what the correct final code is* — not necessarily "ours" or "theirs":
- Take ours, take theirs, or **combine** both (often the right answer — e.g., keep both function calls).
- Consider the *intent* of each side, not just which line "wins."

### Merge tools
For non-trivial conflicts, use a **merge tool**:
```bash
git mergetool      # launches your configured GUI/3-way editor
```
A 3-way tool shows base / ours / theirs side-by-side, making resolution safer than hand-editing markers.

## Scenario: Resolving a "both edited the same function" conflict

**Situation:** `main` renamed a variable in `auth.py`; `feature/x` added a new branch to the same function. Git can't merge.

```
<<<<<<< HEAD
def login(username, token):
    return _authenticate(username, token)   # renamed
=======
def login(username, token, role):            # new param added
    _check_role(role)
    return _authenticate(username, token)
>>>>>>> feature/x
```

**Correct resolution:** combine — keep the new `role` param, the role check, *and* the renamed call:
```
def login(username, token, role):
    _check_role(role)
    return _authenticate(username, token)
```
Then `git add auth.py && git commit`. Note the final version is *neither* side verbatim — it's the correct synthesis.

## Conflicts During Rebase

Conflicts look the same but behave slightly differently:
- During **rebase**, Git is *replaying* your commits onto a new base. Each replayed commit may conflict.
- You resolve the same way (`<<<<<<<` markers → edit → `git add`), but the completion command is:
  ```bash
  git rebase --continue     # instead of git commit
  ```
- **Abort is your friend:** `git rebase --abort` returns you to the pre-rebase state *entirely*. This is the safest escape hatch when a rebase becomes unmanageable. See [[Branching/Rebase]].

```bash
# During a rebase that's gone sideways:
git rebase --abort          # fully back to before the rebase
```

## Scenario: "A rebase hit a conflict and I want out"

```bash
git rebase --abort
```
This restores your branch exactly as it was before the rebase started. The "lost" commits aren't lost — they're back. Prefer this over flailing if you're not sure what you're doing.

## Avoiding Conflicts (Prevention)

You can't eliminate them, but you can minimize them:
- **Small, focused commits** — less surface area to collide.
- **Integrate frequently** — `git pull --rebase` on short-lived branches so you're never too far behind.
- **Communicate** about who's touching what; use code ownership / coordination for hot files.
- **Keep branches short-lived** — an old branch collides with everything.

## Explain It Yourself
> Explain to a peer: "What causes a merge conflict, and why is it a *signal to reason* rather than an error?" Then walk through resolving a `<<<<<<<` / `>>>>>>>` block and completing a merge.

## Common Wrong Mental Models
- **Wrong:** "A conflict means Git is broken / I broke something."
  **Correct:** It's normal and expected when parallel work changes the same lines. Git can't guess; it asks you.
- **Wrong:** "Resolving means picking ours or theirs."
  **Correct:** It means producing the *correct final version*, which is often a synthesis of both sides — not a verbatim pick.
- **Wrong:** "`git commit` after a merge conflict creates a new branch/feature."
  **Correct:** It completes the in-progress merge with the merge commit. (During rebase you use `git rebase --continue` instead.)
- **Wrong:** "You can avoid all conflicts with good practices."
  **Correct:** You can reduce them but not eliminate them — parallel edits of shared regions will always occasionally collide.

## Quiz
<details>
<summary>1. What exactly causes a content merge conflict?</summary>
Both branches changed the same lines (or region) of the same file in different ways, so the three-way merge can't determine the correct result. Git stops and asks a human to decide.
</details>

<details>
<summary>2. After resolving conflict markers and git add, what command completes a merge vs a rebase?</summary>
A merge: `git commit`. A rebase: `git rebase --continue`. (And `git rebase --abort` abandons the rebase entirely.)
</details>

<details>
<summary>3. Why is a conflict "not an error"?</summary>
Because it's the correct behavior when two independent decisions collide. Resolving it is exactly where human judgment is needed; auto-merging blindly would produce wrong code.
</details>

<details>
<summary>4. You're 5 commits into a rebase and want to stop. What's the safest command?</summary>
`git rebase --abort` — it returns your branch to exactly the pre-rebase state, discarding the in-progress rebase.
</details>

---
> [!info] Next
> [[Branching/Rebase]]
