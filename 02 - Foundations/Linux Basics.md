---
title: "Linux Basics"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Command Line]]"
tags:
  - concept
---

# Linux Basics

## Definition
Understanding the Linux operating system as a production platform: the filesystem hierarchy, processes, permissions, users, services (systemd), and package management. The substrate for all servers.

## Why It Exists
Nearly all backend infrastructure runs on Linux. You cannot debug or deploy what you cannot understand. Server administration is Linux administration.

## Mental Model
Linux is layers: hardware → kernel (processes, memory, devices) → userspace (the programs, shell, filesystem you touch). Everything on disk is a file; everything running is a process.

## How It Works
- **Filesystem hierarchy:** `/etc` (config), `/var` (logs/data), `/home`, `/bin`, `/usr`.
- **Permissions:** `r/w/x` per owner/group/other. `chmod` and `chown`.
- **Processes:** every running program; `ps`, `top`, `kill`. Daemons run in background (systemd services).
- **Package manager:** apt/yum/dnf to install software.
- **Logs:** usually `/var/log/`.

## Example
```bash
systemctl status nginx        # service status
journalctl -u nginx -f        # follow service logs
ps aux | grep python          # find a process
chmod 600 ~/.ssh/id_rsa       # secure a key
tail -f /var/log/nginx/error.log
```

## Common Mistakes
- Running everything as root.
- `chmod 777` everywhere instead of least privilege.
- Editing configs without backups or `systemctl reload`.

## When To Use
Foundational for every deployment stage from [[DevOps]] onward.

## Related Concepts
[[Command Line]] · [[Docker]] · [[Nginx]]

## Quiz
<details>
<summary>Why should a production process run under an unprivileged user?</summary>
Least privilege: if the process is compromised, the attacker's blast radius is limited to that user's permissions rather than the whole machine.
</details>

---
> [!info] Review
> Practice inside a VM or the lab.

---
> [!info] Next
> [[Command Line]] · Back to [[Software Architecture Roadmap]]
