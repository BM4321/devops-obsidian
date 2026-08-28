---
title: "Git Objects"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Fundamentals/Git Mental Model]]"
  - "[[Fundamentals/Commits]]"
related:
  - "[[History/DAG and History]]"
  - "[[Advanced/Git Internals and Packfiles]]"
tags:
  - concept
  - git
---

# Git Objects

> [!abstract] One-line summary
> Git stores everything as **content-addressed, immutable objects** — **blobs** (file content), **trees** (directory structure), **commits** (snapshots), and **tag objects** (annotated tags) — where each object's identity is the hash of its own content.

## The Four Object Types

Git's object database contains exactly four kinds of objects.

| Type | What it stores | Identified by | Points to |
|------|---------------|---------------|-----------|
| **blob** | Raw file content (no filename, no metadata) | hash of content | — |
| **tree** | A directory: file names + modes → blobs/subtrees | hash of its entries | blobs, subtrees |
| **commit** | A snapshot: tree + parent(s) + author/committer + message | hash of all of it | a tree, parent commit(s) |
| **tag object** | An annotated tag: points to a commit (or other object), with message + tagger | hash of all of it | a commit |

### Blob — the content
A blob is just the bytes of a file. **Crucially it stores no filename and no metadata** — only content. The filename lives in the *tree*. This is why identical content in two files is stored once (deduplication) and why moving/renaming a file doesn't change its content blob.

### Tree — the structure
A tree maps **names → (mode, object-hash)**. It represents a directory. Entries can point to blobs (files) or to other trees (subdirectories). This is what makes a commit a *snapshot of the whole project* — the root tree recurses through all subtrees to every file.

### Commit — the snapshot
A commit points to a root tree (the full snapshot) and to its parent commit(s). The parent links are what create the history **DAG** (see [[History/DAG and History]]).

### Tag object — the named milestone
An **annotated tag** (`git tag -a`) is a tag *object* that points to a commit and stores a message + tagger identity. A **lightweight tag** is just a plain reference (a name → hash, no object). Annotated tags are preferred for releases because they carry authorship and a message.

## Content-Addressing: Why Hash = Identity

The defining property: **an object's name (hash) is computed from its content.**

```
hash = SHA-1( type + size + content )
```

- Change any byte → different hash → different object.
- Identical content → identical hash → stored once.

```mermaid
flowchart TD
    B["blob: &quot;hello world&quot;"] --> H1["hash H1"]
    B2["blob: &quot;hello world&quot;"] --> H1
    B3["blob: &quot;hello, world!&quot;"] --> H2["hash H2 (different)"]
    note["Same content → same hash (stored once).<br/>Different content → different hash."]
```

### Two consequences you must internalize

1. **Integrity.** You can always verify an object by recomputing its hash and checking it matches its name. If a `.git` file is corrupted, Git detects it (`fatal: corrupt object`). This is why Git trusts the graph — it's self-verifying.

2. **Deduplication + efficient storage.** Since content is the key, unchanged content is reused across commits. Combined with packfiles (see [[Advanced/Git Internals and Packfiles]]), Git stores only new content, not full copies of everything.

### SHA-1 vs SHA-256
- Historically Git used **SHA-1** (160-bit). Over time SHA-1 became cryptographically weaker, prompting Git to move toward **SHA-256** (256-bit) — a transitional compatibility mechanism exists, but repositories are now created with SHA-256 by default in modern Git.
- For *your* purposes: the hash is the object's identity and integrity check. You rarely interact with the raw hash; you interact with references (branches, tags) that point to them.

## The Object Database Layout

Objects live in `.git/objects/`:

```
.git/objects/
├── ab/            # loose object: first 2 hex chars = directory
│   └── cd...      # remaining 38 hex chars = filename
└── pack/          # packfiles + index (compressed bundles)
```

**Loose objects** are stored uncompressed (gzip), one file per object, named `<first2hex>/<remaining>`. **Packfiles** bundle and delta-compress many objects into one file for efficiency (see [[Advanced/Git Internals and Packfiles]]).

## How a Commit Recursively Captures the Whole Project

This is the diagram that makes "commit = snapshot" click:

```mermaid
flowchart TD
    C["Commit e3a2f..." ] --> T1["Root Tree<br/>.gitignore → blob<br/>README.md → blob<br/>src/ → subtree"]
    T1 --> B1["blob: README.md"]
    T1 --> B2["blob: .gitignore"]
    T1 --> T2["Tree: src/"]
    T2 --> B3["blob: app.py"]
    T2 --> B4["blob: utils.py"]
```

Because the root tree recurses to every file, the commit's tree **is the entire project state**. Two commits differ only in the blobs/trees whose content actually changed — the rest are shared by hash.

## Inspecting Objects (proof, not theory)

```bash
# The commit hash
git rev-parse HEAD

# Show the object type
git cat-file -t HEAD          # commit
git cat-file -t HEAD^{tree}   # tree

# Pretty-print the commit's contents
git cat-file -p HEAD

# The tree -> blobs/subtrees
git cat-file -p HEAD^{tree}
```

These commands are the "under the hood" view that makes everything concrete. Run them in any repo and observe the structure yourself.

## Explain It Yourself
> Explain to a peer: "What are blobs, trees, commits, and tag objects, and what does it mean that an object's *identity is its content*?" Then explain why that gives Git both integrity and deduplication.

## Common Wrong Mental Models
- **Wrong:** "A blob includes the filename and file permissions."
  **Correct:** A blob is *only* content bytes — no name, no metadata. Names and modes live in the tree.
- **Wrong:** "Git stores a full copy of every file in every commit."
  **Correct:** Git stores immutable objects and reuses identical content via content-addressing. Only changed content is stored anew; packfiles add compression.
- **Wrong:** "The commit hash is a random identifier."
  **Correct:** It's derived from the commit's entire content (tree + parents + message + author + timestamps). It *is* the identity and the integrity check.
- **Wrong:** "A lightweight tag and an annotated tag are the same."
  **Correct:** An annotated tag is a tag *object* (with message + tagger). A lightweight tag is just a reference (name → hash) with no object behind it.

## Quiz
<details>
<summary>1. Name the four Git object types and what each holds.</summary>
blob (raw file content), tree (directory structure: names → hashes), commit (snapshot pointing to a tree + parent(s) + metadata/message), tag object (annotated tag pointing to a commit with message + tagger).
</details>

<details>
<summary>2. Why do two identical files in different directories share a single blob?</summary>
Because a blob is identified by its content hash. Identical content → identical hash → stored once. The filename/permissions live in each directory's tree, not in the blob.
</details>

<details>
<summary>3. What two practical benefits come from content-addressing?</summary>
(1) Integrity — objects are self-verifying by recomputing their hash; corruption is detected. (2) Deduplication/efficiency — unchanged content is reused across commits, and packfiles compress it further.
</details>

---
> [!info] Next
> [[History/DAG and History]]
