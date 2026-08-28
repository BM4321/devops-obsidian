---
title: "Boot and System Concepts"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/What is Linux]]"
related:
  - "[[Linux/Services/Systemd]]"
  - "[[Linux/Processes/Processes and Scheduling]]"
tags:
  - concept
  - linux
---

# Boot and System Concepts

> [!abstract] One-line summary
> A Linux machine boots from firmware → bootloader → kernel → init (systemd), and every process is a descendant of the initial process (PID 1); understanding this chain explains service management and why systemd matters.

## The Boot Sequence

```mermaid
flowchart LR
    BIOS["firmware (BIOS/UEFI)<br/>POST + locate boot device"] --> BL["bootloader (GRUB)<br/>loads kernel into memory"]
    BL --> K["kernel<br/>initializes drivers, mounts root fs"]
    K --> INIT["init = PID 1 (systemd)<br/>starts services/targets"]
    INIT --> SERVICES["daemons, login, network"]
```

1. **Firmware (BIOS/UEFI).** On power-on, hardware self-checks (POST), then firmware finds a boot device and loads a **bootloader** (GRUB).
2. **Bootloader.** GRUB lets you choose a kernel/OS, loads the kernel image into memory, and hands control over.
3. **Kernel.** Initializes CPU/memory, loads drivers, **mounts the root filesystem** read-only, and starts the **init** process (PID 1).
4. **Init (systemd).** PID 1 is the ancestor of every process. It brings the system to its default **target** (e.g., `multi-user.target` or `graphical.target`), starting the services that define the desired state.

## PID 1 and Process Ancestry

**PID 1 (init/systemd) is the root of the process tree.** Every other process is a descendant. If a child process is orphaned (its parent dies), the kernel **reparents it to PID 1**, which adopts and reaps it. This is why systemd (as PID 1) manages essentially everything: services, mounts, sockets, timers.

```
PID 1 (systemd)
├── systemd-journald        (logging)
├── systemd-networkd        (networking)
├── sshd                    (SSH server)
│   └── sshd (session)
│       └── bash (your shell)
├── nginx
│   ├── nginx (master)
│   └── nginx (workers)
└── ...
```

## Targets, Not "Runlevels"

Old SysVinit had **runlevels** (0–6, numbers). systemd replaced them with **targets** (named groups of units):

| Target | Purpose | Rough old runlevel |
|--------|---------|--------------------|
| `poweroff.target` | shut down | 0 |
| `rescue.target` | minimal single-user | 1 |
| `multi-user.target` | normal multi-user, no GUI | 3 |
| `graphical.target` | multi-user + GUI | 5 |
| `reboot.target` | reboot | 6 |

```bash
systemctl get-default      # what target boots by default
systemctl isolate rescue.target   # switch to rescue
systemctl set-default multi-user.target  # boot into multi-user by default
```

This is the entry point to [[Linux/Services/Systemd]] (units, `systemctl`, `journalctl`).

## The System Call Interface (recap)

Everything the boot sequence does — loading files, starting processes, mounting filesystems — happens through **system calls** the kernel provides (`execve`, `mount`, `clone`, `read`, `write`). `strace` lets you watch a program's syscalls, which is an extremely powerful debugging technique:

```bash
strace -f -e trace=network nginx -t    # trace network syscalls
```

## Practical Boot Debugging

- `dmesg` / `journalctl -b` — kernel boot messages and this boot's logs ([[Linux/Services/Systemd]]).
- `systemctl list-units --failed` — services that failed to start.
- `systemctl isolate rescue.target` — boot to a minimal environment to fix things.

## Explain It Yourself
> Explain to a peer: "Walk through what happens from power-on to a running multi-user system, and why PID 1 is the ancestor of every process."

## Common Wrong Mental Models
- **Wrong:** "The kernel is the first thing that runs."
  **Correct:** Firmware runs first, then the bootloader loads the kernel, which starts init (PID 1). The kernel is started by the bootloader, not the other way around.
- **Wrong:** "Runlevels are still the model on modern Linux."
  **Correct:** systemd uses *targets*; runlevels are the older SysVinit model.
- **Wrong:** "PID 1 is just another process."
  **Correct:** PID 1 (systemd) is the ancestor of all processes, adopts orphans, and manages system state — it's the root of the process tree and the service manager.

## Quiz
<details>
<summary>1. List the boot sequence in order.</summary>
Firmware (BIOS/UEFI) → bootloader (GRUB) → kernel (drivers, mount root) → init/PID 1 (systemd) → targets/services.
</details>

<details>
<summary>2. Why is PID 1 (systemd) so central?</summary>
It's the ancestor of every process, adopts and reaps orphans, and as the service manager starts/controls services, mounts, sockets, and timers to reach the system's target.
</details>

<details>
<summary>3. What replaces runlevels in systemd, and give one example?</summary>
Targets — e.g., multi-user.target (normal multi-user, no GUI) and graphical.target (multi-user + GUI). Use systemctl to set/switch them.
</details>

---
> [!info] Next
> [[Linux/Processes/Processes and Scheduling]]
