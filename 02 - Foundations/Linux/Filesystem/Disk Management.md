---
title: "Disk Management"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Filesystem/Files and Inodes]]"
related:
  - "[[Linux/Filesystem/Filesystem Hierarchy]]"
  - "[[Backups]]"
tags:
  - concept
  - linux
---

# Disk Management

> [!abstract] One-line summary
> Disk management is understanding **filesystems on devices**, how they get **mounted** into the tree, and how to **measure and manage space** (`df`, `du`, `mount`) — because "disk full" is one of the most common and most damaging server failures.

## Disks, Filesystems, and Mounts

A raw device (e.g., `/dev/sda1`) is just a block of storage. To use it, you must **create a filesystem** on it (ext4, XFS, btrfs) and **mount** it at a directory in the tree. Mounting makes the filesystem's contents appear under that directory (the **mount point**).

```mermaid
flowchart LR
    DEV["/dev/sda1 (raw disk block)"] -->|"mkfs.ext4 (create filesystem)"| FS["filesystem (ext4)"]
    FS -->|"mount /dev/sda1 /data"| MP["mount point /data"]
    MP --> FILES["files appear under /data"]
```

- **Filesystem** = the on-disk structure (inodes, directories, free space) that turns raw bytes into files.
- **Mount** = attaching a filesystem to a directory so its contents are reachable.
- The **root filesystem `/`** is mounted first at boot; everything else is mounted into its tree.

```bash
mount               # list mounted filesystems
mount /dev/sda1 /data   # attach a filesystem
umount /data        # detach (must not be in use)
```

## Measuring Space: `df` vs `du`

Two tools, two questions:
- **`df`** (disk free) — how full is each **filesystem/device**.
- **`du`** (disk usage) — how much space does each **directory** use.

```bash
df -h               # human-readable free space per filesystem
du -sh /var/log     # total size of a directory
du -sh * | sort -h  # largest items in current dir
```

**Why both matter:** `df` tells you a mount is 100% full; `du` tells you *which directory* is eating it. They're your diagnostic pair for "disk full."

## The "No space left on device" Failure

This is a classic. Its causes and the correct diagnosis:

1. **The filesystem is genuinely full** — `df -h` shows 100%. Find the big directories with `du`, clean up (logs, caches, old artifacts), and consider growing the volume.
2. **Full of deleted-but-held files.** A process deleted a file but still has it open; the space isn't freed until the process closes it. `df` shows full but `du` may under-report because deleted files aren't in the tree. Find via `lsof | grep deleted`.
3. **Inode exhaustion.** The disk has space but all **inodes are used** (too many tiny files). `df -i` shows inode usage. This happens with build caches, docker layers, thousands of small logs.

```bash
df -h        # space
df -i        # inodes
lsof | grep deleted   # deleted-but-open files
```

## Filesystem Types: A Quick Tradeoff

| Filesystem | Strengths | Typical use |
|-----------|-----------|-------------|
| **ext4** | Mature, default, reliable | General-purpose Linux |
| **XFS** | Great for large files, scalability | Large data, RHEL default |
| **btrfs** | Snapshots, checksums, compression | Advanced features |
| **tmpfs** | RAM-backed, ephemeral | `/tmp`, `/dev/shm` |

Choose based on workload (large sequential files vs many small files vs snapshot needs). For most ops work, the default (ext4/XFS) is fine.

## Journaling and Corruption

Journaling filesystems (ext4, XFS) log pending changes so that after a crash they can recover to a consistent state quickly. If a filesystem is corrupted:

```bash
umount /data
fsck -y /dev/sda1       # check and repair (run unmounted!)
```
**Never run `fsck` on a mounted filesystem.** This is a common mistake that can cause more damage. Also: for databases, prefer letting the database (and its own recovery/backups) handle consistency rather than relying on raw fsck — see [[Backups]] and [[Disaster Recovery]].

## Scenario: "Production app says 'No space left on device'"

```bash
df -h                    # which mount is full?
du -sh /var/log/* | sort -h   # biggest offenders
# deleted-but-open?
lsof | grep deleted
# clean up: truncate/rotate logs, remove old artifacts
systemctl restart <svc>  # if needed to release a held file
```
Diagnose *which* kind of fullness (space, inodes, or held deleted files) before acting.

## Explain It Yourself
> Explain to a peer: "What is the difference between a raw device, a filesystem, and a mount point — and how would you diagnose 'disk full' when df shows 100%?"

## Common Wrong Mental Models
- **Wrong:** "A partition and a filesystem are the same thing."
  **Correct:** A partition is a region of a disk; a filesystem is the structure you create on it to store files. You create a filesystem with mkfs before mounting.
- **Wrong:** "`df` and `du` tell you the same thing."
  **Correct:** df = per-filesystem free space; du = per-directory usage. You need both to find what's full.
- **Wrong:** "Disk full only means space is exhausted."
  **Correct:** It can also be inode exhaustion or deleted-but-open files holding space. Diagnose the type with df -i and lsof.

## Quiz
<details>
<summary>1. What's the difference between df and du, and why do you need both for a disk-full diagnosis?</summary>
df shows free space per filesystem; du shows usage per directory. df tells you it's full, du tells you which directory is consuming space.
</details>

<details>
<summary>2. Name two non-space reasons for 'No space left on device'.</summary>
Inode exhaustion (df -i, too many small files) and deleted-but-open files (space not freed until the process closes them; find with lsof | grep deleted).
</details>

<details>
<summary>3. Why must fsck run on an unmounted filesystem?</summary>
fsck repairs the on-disk structures; running it while mounted can cause further corruption because the filesystem is in use. Always umount first.
</details>

---
> [!info] Next
> [[Linux/Users and Permissions/Users and Groups]]
