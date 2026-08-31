---
title: "Files and Inodes"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Filesystem/Filesystem Hierarchy]]"
related:
  - "[[Linux/Filesystem/Disk Management]]"
  - "[[Linux/Users and Permissions/Permissions]]"
tags:
  - concept
  - linux
---

# Files and Inodes

> [!abstract] One-line summary
> "Everything is a file" is the Unix abstraction — and a file is really an **inode** (metadata + data blocks) that a directory **name** points to, which is why **hard links** are just extra names for the same inode and **soft (symbolic) links** are separate files pointing at a path.

## "Everything Is a File"

Unix treats nearly everything as a file-like object with open/read/write/close semantics:
- **Regular files** — data on disk.
- **Directories** — files that map names to inodes.
- **Devices** (`/dev/sda`) — hardware exposed as files.
- **Pipes and sockets** — IPC as files.
- **Virtual** (`/proc`, `/sys`) — kernel state as files.

This uniform abstraction is what makes the shell's redirection, piping, and tools work uniformly across wildly different things.

## Inodes: The Real File

A **file's identity is its inode** — a data structure on disk holding:

- File **type** (regular, dir, device, symlink, socket, pipe).
- **Permissions** and ownership (uid/gid).
- **Size**, **timestamps** (mtime, atime, ctime).
- **Pointers to the data blocks** where the file's content lives.
- A **link count** — how many directory names point to this inode.

A **directory** is a file that maps *names → inode numbers*. So a filename is just a *pointer* in a directory to an inode. This separation is the crux:

```mermaid
flowchart LR
    DIR["directory entry:<br/>'notes.txt' → inode 2049"] --> INO["inode 2049<br/>(metadata + data pointers)"]
    INO --> BLK["data blocks (the content)"]
```

## Hard Links vs Symbolic Links

Because names are separate from inodes, you can have **multiple names for the same file**:

### Hard link
```bash
ln notes.txt notes-hard.txt
```
Creates a **second directory name pointing to the same inode**. Both names are "the file." There is no "original." The link count increments. Editing through either name edits the same content. Deleting one name only decrements the link count; the inode (and data) survives until the last link is removed.

### Symbolic link (symlink)
```bash
ln -s notes.txt notes-sym.txt
```
Creates a **separate small file whose content is a path** (`notes.txt`). The symlink points to a *name/path*, not an inode. If the target is removed, the symlink **dangles** (broken). Deleting the symlink does not affect the target.

| | Hard link | Symbolic link |
|---|---|---|
| Points to | inode | path/name |
| Shares data blocks | Yes | No |
| Survives if target renamed | Yes | May break (path changes) |
| Works across filesystems | No | Yes |
| Can link directories | No (usually) | Yes |
| Has its own inode | No | Yes |

## The Two Commands That Reveal All This

```bash
ls -li            # shows inode number (-i) and link count
stat notes.txt    # full inode metadata: size, links, blocks, timestamps
```
Run `ls -li` on a hard link pair and you'll see the **same inode number**; on a symlink you'll see a different inode and the `->` target. This is the "under the hood" proof.

## Why This Matters Operationally

- **Symlinks** are everywhere in server config: `/etc/localtime`, `alternatives`, and "current version" links (e.g., `/usr/bin/python3 -> /usr/bin/python3.11`). Understanding symlinks explains why `python3` points where it does and why renaming can break it.
- **Hard link counts** let you detect accidental extra references and understand `rm` behavior (unlink decrements the count).
- **Everything-is-a-file** explains why you can redirect a process's output to `/dev/null`, why sockets have file descriptors, and why tools like `ss`/`lsof` list "files" that aren't on disk.

## Scenario: "I renamed a file that a symlink pointed to"

If a symlink points to the old path, it's now **broken (dangling)**:
```bash
ln -s /etc/app/config.json conf-link
mv /etc/app/config.json /etc/app/config.json.bak
cat conf-link     # No such file or directory — because the PATH no longer exists
```
Fix by updating the symlink to the new path (`ln -sfn /etc/app/config.json.bak conf-link`). This is why symlinks are fragile to renames while hard links are not.

## Explain It Yourself
> Explain to a peer: "What is an inode, and how does the separation between directory names and inodes explain the difference between hard links and symbolic links?"

## Common Wrong Mental Models
- **Wrong:** "A filename is the file."
  **Correct:** A directory entry maps a name to an inode; the inode (metadata + data blocks) is the actual file. Multiple names can point to one inode (hard links).
- **Wrong:** "A hard link is a copy."
  **Correct:** It's another name for the *same* inode/data. Editing either edits the same content; there's no original.
- **Wrong:** "A symlink points to the file's data."
  **Correct:** It's a small file whose content is a *path*; it points to a name, not an inode, and can dangle if the target path disappears.
- **Wrong:** "Deleting a hard link deletes the file."
  **Correct:** `rm` unlinks one name (decrements the link count); the inode/data survive until the last link is removed.

## Quiz
<details>
<summary>1. What does a hard link share with the original file?</summary>
The same inode — hence the same data blocks and metadata. It's just another directory name for the same inode; editing through either affects the same content.
</details>

<details>
<summary>2. Why can a symbolic link become broken but a hard link cannot?</summary>
A symlink points to a path/name; if that path is renamed/removed, the link dangles. A hard link points directly to an inode, so it stays valid as long as the inode has at least one link.
</details>

<details>
<summary>3. How can you tell a hard link from a symlink with ls?</summary>
`ls -li` shows inode numbers — hard links share the same inode number; a symlink shows a different inode and an `-> target` in the listing.
</details>

---
> [!info] Next
> [[Linux/Filesystem/Disk Management]]
