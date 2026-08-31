---
title: "Linux Basics"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Linux]]"
  - "[[Command Line]]"
tags:
  - concept
  - linux
---

# Linux Basics

> [!abstract] Pointer note
> The full Linux curriculum now lives in the **Linux section** — [[Linux]] (hub) → [[Linux/Fundamentals/What is Linux]] → [[Linux/Processes/Processes and Scheduling]] → [[Linux/Filesystem/Filesystem Hierarchy]] → [[Linux/Users and Permissions/Permissions]] → [[Linux/Services/Systemd]] → [[Linux/Networking/Networking Basics]].

This note exists so older links keep resolving. For the complete, deep treatment of Linux as a production platform, go to the **[[Linux]]** hub and work through the section in order.

## Quick Orientation (the mental model)
- Linux = **kernel** (hardware + syscalls) + **userspace** (tools, daemons, shell).
- **Everything on disk is a file**; **everything running is a process**.
- Security = **permissions** + **privilege separation** (least privilege, `sudo`).
- Services = **systemd** units, managed with `systemctl`/`journalctl`.
- Networking = **interfaces**, **sockets**, `ss`, `ip`.

## See Also
- Hub: [[Linux]] — start here.
- [[Command Line]] · [[Docker]] · [[Nginx]] · [[SSH]]

---
> [!info] Next
> Start the section at [[Linux]] · Back to [[Software Architecture Roadmap]]
