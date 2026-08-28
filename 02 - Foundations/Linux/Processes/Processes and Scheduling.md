---
title: "Processes and Scheduling"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/What is Linux]]"
related:
  - "[[Linux/Processes/Process Management]]"
  - "[[Linux/Fundamentals/Boot and System Concepts]]"
tags:
  - concept
  - linux
---

# Processes and Scheduling

> [!abstract] One-line summary
> A **process** is a program in execution — an address space, state, and identity (PID) managed by the kernel, which **schedules** many processes onto limited CPUs by rapidly switching between them; understanding states and scheduling is the basis for debugging anything "slow" or "stuck."

## What a Process Is

A process is more than "a running program." It is the kernel's record of one execution context, including:

- **PID (process ID)** and **PPID (parent PID)**.
- A **memory address space** (text, data, stack, heap) — isolated from other processes.
- **State** (running, sleeping, waiting, etc.).
- **Ownership** (real/effective UID/GID — see [[Linux/Users and Permissions/Users and Groups]]).
- Open **file descriptors**, environment, working directory.

When you run a program, the kernel **forks** a copy of the calling process and **execs** the new program image in that process — the classic fork/exec model. Every process except PID 1 has a parent.

## Process States

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Ready: timeslice used / preempted
    Ready --> Running: scheduled
    Running --> Sleeping: waiting on I/O or event
    Sleeping --> Ready: event completes
    Running --> Zombie: exits, parent hasn't reaped
    Zombie --> [*]: parent reaps (wait())
```

Key states you'll see in `ps`/`top`:
- **Running (R)** — on a CPU right now (or runnable).
- **Sleeping (S)** — waiting on I/O or an event; the common state for idle-but-alive processes.
- **Uninterruptible sleep (D)** — blocked in a kernel I/O operation (often disk); not interruptible even by signals.
- **Zombie (Z)** — process has exited but its parent hasn't called `wait()` to reap it. Zombies hold no memory but occupy a PID until reaped; a parent that never reaps leaves a pile of zombies.
- **Stopped (T)** — paused (e.g., `Ctrl+Z` / `SIGSTOP`).

## Scheduling: How Many Processes Share Few CPUs

A modern server has far more processes than CPU cores. The **scheduler** rapidly switches between processes, giving each a **time slice**, so that:

- CPUs stay busy (no core idle while work waits).
- Interactive processes respond quickly.
- All processes make progress (fairness, no starvation).

This is *preemptive multitasking*: the kernel can preempt a running process when its slice ends. Scheduling decisions weigh priority (nice value), I/O vs CPU-bound work, and fairness.

```mermaid
flowchart LR
    P1[process A] -->|"run for slice"| C[(CPU)]
    P2[process B] -->|"run for slice"| C
    P3[process C] -->|"run for slice"| C
    P4[process D] -->|"waiting"| C
```

## CPU-Bound vs I/O-Bound

Two distinct process profiles that affect scheduling and capacity planning:

- **CPU-bound**: does heavy computation, uses its full slice. E.g., image processing, ML training. These want more CPU.
- **I/O-bound**: mostly waits on disk/network. E.g., web servers, databases. These want more I/O throughput, not raw CPU.

You can't size a server without knowing which profile dominates your workload (relevant to [[Scalability]] and [[Cloud Fundamentals]]).

## The Concurrency Model for Servers

Understanding processes is the foundation for server concurrency:

- A classic server runs **one process per connection** (or per worker), letting the kernel schedule them.
- Modern high-concurrency servers use **threads** (multiple execution flows sharing one address space within a process) or **event loops** (one process handling many I/O waits via non-blocking syscalls, e.g., `epoll`).
- Containers ([[Docker]]) are processes with extra **namespace/cgroup** isolation — not virtual machines.

Each model has tradeoffs in isolation, memory, and context-switch cost. The process/scheduling model is the shared substrate for all of them.

## Scenario: "A process is using 100% CPU and everything is slow"

This is a *scheduling contention* problem: the busy process is starving others of CPU. Identify it (`top`), decide if it's legitimate work or a runaway (e.g., a busy loop), then either let it finish, kill it, or `nice`/`renice` it lower (see [[Linux/Processes/Process Management]]).

## Explain It Yourself
> Explain to a peer: "What is a process, and how does the kernel's scheduler let far more processes run than there are CPU cores?"

## Common Wrong Mental Models
- **Wrong:** "Each process has its own CPU."
  **Correct:** The scheduler shares a small number of CPUs among many processes by preemptive time-slicing.
- **Wrong:** "A zombie process is consuming memory."
  **Correct:** A zombie has exited and holds no memory — it's just an un-reaped entry in the process table occupying a PID. It's a parent that failed to call wait().
- **Wrong:** "A sleeping process is broken."
  **Correct:** Sleeping is normal — it's waiting on I/O or an event. It's the common state for idle-but-alive daemons.

## Quiz
<details>
<summary>1. What is a zombie process and why does it exist?</summary>
A process that has exited but whose parent hasn't called wait() to reap it. It holds no memory, just a PID/entry, until the parent reaps it (or PID 1 does if orphaned).
</details>

<details>
<summary>2. How does preemptive scheduling let many processes share few CPUs?</summary>
The kernel gives each runnable process a time slice, then preempts it and schedules the next. Rapid switching keeps CPUs busy and processes making progress.
</details>

<details>
<summary>3. What's the difference between CPU-bound and I/O-bound processes, and why does it matter?</summary>
CPU-bound uses full slices (needs CPU); I/O-bound mostly waits on disk/network (needs I/O throughput). It affects server sizing and capacity planning.
</details>

---
> [!info] Next
> [[Linux/Processes/Process Management]]
