---
title: "What is Linux"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Linux]]"
  - "[[Linux/Fundamentals/Boot and System Concepts]]"
tags:
  - concept
  - linux
---

# What is Linux

> [!abstract] One-line summary
> Linux is a **kernel** — the privileged program that manages hardware and exposes system calls — and what you actually use is a **distribution** (kernel + GNU userspace tools + package manager) that together form a full operating system.

## The Kernel/Userspace Distinction

The single most important idea in understanding Linux (and Unix) is the split between two privilege domains:

- **Kernel mode (privileged).** The kernel directly controls CPU, memory, disk, and devices. It runs with full hardware access. It enforces process isolation, memory protection, and security.
- **User mode (unprivileged).** All programs you run live here. They **cannot touch hardware directly** — they must ask the kernel via **system calls** (syscalls) like `read()`, `write()`, `fork()`, `exec()`.

```mermaid
flowchart TB
    APP["app (user mode)"] -->|"syscall read()"| K["kernel (privileged)"]
    K -->|"hardware access"| HW["CPU/RAM/disk/device"]
```

This boundary is a security and stability mechanism: a misbehaving user program cannot crash the machine or read another process's memory — the kernel enforces isolation between them.

## Why the Kernel Exists

Without an operating system, every program would have to talk to every piece of hardware directly — a nightmare of drivers, concurrency, and security holes. The kernel provides:

- **Process management** — scheduling, isolation, lifecycle.
- **Memory management** — virtual memory, protection, allocation.
- **Filesystem** — the abstraction of bytes stored on disk as files.
- **Device drivers** — a uniform interface to diverse hardware.
- **Networking stack** — sockets, TCP/IP.
- **Security** — permissions, the syscall boundary.

## Linux vs GNU/Linux vs a "Distribution"

Precision matters for engineers:

| Term | Meaning |
|------|---------|
| **Linux** | Strictly, the **kernel** (started by Linus Torvalds, 1991). |
| **GNU/Linux** | The kernel plus the **GNU userspace tools** (coreutils: `ls`, `grep`, `bash`, `gcc`, …). Most "Linux" systems are technically GNU/Linux. |
| **Distribution** | A packaged combination of kernel + tools + package manager + init system + defaults (Ubuntu, Debian, RHEL, Fedora, Arch, Alpine). |

When someone says "I run Linux on my server," they almost always mean a *distribution*. The distribution is what you install; the kernel is what runs under it.

## Why Linux Dominates Servers

Several convergent reasons:
- **Free and open source** — no licensing cost, auditable.
- **Stability and performance** — designed for long-running, high-load servers.
- **Portability** — runs on everything from embedded to mainframes.
- **Tooling ecosystem** — the standard platform for DevOps, containers, cloud.
- **Containers** — Docker/Linux containers *are* Linux processes (see [[Docker]]), so Linux is the natural host.

Understanding this is why the whole DevOps/cloud curriculum ([[VPS Concepts]], [[Cloud Fundamentals]]) presumes Linux.

## The Key Consequences for an Engineer

1. **Everything you deploy runs as processes** managed by the kernel — so process concepts ([[Linux/Processes/Processes and Scheduling]]) underpin every service.
2. **Everything persistent is a file** on a filesystem — so the filesystem hierarchy ([[Linux/Filesystem/Filesystem Hierarchy]]) and inodes matter.
3. **Security is enforced by the kernel** through permissions and the syscall boundary — so least privilege ([[Linux/Users and Permissions/Permissions]]) is the kernel's design.

## Explain It Yourself
> Explain to a peer: "What is the difference between the kernel and userspace, and why does the syscall boundary exist as a security mechanism?"

## Common Wrong Mental Models
- **Wrong:** "Linux is a single OS you download."
  **Correct:** Linux is the kernel; you download a *distribution* (kernel + tools + package manager).
- **Wrong:** "Programs talk to hardware directly."
  **Correct:** User programs use system calls; only the kernel (privileged) touches hardware directly.
- **Wrong:** "Linux and GNU/Linux are interchangeable in every context."
  **Correct:** For precision, Linux = kernel; GNU/Linux = kernel + GNU userspace; a distribution is the packaged whole.

## Quiz
<details>
<summary>1. What is the fundamental difference between kernel mode and user mode?</summary>
Kernel mode has full hardware access and enforces isolation/security. User mode programs cannot touch hardware directly and must use system calls. This boundary prevents user bugs from crashing or corrupting the whole machine.
</details>

<details>
<summary>2. Why is 'I run Linux' usually imprecise?</summary>
Because what you install and use is a distribution (kernel + GNU userspace + package manager). Linux strictly refers to the kernel.
</details>

<details>
<summary>3. How does the syscall boundary provide security?</summary>
It forces all hardware access through the privileged kernel, which can enforce permissions and isolate processes, so a user program can't directly read another process's memory or corrupt hardware.
</details>

---
> [!info] Next
> [[Linux/Fundamentals/Boot and System Concepts]]
