---
title: "Linux"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[VPS Concepts]]"
  - "[[Docker]]"
  - "[[Nginx]]"
tags:
  - concept
  - linux
---

# Linux — The Complete Self-Teaching Section

> [!abstract] Purpose
> Linux is the substrate of virtually all backend infrastructure. This section teaches it as a real operating system — the kernel, processes, filesystem, permissions, services, and networking — not as a list of commands. Work the notes in order; each builds on the last and ends with retrieval practice. The depth target is **Level 4**: you should be able to operate, debug, and make architecture decisions about Linux servers.

## The One-Sentence Mental Model

> **Linux is a layered system: the **kernel** manages hardware (CPU, memory, disk, devices) and provides a uniform interface; the **userspace** (processes, the shell, the filesystem, daemons) runs on top of it; and **everything on disk is a file** while **everything running is a process** — mediated by permissions and the kernel's system-call boundary.**

Hold that sentence and unpack it and most of Linux follows. The rest of the section unpacks it.

---

## What Linux Actually Is

Linux is **an operating system** built from two cooperating parts:

1. **The kernel** — the privileged core that talks to hardware, schedules processes, manages memory, and enforces security. It exposes a **system call (syscall) interface** that programs use to request work.
2. **The userspace** — everything else: the GNU tools (`ls`, `grep`, `bash`), daemons, libraries, package managers, and the applications you run. Userspace programs cannot touch hardware directly; they ask the kernel via syscalls.

This separation is *the* defining architecture of a modern OS. See [[Linux/Fundamentals/What is Linux]] for the full picture and why "Linux is the kernel; GNU/Linux is the whole OS."

```mermaid
flowchart TB
    HW["Hardware<br/>(CPU, RAM, disk, NIC)"]
    KERNEL["Kernel<br/>(processes · memory · devices · syscalls)"]
    US["Userspace<br/>(shell, tools, daemons, apps)"]
    HW --> KERNEL
    KERNEL -->|"system calls"| US
```

---

## The Section Map (read in order)

### 1. Fundamentals
- [[Linux/Fundamentals/What is Linux]] — kernel vs userspace, distributions, why Linux dominates servers.
- [[Linux/Fundamentals/Boot and System Concepts]] — the boot sequence, runlevels/targets, the syscall interface.

### 2. Processes
- [[Linux/Processes/Processes and Scheduling]] — what a process is, PID/PPID, states, how the scheduler runs them.
- [[Linux/Processes/Process Management]] — `ps`/`top`/`htop`, signals, `kill`, backgrounding, zombies/daemons.

### 3. Filesystem
- [[Linux/Filesystem/Filesystem Hierarchy]] — FHS, where things live (`/etc`, `/var`, `/usr`, `/home`, `/tmp`).
- [[Linux/Filesystem/Files and Inodes]] — everything-is-a-file, inodes, hard/soft links, the virtual filesystem (`/proc`, `/sys`).
- [[Linux/Filesystem/Disk Management]] — mounting, partitions, `df`/`du`, filesystems (ext4, XFS), quotas.

### 4. Users and Permissions
- [[Linux/Users and Permissions/Users and Groups]] — UID/GID, accounts, `sudo`, privilege separation.
- [[Linux/Users and Permissions/Permissions]] — `r/w/x`, ownership, `chmod`/`chown`, umask, setuid/setgid, ACLs.

### 5. Services
- [[Linux/Services/Systemd]] — units, targets, `systemctl`, `journalctl`, service lifecycle.

### 6. Networking
- [[Linux/Networking/Networking Basics]] — interfaces, IP, sockets, `ss`, `ping`/`traceroute`, `/etc/hosts` vs DNS.

---

## The Command Families (with what each teaches)

Commands are not the goal — the *concepts behind them* are. As you read each note, map every command to the concept it exercises:

| Concept | Commands | The concept underneath |
|---------|----------|------------------------|
| Processes | `ps`, `top`, `htop`, `kill`, `jobs`, `fg/bg` | processes, signals, scheduling |
| Filesystem | `ls`, `stat`, `ln`, `df`, `du`, `mount` | inodes, hard/soft links, mounts |
| Permissions | `chmod`, `chown`, `umask`, `id`, `groups` | least privilege, UID/GID |
| Services | `systemctl`, `journalctl` | systemd units, targets |
| Networking | `ss`, `ip`, `ping`, `traceroute`, `nc` | interfaces, sockets, connectivity |

A senior engineer reads `ps aux` and thinks *"which process, under which user, using what"* — not just "a command." Build that habit now.

---

## The Failure Modes You Will Eventually Hit (all covered later)

- A process consuming 100% CPU → [[Linux/Processes/Processes and Scheduling]] · [[Linux/Processes/Process Management]]
- "Permission denied" on a file → [[Linux/Users and Permissions/Permissions]]
- Disk full / `No space left on device` → [[Linux/Filesystem/Disk Management]]
- A service won't start → [[Linux/Services/Systemd]]
- Can't reach a server → [[Linux/Networking/Networking Basics]]
- Accidentally `chmod 777` / running as root → [[Linux/Users and Permissions/Users and Groups]]

Read these proactively so failure doesn't catch you cold.

---

## How to Use This Section

1. **Read actively.** After each note, answer its **Explain It Yourself** prompt from memory and write it down.
2. **Do it, don't just read it.** Run every command in a VM or your lab machine. Break things in a sandbox and fix them.
3. **Connect to the curriculum.** Linux is the substrate for [[Docker]], [[Nginx]], and every deployment stage. Your [[Git]] history runs on a Linux filesystem; your server processes are Linux processes. See the graph view for context.

---

## Explain It Yourself
> Explain to a peer: "Why is Linux best understood as kernel + userspace, and what does 'everything on disk is a file, everything running is a process' mean in practice?"

## Common Wrong Mental Models
- **Wrong:** "Linux is one specific operating system you download."
  **Correct:** Linux is the kernel; distributions (Ubuntu, Debian, RHEL, Alpine) package the kernel + userspace tools into a full OS.
- **Wrong:** "Commands are the most important thing to learn."
  **Correct:** Commands are expressions of underlying concepts (processes, inodes, permissions). Master the concepts and commands become obvious.
- **Wrong:** "You need root to do anything useful."
  **Correct:** Least privilege is the norm; `sudo` escalates only when needed. Running as root is how servers get owned.

## Related Concepts
- [[Command Line]] — the shell interface into Linux.
- [[Docker]] — containers are Linux processes with isolated namespaces/cgroups.
- [[Nginx]] · [[Linux/Services/Systemd]] — Linux services you'll operate.
- [[Git]] — runs on the Linux filesystem and process model.

---
> [!info] Next
> Start at [[Linux/Fundamentals/What is Linux]] · Back to [[Software Architecture Roadmap]]
