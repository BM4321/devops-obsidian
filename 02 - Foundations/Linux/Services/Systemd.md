---
title: "Systemd"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/Boot and System Concepts]]"
related:
  - "[[Linux/Processes/Process Management]]"
  - "[[SSH]]"
  - "[[Nginx]]"
tags:
  - concept
  - linux
---

# Systemd

> [!abstract] One-line summary
> systemd is the **init system and service manager** (PID 1) that starts, supervises, restarts, and logs services through declarative **unit files** and the `systemctl`/`journalctl` commands — the standard way production services are managed on modern Linux.

## What systemd Is

systemd is PID 1 — the first process the kernel starts ([[Linux/Fundamentals/Boot and System Concepts]]). As such it is both:
- The **ancestor of all processes** (adopts and reaps orphans).
- The **service manager** — it starts, supervises, and stops units.

A **unit** is a systemd resource with a declarative config file. The most common is a **service** unit (`.service`). Other unit types include `target` (grouping), `socket`, `mount`, `timer`, `path`.

## Units: The Declarative Model

Services are defined in unit files:
- **System units:** `/etc/systemd/system/` (admin), `/usr/lib/systemd/system/` (packaged).
- A unit file is INI-style: `[Unit]`, `[Service]`, `[Install]`.

Example `/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=My Application
After=network.target postgresql.service   # start after these
Wants=network.target

[Service]
User=appuser            # run as unprivileged user (privilege separation!)
ExecStart=/usr/bin/myapp --config /etc/myapp/config.json
Restart=on-failure      # auto-restart on crash
RestartSec=5            # wait 5s before restarting
EnvironmentFile=/etc/myapp/env

[Install]
WantedBy=multi-user.target   # start at boot in multi-user target
```

## systemctl: Managing Services

```bash
systemctl start myapp        # start now
systemctl stop myapp         # stop
systemctl restart myapp      # restart
systemctl reload myapp       # signal reload (doesn't stop the service)
systemctl enable myapp       # start at boot
systemctl disable myapp      # don't start at boot
systemctl status myapp       # status + recent logs
systemctl is-active myapp    # active/inactive (for scripting)
```

**The key command for operators is `systemctl status`** — it shows the service state, PID, and its recent journal output, which is usually the first place to look when something's broken.

## journalctl: Reading Logs

systemd captures each service's stdout/stderr and kernel messages in the **journal**:

```bash
journalctl -u myapp          # logs for a unit
journalctl -u myapp -f       # follow (tail) live
journalctl -b                # this boot's logs
journalctl -p err            # errors and above
journalctl --since "1 hour ago"
```
Because systemd owns stdout/stderr, **any service run under systemd gets centralized logging** — no manual log-file setup needed.

## The Reload vs Restart Distinction

- **`reload`** — signals the service to re-read its config without stopping (uses `ExecReload`; e.g., nginx `reload`). Zero downtime.
- **`restart`** — stops and starts; brief downtime, but picks up *all* changes (including code/binaries).

Use `reload` for config-only changes where the service supports it; use `restart` when binaries or major state change.

## Restart Policies and Supervision

`Restart=` controls supervision:
- `no` — never auto-restart.
- `on-failure` — restart on nonzero exit (good default for most apps).
- `always` — restart even on clean exit.

Combined with `RestartSec`, this is how systemd keeps a crashed app alive — a core part of server reliability. But note: this is *process* supervision, not *health* supervision (see [[Health Checks]]).

## Scenario: "My service won't start"

```bash
systemctl status myapp        # state + why (look for the error)
journalctl -u myapp -n 50     # last 50 log lines — the real reason
systemctl cat myapp           # show the unit definition
```
The journal is your first diagnostic. Common causes: missing `EnvironmentFile`, wrong `ExecStart` path, port already in use, permission denied for `User=`.

## Scenario: "I want my app to start on boot and restart on crash"

Write `/etc/systemd/system/myapp.service` with `User=appuser`, `Restart=on-failure`, `WantedBy=multi-user.target`, then:
```bash
sudo systemctl daemon-reload     # re-read unit files after edits
sudo systemctl enable --now myapp   # enable at boot AND start now
```

## Explain It Yourself
> Explain to a peer: "What is a systemd service unit, and why is systemctl status + journalctl the first thing you check when a service fails?"

## Common Wrong Mental Models
- **Wrong:** "systemd is just 'the thing that starts services at boot.'"
  **Correct:** It's PID 1 — the ancestor of all processes, the service supervisor (auto-restart), and the central log collector, all from declarative units.
- **Wrong:** "`reload` and `restart` are interchangeable."
  **Correct:** reload signals re-reading config (no downtime); restart stops/starts (picks up binary changes, brief downtime).
- **Wrong:** "You need to set up your own log files for a systemd service."
  **Correct:** systemd captures stdout/stderr to the journal; use journalctl. (You may still log elsewhere for retention, but journaling is automatic.)
- **Wrong:** "Running a service as root is fine under systemd."
  **Correct:** Use `User=` to run services unprivileged — privilege separation still applies (see [[Linux/Users and Permissions/Users and Groups]]).

## Quiz
<details>
<summary>1. What does systemctl enable vs start do?</summary>
enable registers the service to start at boot (adds to the target); start launches it now. `enable --now` does both.
</details>

<details>
<summary>2. What's the first diagnostic step when a service fails to start?</summary>
`systemctl status <svc>` (state + recent journal) and `journalctl -u <svc> -n 50` (the actual error). The journal is where systemd records the failure reason.
</details>

<details>
<summary>3. What does Restart=on-failure do, and what reliability role does it play?</summary>
It tells systemd to restart the unit if it exits with a nonzero status (a crash). Combined with RestartSec, it provides automatic process supervision — a basic reliability mechanism (though not health-based).
</details>

<details>
<summary>4. When should you use reload instead of restart?</summary>
For config-only changes on a service that supports ExecReload (e.g., nginx). It re-reads config with zero downtime; restart stops/starts and is needed for binary/major changes.
</details>

---
> [!info] Next
> [[Linux/Networking/Networking Basics]]
