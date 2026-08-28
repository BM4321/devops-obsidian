---
title: "Process Management"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Processes/Processes and Scheduling]]"
related:
  - "[[Linux/Fundamentals/Boot and System Concepts]]"
  - "[[Linux/Services/Systemd]]"
tags:
  - concept
  - linux
---

# Process Management

> [!abstract] One-line summary
> Process management is **inspection** (`ps`, `top`, `htop`), **signaling** (`kill`, `Ctrl+Z`), and **lifecycle control** (foreground/background, daemonizing) — and the key mental model is the Unix **signal** as the way you tell a process to do something.

## Inspecting Processes

```bash
ps aux                  # snapshot of all processes, all users, with CPU/mem
ps -ef                  # full format, standard listing
top                     # live, refreshable view sorted by CPU
htop                    # interactive, nicer top (if installed)
pgrep -l nginx          # find PIDs by name
```

**Reading `ps aux`:** each row is a process with its user, PID, %CPU, %MEM, state, start time, and command. `ps aux` is your first stop when "something is slow" or "something is eating memory."

## Signals: The Way You Talk to Processes

A **signal** is a one-way notification the kernel delivers to a process. The most important:

| Signal | Number | Effect |
|--------|:---:|--------|
| `SIGTERM` | 15 | **Polite** termination — ask the process to clean up and exit. Default `kill`. |
| `SIGKILL` | 9 | **Forceful** — cannot be caught/ignored. Last resort. |
| `SIGHUP` | 1 | Hangup; daemons often reload config on this. |
| `SIGINT` | 2 | Interrupt (Ctrl+C). |
| `SIGSTOP` | 19 | Pause (unlike Ctrl+Z which is `SIGTSTP`; SIGSTOP can't be ignored). |
| `SIGCONT` | 18 | Resume after stop. |

```bash
kill -TERM <pid>        # polite shutdown (preferred)
kill -9 <pid>           # force kill (only if TERM fails)
kill -HUP <pid>         # many daemons reload config on HUP
pkill -f "python app"   # signal by pattern
```

**The rule:** try `SIGTERM` first (it lets the process flush state, close connections, release resources). Only escalate to `SIGKILL` when the process won't die or is wedged — `SIGKILL` can corrupt data and leave locks, since the process gets no chance to clean up.

## Foreground and Background

```bash
long_running_job &      # start in background (returns a PID)
jobs                    # list background jobs of this shell
fg 1                    # bring job 1 to foreground
Ctrl+Z                  # suspend foreground job (SIGTSTP)
bg 1                    # resume job 1 in background
```

When a shell exits, its background jobs may be terminated. To keep something running after logout you either use a service ([[Linux/Services/Systemd]]) or a tool like `nohup`/`tmux`/`screen`. **The correct, modern way to run a long-lived server process is systemd**, not a shell background job.

## Daemons and Long-Running Processes

A **daemon** is a background process that runs independently of a terminal (e.g., `sshd`, `nginx`). In practice:

- The **master** process manages config and spawns **worker** processes that do the work.
- Restarting, starting, and logging are handled by **systemd** ([[Linux/Services/Systemd]]), not by hand-killing.
- `ps aux | grep <name>` is how you check whether a daemon is running.

## Orphans, Zombies, and Their Management

- **Orphan:** a process whose parent died; the kernel reparents it to PID 1 (systemd), which adopts and reaps it.
- **Zombie:** an exited process not yet reaped by its parent (see [[Linux/Processes/Processes and Scheduling]]). You can't `kill` a zombie; the parent must reap it. A parent that never reaps creates zombie buildup — a sign of a buggy parent. systemd (PID 1) reaps orphans.

## Scenario: "A runaway process is eating CPU"

```bash
top                      # find the PID eating CPU
ps -fp <pid>             # confirm what it is before you act
kill -TERM <pid>         # polite first
# if still alive:
kill -9 <pid>            # force
```
Always identify a process before killing it — `kill -9` on the wrong PID is how accidents happen.

## Scenario: "My server process won't stop"

```bash
systemctl status <svc>   # is it managed by systemd? (prefer systemctl stop)
kill -TERM <pid>         # if unmanaged, polite first
kill -9 <pid>            # escalate only if needed
```
If the process is managed by systemd, use `systemctl stop <svc>` — that sends TERM and cleans up properly ([[Linux/Services/Systemd]]).

## Explain It Yourself
> Explain to a peer: "What is a Unix signal, and why should you prefer SIGTERM over SIGKILL?" Then explain the difference between an orphan and a zombie process.

## Common Wrong Mental Models
- **Wrong:** "`kill -9` is the normal way to stop a process."
  **Correct:** `kill -9` (SIGKILL) forces immediate termination with no cleanup, risking corruption. Prefer `SIGTERM` (polite) and escalate only if needed.
- **Wrong:** "You can kill a zombie to get rid of it."
  **Correct:** A zombie is already dead; it's an un-reaped entry. The *parent* must reap it (or it gets reparented to PID 1).
- **Wrong:** "A background job survives logout."
  **Correct:** The shell may terminate background jobs on exit. Use systemd (or tmux/nohup) for processes that must survive logout.

## Quiz
<details>
<summary>1. Why prefer SIGTERM over SIGKILL?</summary>
SIGTERM is cooperative — the process can clean up (flush, close connections, release locks) and exit gracefully. SIGKILL bypasses cleanup and can corrupt data or leave locks.
</details>

<details>
<summary>2. What's the difference between a zombie and an orphan?</summary>
A zombie is an exited process whose parent hasn't reaped it (holds a PID). An orphan is a running process whose parent died; the kernel reparents it to PID 1, which adopts and reaps it.
</details>

<details>
<summary>3. How should a long-running server process be managed?</summary>
Via systemd (systemctl start/stop/status), not a shell background job. systemd supervises, restarts on failure, and logs via journald.
</details>

---
> [!info] Next
> [[Linux/Filesystem/Filesystem Hierarchy]]
