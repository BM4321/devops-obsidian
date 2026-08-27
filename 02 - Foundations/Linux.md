---
title: "Linux"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[VPS Concepts]]"
tags:
  - concept
---

# Linux (Server OS)

## Definition
The open-source operating system (kernel + GNU tools) that runs the vast majority of servers. The substrate of nearly all backend infrastructure.

## Why It Exists
Linux is free, stable, secure, and universal — it runs the internet. Understanding it is prerequisite to deploying and operating any server software.

## How It Works
- Kernel manages processes, memory, files, devices.
- Userspace: shell, daemons, filesystem, package manager.
- Key concepts: filesystem hierarchy, permissions, processes, services, logs.

## See Also
The full treatment lives in [[Linux Basics]]. This note exists as a canonical link target for prerequisites.

## Quiz
<details>
<summary>Why should production processes run as non-root users?</summary>
Least privilege: a compromised process can't take over the whole machine if it runs under an unprivileged user.
</details>

---
> [!info] Next
> [[Linux Basics]] · Back to [[Software Architecture Roadmap]]
