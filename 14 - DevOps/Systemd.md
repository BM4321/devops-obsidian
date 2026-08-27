---
title: "Systemd"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
related:
  - "[[VPS Concepts]]"
tags:
  - concept
---

# Systemd

## Definition
The default service manager on modern Linux: it starts, stops, supervises, and restarts services (daemons), and manages system startup, logging, and timers.

## Why It Exists
A server needs to start services at boot and keep them running. systemd provides a standard way to define a service as a unit, start it, restart it on failure, and capture its logs.

## How It Works
Services are defined as **unit files** (`.service`) in `/etc/systemd/system/`. A unit declares the command, dependencies, restart policy, user, and environment.

```ini
# /etc/systemd/system/chat.service
[Unit]
Description=Chat API
After=network.target postgresql.service

[Service]
User=chat
WorkingDirectory=/opt/chat
ExecStart=/opt/chat/venv/bin/uvicorn app.main:app
Restart=always
RestartSec=5
EnvironmentFile=/etc/chat/env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chat
systemctl status chat
journalctl -u chat -f
```

## Common Mistakes
- Forgetting `Restart=always` so a crash doesn't self-heal.
- Running under root instead of a dedicated user.
- Missing `daemon-reload` after editing a unit.

## When To Use
Running any server process as a supervised service on a VPS (see [[VPS Concepts]]). Note: containers often use an init inside instead.

## Related Concepts
[[Linux Basics]] · [[VPS Concepts]] · [[Observability]]

## Quiz
<details>
<summary>What does `Restart=always` do and why is it important?</summary>
It makes systemd restart the service if it exits or crashes, providing basic self-healing so a transient failure doesn't leave your service down.
</details>

---
> [!info] Next
> [[Nginx]] · Back to [[Software Architecture Roadmap]]
