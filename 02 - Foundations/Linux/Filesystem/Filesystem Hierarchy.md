---
title: "Filesystem Hierarchy"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/What is Linux]]"
related:
  - "[[Linux/Filesystem/Files and Inodes]]"
  - "[[Linux/Filesystem/Disk Management]]"
tags:
  - concept
  - linux
---

# Filesystem Hierarchy

> [!abstract] One-line summary
> The Filesystem Hierarchy Standard (FHS) defines where things live on a Linux system — config in `/etc`, logs/data in `/var`, programs in `/usr`, users in `/home` — and knowing it lets you find and manage anything on a server.

## The Big Picture

Linux organizes everything as a single tree rooted at `/`. Directories have conventional meanings defined by the FHS. Understanding the layout is not trivia — it's how you find configs, logs, binaries, and data on an unfamiliar server.

```mermaid
flowchart LR
    /["/ (root)"]
    / --> /bin["/bin — essential user binaries"]
    / --> /sbin["/sbin — essential system/admin binaries"]
    / --> /etc["/etc — system configuration"]
    / --> /home["/home — user home dirs"]
    / --> /root["/root — root's home"]
    / --> /var["/var — variable data (logs, spool)"]
    / --> /usr["/usr — user programs, libs, sources"]
    / --> /tmp["/tmp — temporary files"]
    / --> /proc["/proc — virtual: kernel/process info"]
    / --> /sys["/sys — virtual: kernel/device info"]
    / --> /dev["/dev — device files"]
    / --> /mnt["/mnt, /media — mount points"]
    / --> /opt["/opt — optional add-on software"]
```

## The Important Directories (and why)

| Path | Contents | Why it matters |
|------|----------|----------------|
| `/etc` | System-wide configuration files | Where you configure services: `/etc/nginx/`, `/etc/ssh/`, `/etc/systemd/system/`. |
| `/var` | Variable data: logs, spool, tmp | `/var/log/` for logs, `/var/lib/` for database/state. Grows over time. |
| `/usr` | User programs, libraries, headers | The bulk of installed software. `/usr/bin`, `/usr/lib`, `/usr/local`. |
| `/home` | User home directories | `/home/alice/` — where user files/config live. |
| `/root` | Root's home | Root's own files (separate from `/home`). |
| `/bin`, `/sbin` | Essential binaries | Now often symlinked to `/usr/bin`; tools needed early in boot. |
| `/tmp` | Temporary files | World-writable; cleared on reboot (usually). Not for persistent data. |
| `/proc`, `/sys` | Virtual filesystems | Kernel/process state exposed as files — powerful for introspection. |
| `/dev` | Device files | Hardware as files (e.g., `/dev/sda`). |
| `/opt` | Optional/add-on software | Third-party apps, some tools. |

## Virtual Filesystems: `/proc` and `/sys`

Two special filesystems are *not* real disks — they expose **kernel and process state as files**. Reading them is how you introspect a running system:

- `/proc/cpuinfo`, `/proc/meminfo`, `/proc/loadavg` — system info.
- `/proc/<pid>/` — per-process details (cmdline, env, fd, memory maps).
- `/sys/` — device and kernel subsystem info.

```bash
cat /proc/loadavg          # system load
cat /proc/meminfo | head   # memory
ls /proc/$$/fd             # your shell's open file descriptors
```

This "everything is a file" abstraction ([[Linux/Filesystem/Files and Inodes]]) is what makes tools like `top` work and is a core Unix design idea.

## `/etc` vs `/var` vs `/usr` — the mental shortcut

- **`/etc`** = *configuration* — how things are set up (changes rarely, backed up).
- **`/var`** = *state* — logs and data that change constantly (grows, needs cleanup/monitoring).
- **`/usr`** = *programs* — what's installed (changes on package install/upgrade).

When you deploy a server you'll touch `/etc` (config), watch `/var/log` (diagnostics), and let the package manager manage `/usr`.

## Scenario: "I need to find a service's config and logs"

```bash
ls /etc/nginx/            # config (convention: /etc/<name>/)
ls /var/log/nginx/        # logs (convention: /var/log/<name>/)
systemctl status nginx    # how it's managed
```
The FHS convention (`/etc/<name>/` for config, `/var/log/<name>/` for logs) is your map to any installed service.

## Explain It Yourself
> Explain to a peer: "Where would you look for configuration, logs, installed programs, and user files on a Linux server, and why is the distinction between /etc, /var, and /usr useful?"

## Common Wrong Mental Models
- **Wrong:** "Everything is stored in the root directory's immediate children only."
  **Correct:** The tree is deep and conventional. `/etc`, `/var`, `/usr` each have specific purposes that matter operationally.
- **Wrong:** "`/tmp` is a good place for persistent data."
  **Correct:** `/tmp` is for temporary files and is usually cleared on reboot. Persistent data belongs in `/var` or a data directory.
- **Wrong:** "`/proc` and `/sys` are real disks."
  **Correct:** They're virtual filesystems exposing kernel/process state as files — read them to introspect the system, not to store data.

## Quiz
<details>
<summary>1. Where would you typically find a service's configuration and its logs?</summary>
Config under /etc/<service>/ (e.g., /etc/nginx/); logs under /var/log/<service>/ (e.g., /var/log/nginx/).
</details>

<details>
<summary>2. Why is /proc useful to an engineer?</summary>
It's a virtual filesystem exposing kernel and per-process state as files (cpuinfo, meminfo, /proc/PID/*) — a way to introspect a running system with normal file tools.
</details>

<details>
<summary>3. What distinguishes /etc, /var, and /usr conceptually?</summary>
/etc = configuration (changes rarely); /var = variable state (logs/data, grows, needs monitoring); /usr = installed programs.
</details>

---
> [!info] Next
> [[Linux/Filesystem/Files and Inodes]]
