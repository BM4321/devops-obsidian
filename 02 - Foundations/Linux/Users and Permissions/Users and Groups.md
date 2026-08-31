---
title: "Users and Groups"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/What is Linux]]"
related:
  - "[[Linux/Users and Permissions/Permissions]]"
  - "[[SSH]]"
tags:
  - concept
  - linux
---

# Users and Groups

> [!abstract] One-line summary
> Linux identifies actors by **user (UID)** and **group (GID)**; every process and file belongs to a user, and the kernel enforces access based on that identity — with **privilege separation** (least privilege + `sudo`) as the core security principle.

## Identities: UID, GID, and Accounts

A Linux account is a name mapped to a numeric **UID**. Groups map to **GID**. Files and processes are tagged with these IDs; the kernel checks them against permission bits ([[Linux/Users and Permissions/Permissions]]).

```bash
id           # your uid, gid, and groups
whoami       # your username
cat /etc/passwd   # account database (name, uid, gid, home, shell)
cat /etc/group    # group membership
```

Important reserved IDs:
- **root = UID 0** — unrestricted superuser. Runs everything with full privilege.
- **System/service accounts** (e.g., `www-data`, `nginx`) — low-UID accounts used to run daemons with *limited* privilege.
- **Regular users** — high UIDs, normal permissions.

## The Key Security Principle: Privilege Separation

The most important operational lesson: **run each service under the least-privileged user that can do its job.**

- A **web server** runs as `www-data` / `nginx` (not root), so a compromise of the web process doesn't grant root.
- A **database** runs as `postgres`, so it can only touch its own data.
- Root is reserved for administration only.

This is why "running everything as root" is a top security anti-pattern: a single compromised root process means the attacker owns the whole machine (see [[Security Fundamentals]]).

## Users vs Service Accounts vs Root

| Type | UID | Purpose |
|------|-----|---------|
| root | 0 | System administration, full privilege |
| System/service | low (e.g., 33, 100+) | Run a specific daemon with minimal rights |
| Regular user | high (1000+) | Human accounts, `/home/<name>` |

## `sudo`: Escalation with Control

`sudo` runs a command as another user (usually root) *only when authorized*, and it's audited. It lets you avoid logging in as root while still performing admin tasks.

```bash
sudo -u www-data ls /var/www     # run as www-data
sudo systemctl restart nginx     # run as root
sudo -l                          # what are you allowed to sudo?
```

**Why sudo over "just use root"?**
- **Audit trail** — sudo logs who ran what.
- **Scoped privilege** — you escalate per-command, not for the whole session.
- **Least privilege** — day-to-day work runs as a normal user; escalation is explicit and limited.

## Scenario: "I need a dedicated user for my app"

```bash
sudo useradd -m -s /bin/bash appuser     # create with home dir and shell
sudo passwd appuser                       # set password (or use keys via SSH)
sudo -u appuser <command>                 # run as that user
```
Creating a dedicated unprivileged user for each service is the standard pattern (e.g., `appuser`, `postgres`, `nginx`).

## Scenario: "A service runs as root — is that a problem?"

Yes, usually. A root-run service means a compromise escalates to full control. Prefer a dedicated low-privilege user. If a service insists on binding a privileged port (<1024), the clean solution is a **port capability** (CAP_NET_BIND_SERVICE) or an **nginx reverse proxy** (which runs as root but spawns unprivileged workers) — not running your app as root (see [[Nginx]]).

## Explain It Yourself
> Explain to a peer: "What are UID and GID, and why is 'run services as an unprivileged dedicated user with sudo for admin' the correct security posture?"

## Common Wrong Mental Models
- **Wrong:** "You need root for everything on a server."
  **Correct:** Run services as dedicated low-privilege users; escalate with sudo only for admin tasks. Root is for administration, not service operation.
- **Wrong:** "sudo is just 'become root'."
  **Correct:** sudo is *controlled, audited* escalation — you run one command as another user with permission checks and a log, rather than being root for a whole session.
- **Wrong:** "Service accounts are optional."
  **Correct:** Service accounts are how you achieve privilege separation — the kernel limits each service's blast radius by running it under its own unprivileged user.

## Quiz
<details>
<summary>1. What is the UID of root, and why is running services as root dangerous?</summary>
UID 0 = root, unrestricted superuser. A compromised root process gives the attacker full control of the machine, so services should run under unprivileged dedicated users.
</details>

<details>
<summary>2. Why is sudo better than logging in as root?</summary>
sudo gives audited, per-command, scoped escalation — day-to-day work stays unprivileged, and each admin action is logged and authorized, supporting least privilege.
</details>

<details>
<summary>3. What is privilege separation and how does it limit a security breach?</summary>
Running each service under the least-privileged user that can do its job, so a compromise of one process can only access that user's resources — not the whole machine.
</details>

---
> [!info] Next
> [[Linux/Users and Permissions/Permissions]]
