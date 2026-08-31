---
title: "Permissions"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Users and Permissions/Users and Groups]]"
related:
  - "[[Linux/Filesystem/Files and Inodes]]"
  - "[[Security Fundamentals]]"
tags:
  - concept
  - linux
---

# Permissions

> [!abstract] One-line summary
> Every file has **permission bits** (`r/w/x`) for three scopes (owner, group, other) plus a special set (setuid/setgid/sticky), and the kernel enforces them by the file's owner and the process's effective identity — making **least privilege** the operating principle.

## The Permission Model

Each file/directory has:
- An **owner** (user) and a **group**.
- **Permission bits** for three scopes: owner, group, other.

```bash
ls -l
-rw-r--r--  1 alice devgrp  1234 Aug 29 10:00 notes.txt
└┬┘ └─┬─┘   └┬┘    └┬┘
type |    owner group
      perm bits
```

The 10 characters: type + 3×3 permission bits.

```
-rw-r--r--
│ ─┬─ ─┬─ ─┬─
│  │   │   └ other: r--
│  │   └ group: r--
│  └ owner: rw-
└ type: '-'=file, 'd'=dir, 'l'=symlink, ...
```

For each scope, `r`=read, `w`=write, `x`=execute. For **files**, `x` means executable; for **directories**, `x` means *traversable* (can `cd` into and access entries).

## Numeric (octal) Notation

The classic `chmod` shorthand:

| | r | w | x |
|---|---|---|---|
| binary | 4 | 2 | 1 |

Sum per scope: `rwx`=7, `rw-`=6, `r--`=4, `--x`=1, `---`=0.

```bash
chmod 644 notes.txt   # owner rw-, group r--, other r--  (typical for files)
chmod 755 script.sh   # owner rwx, group r-x, other r-x (typical for executables/dirs)
chmod 600 secret.key  # owner rw- only (private)
```

## Symbolic chmod

```bash
chmod u+x script.sh   # add execute for owner
chmod g-w notes.txt   # remove write for group
chmod a+r data.txt    # add read for all (owner, group, other)
chmod o-rx private/   # remove read/execute for other
```
`u`=owner, `g`=group, `o`=other, `a`=all.

## Ownership

```bash
chown alice:devgrp notes.txt   # set owner:group
chown -R alice /var/www        # recursive
```
Changing ownership is an admin (root/sudo) operation; `chown` of files you don't own is normally restricted.

## umask: Default Permissions

`umask` subtracts permissions from the default when a new file is created. It's why new files come out `644` and new directories `755` by default:

```bash
umask        # show current mask (e.g., 022)
umask 077    # default new files to 600 / dirs 700 (private)
```
A secure default umask (e.g., `077`) is important for sensitive data (see [[Secrets Management]]).

## The Special Bits

- **setuid** (`4xxx`, `u+s`) — a file runs with the *owner's* privileges, not the runner's. Classic example: `/usr/bin/passwd` (needs root to edit `/etc/shadow`). **Dangerous** if misused — a setuid root binary that's exploitable is a privilege escalation.
- **setgid** (`2xxx`, `g+s`) — on a directory, new files inherit the directory's group; on a file, runs with the group's privileges.
- **sticky** (`1xxx`, `+t`) — on a directory, only the owner (or root) can delete files within it, even if the directory is world-writable. Classic: `/tmp`.

```bash
chmod 4755 /opt/bin/helper   # setuid (4), rwxr-xr-x
ls -l                          # setuid shows 's' in owner execute position
```

## The Directory `x` Gotcha

For **directories**, `x` (traverse) is required to access any file within, and `r` lets you *list* entries. You can have a directory where you can't list but can access known files (r- but x), and vice versa. Understanding this prevents confusion like "I can cd in but ls shows nothing."

## Scenario: "Permission denied on a file I need to read"

```bash
ls -l /path/to/file     # who owns it and what are the bits?
id                      # who are you? what groups?
# Not your file and no read for you → escalate appropriately:
sudo chmod o+r file     # (if appropriate) or chown, or run via sudo
```
The fix depends on the *intent*: give the minimum access needed (least privilege), not blanket `777`.

## Scenario: "Secure a private key"

```bash
chmod 600 ~/.ssh/id_rsa
```
SSH refuses to use a private key with too-open permissions (`Permissions too open`) — a security check that enforces least privilege (see [[SSH]]).

## Explain It Yourself
> Explain to a peer: "How do r/w/x apply differently to files vs directories, and why is least privilege the principle behind the permission model?"

## Common Wrong Mental Models
- **Wrong:** "`chmod 777` is an easy fix for permission problems."
  **Correct:** It grants read/write/execute to everyone — a security hole. Grant the *minimum* scope needed (least privilege).
- **Wrong:** "`r` on a directory lets you access files inside it."
  **Correct:** For directories, `x` (traverse) is what lets you access entries; `r` only lets you list names. You need `r`+`x` to list and access.
- **Wrong:** "`x` means the same thing on files and directories."
  **Correct:** On files it means executable; on directories it means traversable. Different semantics, same bit.
- **Wrong:** "setuid is harmless."
  **Correct:** A setuid-root executable runs with root privileges regardless of who runs it — a serious privilege-escalation risk if the binary is exploitable.

## Quiz
<details>
<summary>1. What does chmod 640 mean?</summary>
Owner rw- (6), group r-- (4), other --- (0). Read-write for owner, read for group, nothing for others.
</details>

<details>
<summary>2. Why must a private SSH key be chmod 600?</summary>
Least privilege — SSH refuses keys with group/other permissions because they'd let others read the key. 600 (owner-only) is the secure setting.
</details>

<details>
<summary>3. What does the sticky bit do on a directory?</summary>
Only the file's owner (or root) can delete files inside a world-writable directory — preventing others from deleting your files (classic: /tmp).
</details>

<details>
<summary>4. What's dangerous about setuid?</summary>
The file runs with its owner's privileges (often root) regardless of who executes it — a privilege-escalation vector if the binary is exploitable.
</details>

---
> [!info] Next
> [[Linux/Services/Systemd]]
