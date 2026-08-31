---
title: "Repository"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Fundamentals/Git Mental Model]]"
related:
  - "[[History/Git Objects]]"
  - "[[Collaboration/Remote Repositories]]"
tags:
  - concept
  - git
---

# Repository

> [!abstract] One-line summary
> A Git repository is a **directory of metadata** — normally `.git/` — that contains the object database, the index, and the references that together define your project's entire history; everything else on disk is just your working tree.

## What a Repository Actually Is

When you run `git init`, Git creates a hidden `.git/` directory. **The repository is that directory.** It is not the code files — it is the *metadata database* that tracks them. Understanding what lives inside `.git/` demystifies almost every Git command.

```mermaid
flowchart LR
    subgraph Repo[".git/ repository"]
        ODB["objects/ — immutable object database"]
        REF["refs/ — branches, tags"]
        HEAD["HEAD — current branch pointer"]
        IDX["index — staging area snapshot"]
        CFG["config — repo-local settings"]
    end
    WT["working tree (your files)"] -.untracked/outside repo.-> Repo
```

Let's walk each major component. (The full layout is covered in [[Advanced/Git Internals and Packfiles]].)

### `objects/` — the object database
Stores every blob, tree, commit, and tag, addressed by content hash. This is the heart of Git. See [[History/Git Objects]].

### `refs/` — the references
Contains branches (`refs/heads/…`), tags (`refs/tags/…`), and remote-tracking refs (`refs/remotes/…`). Each is just a small file holding a commit hash — a pointer. See [[History/References and HEAD]].

### `HEAD`
A special reference indicating which branch you are currently on (a *symbolic* reference to a branch, e.g. `ref: refs/heads/main`). When detached, it points directly at a commit. See [[History/References and HEAD]] and [[Recovery/Detached HEAD]].

### `index`
The staging area — a binary snapshot of what your next commit will contain. This is what `git add` writes to and `git commit` reads from. See [[Fundamentals/Working Tree and Staging Area]].

### `config`
Repository-local configuration (this is why some settings are per-repo rather than global). See [[Command Line]] for the shell environment and [[Linux]] for the OS Git runs on.

---

## Local vs Bare vs Remote Repositories

Not all repositories are the same shape. This distinction is essential for collaboration.

| Kind | Has a working tree? | Typical use | Lives where |
|------|--------------------|-------------|-------------|
| **Normal / non-bare** | Yes | Day-to-day development (`git init`) | Developer machines |
| **Bare** | No (only `.git` contents) | A place to *push to* / host — e.g. a server, GitHub, GitLab | "Central" hosts |
| **Remote** | Not your concern | The repo you `push` to / `fetch` from; usually bare | Server / cloud |

### Why remotes are (almost always) bare
A bare repo has **no working tree**, only the object database and references. This is by design: if you push to a repo *with* a working tree, Git would have to update checked-out files on a machine nobody is sitting at — it refuses to update the branch that's currently checked out (`rejected, non-fast-forward` / "cannot update the current branch" errors). Bare repos sidestep this entirely. When you `git clone` a URL, you get a normal repo; the host has a bare repo.

### Local and remote are really the same thing
"Remote" doesn't mean "different software." It means *another repository*. `git clone` copies the object database and refs. After that, your local repo and the remote are peers; `fetch`/`push` exchange objects and update refs. See [[Collaboration/Remote Repositories]].

---

## Repositories vs "just a folder of code"

The moment `.git/` exists, your folder becomes a repository *with history*. This is why:

- A fresh `git init` has no commits yet — the repository exists, but the DAG is empty.
- Deleting `.git/` destroys your **entire history** (all commits, branches, tags) while leaving the working files untouched. This is a common "cleanup" accident people regret. If you have a remote, you can re-clone; if not, history is gone.

---

## The `.git` Layout at a Glance

```
.git/
├── HEAD                 # where we are now (symbolic or direct)
├── config               # repo-local settings
├── description          # for bare/hosting UIs
├── index                # the staging area (binary)
├── objects/
│   ├── info/            # exclude lists, etc.
│   ├── pack/            # packfiles (compressed object bundles)
│   └── xx/              # loose objects, named by first-2-hex of hash
├── refs/
│   ├── heads/           # local branches
│   ├── remotes/         # remote-tracking branches
│   └── tags/            # tags
└── logs/                # reflogs (pointer-movement log)
```

## Explain It Yourself
> Explain to a peer: "What is inside `.git/`, and why is a repository 'just metadata,' with your code files living *outside* it?" Include why remotes must be bare.

## Common Wrong Mental Models
- **Wrong:** "The repository is my project folder."
  **Correct:** The repository is `.git/`. Your project folder is the *working tree*, which the repository tracks.
- **Wrong:** "A remote is a different, special kind of software."
  **Correct:** A remote is just another repository (usually bare) you exchange history with.
- **Wrong:** "Deleting `.git/` just removes version history from my local machine."
  **Correct:** It deletes the entire history (commits, branches, tags, reflog). The working files remain, but you've lost all version information locally.

## When To Use
- `git init` for a new project.
- Bare repos for hosting/push targets (GitHub does this for you).
- Never store secrets in the repo — see [[Security/Secrets Management]].

## Quiz
<details>
<summary>1. If you delete .git/ but keep the files, what do you lose?</summary>
The entire version history: all commits, branches, tags, staging index, and reflog. The working files remain but have no history. Recoverable only by re-cloning from a remote.
</details>

<details>
<summary>2. Why must a push target (remote) usually be a bare repository?</summary>
A bare repo has no working tree, so Git never has to update checked-out files on the remote. Pushing to a repo with the branch checked out is refused, because Git won't update the currently-checked-out branch of a non-bare repo.
</details>

<details>
<summary>3. Where does the staging area (index) physically live?</summary>
In the repository, as the file `.git/index`. It is a binary snapshot of your next commit.
</details>

---
> [!info] Next
> [[Fundamentals/Working Tree and Staging Area]]
