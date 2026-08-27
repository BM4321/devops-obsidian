---
title: "VPS Concepts"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
  - "[[Command Line]]"
  - "[[Firewalls]]"
related:
  - "[[Cloud Fundamentals]]"
  - "[[Compute]]"
  - "[[Nginx]]"
  - "[[Docker]]"
  - "[[Backups]]"
tags:
  - concept
  - cloud
  - infrastructure
  - linux
---

# VPS Concepts

## Definition
A **Virtual Private Server (VPS)** is a virtual machine rented from a cloud provider, running its own OS, with dedicated (or guaranteed-share) CPU, RAM, and disk. It is the simplest form of **IaaS**: you get a Linux box with a public IP and full root access, and you are responsible for everything on it — OS, runtime, app, security, backups.

## Why It Exists
A VPS is the **best teaching tool and the cheapest production start** for a single service. It gives you **full control** (root, any software, any config) at a **low, predictable cost**, without buying hardware. It forces you to learn the real mechanisms — SSH, systemd, firewalls, process management — that managed services hide. Once you master a VPS, you understand what a managed service is doing for you, and you can debug it.

## Mental Model
A VPS is a **rented apartment you fully furnish and maintain**:

- The provider owns the **building** (physical server, power, network) and the **walls** (hypervisor isolation).
- You own **everything inside**: the OS, the furniture (software), the locks (firewall/SSH), and the cleaning (updates, backups).
- If you leave the door unlocked (default SSH, weak password), anyone can walk in — the landlord won't protect you.

## How It Works
### Virtualization
A **hypervisor** (e.g. KVM) partitions one physical server into isolated VMs. Each VM has its own kernel, filesystem, and network interface. KVM (hardware-assisted) gives near-native performance; OpenVZ (container-based) shares the host kernel and is cheaper but less isolated.

### Choosing specs
| Resource | What it affects | How to choose |
|----------|-----------------|---------------|
| **CPU** | Throughput, concurrency | 1–2 vCPU for a small API; more for CPU-bound work |
| **RAM** | Concurrency, in-memory caches | 1–2GB small; 4GB comfortable; 8GB+ for DBs/Redis |
| **Disk** | Storage, I/O speed | SSD for DBs; NVMe for high I/O; size for data volume |
| **Bandwidth** | Cost, throughput | Watch egress costs; CDN offloads static traffic |

### SSH access
SSH is your remote shell. You connect with a **key pair** (private key on your machine, public key on the server) — never a password.
```bash
ssh-keygen -t ed25519 -C "you@example.com"   # generate a key pair
ssh-copy-id user@SERVER_IP                    # install your public key
ssh user@SERVER_IP                            # connect
```

### systemd services
systemd runs and supervises your app as a **service** — it starts it on boot, restarts it on crash, and captures logs.
```ini
# /etc/systemd/system/chat-api.service
[Unit]
Description=Chat API
After=network.target postgresql.service

[Service]
User=chat
WorkingDirectory=/opt/chat
ExecStart=/opt/chat/.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
Restart=always
RestartSec=3
EnvironmentFile=/etc/chat/env

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chat-api
sudo systemctl status chat-api
journalctl -u chat-api -f
```

## Example
A minimal hardened VPS for the chat API:
```bash
# 1. Create a non-root user
adduser chat
usermod -aG sudo chat

# 2. Install your SSH key, disable password login
# 3. Configure UFW firewall
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable

# 4. Install fail2ban to block brute-force SSH
sudo apt install fail2ban
sudo systemctl enable --now fail2ban

# 5. Deploy app as a systemd service (above)
```

## Code Example
A hardening script (idempotent-ish):
```bash
#!/usr/bin/env bash
set -euo pipefail

# Disable root SSH login
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
# Disable password auth (keys only)
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# Firewall: only SSH, HTTP, HTTPS
sudo ufw default deny incoming
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Automatic security updates
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## Architecture Example
```mermaid
flowchart TB
    U[User] -->|443| N[Nginx - TLS, reverse proxy]
    N -->|127.0.0.1:8000| API[FastAPI systemd service]
    API --> DB[(PostgreSQL)]
    API --> R[(Redis)]
    N -->|static| OS[Object storage / CDN]
    subgraph VPS[The VPS]
        N
        API
        DB
        R
    end
    FW[UFW firewall] -.protects.-> VPS
    F2B[fail2ban] -.blocks brute force.-> VPS
```
Nginx terminates TLS and proxies to the app on localhost; the app talks to local DB/Redis; static assets are offloaded. The firewall only exposes 22/80/443.

## Tradeoffs
| Criterion | VPS | Managed service |
|-----------|-----|-----------------|
| Control | Full (root) | Limited |
| Cost (small) | Low, predictable | Higher per unit |
| Operational burden | High (you do everything) | Low |
| Learning value | High | Low |
| Reliability | Your responsibility | Provider SLA |
| Scaling | Manual, vertical first | Often automatic |

## Common Mistakes
- **Leaving SSH password auth on** → brute-force compromise. Keys only.
- **Running as root** → a single app bug = full server compromise. Use a non-root user.
- **No firewall** → every port exposed. Default-deny.
- **No fail2ban / rate limiting** → SSH brute force.
- **No backups** → data loss is permanent. Test restores ([[Backups]]).
- **Sizing by guess** instead of measuring memory/CPU under load.
- **Not using systemd** → app dies on crash or reboot and stays down.

## When To Use
- Learning infrastructure fundamentals.
- A single low-to-medium traffic service where cost and control matter.
- Running the chat app's first production deployment.
- When you need software/config that a managed platform won't allow.

## When NOT To Use
- When you need **automated HA, backups, and patching** without doing it yourself → managed services.
- When traffic is **spiky** and you want automatic scaling → autoscaling compute.
- When you have **many services** to orchestrate → consider a platform (and, much later, Kubernetes).

## Related Concepts
- [[Linux Basics]] — the OS you're administering.
- [[Cloud Fundamentals]] — where a VPS fits in IaaS.
- [[Compute]] — VPS vs container vs serverless.
- [[Nginx]] — the reverse proxy in front of your app.
- [[Firewalls]] — UFW and network security.
- [[Backups]] — protecting the data on your VPS.

## Case Study
The chat app's first production box: a 2 vCPU / 4GB VPS running Nginx, FastAPI (systemd), PostgreSQL, and Redis. The team hardened it (non-root user, key-only SSH, UFW, fail2ban, unattended-upgrades), set up nightly backups with tested restores, and put static assets on a CDN. It ran fine for months. When traffic grew and they needed automated backups/HA and zero-downtime scaling, they moved the DB to a managed service and the API to autoscaling compute — but the VPS taught them exactly what those services were doing.

## Quiz
<details>
<summary>1. Why should you disable SSH password authentication on a VPS?</summary>
Passwords are brute-forceable and reusable. Key-based auth uses a private key that never leaves your machine, so a leaked password or a brute-force attack can't get in. Combined with fail2ban and a non-root user, this dramatically reduces compromise risk.
</details>

<details>
<summary>2. What does a systemd service give you that running the app in a terminal doesn't?</summary>
Supervision and lifecycle management: it starts the app on boot, restarts it automatically if it crashes (Restart=always), captures logs to journald, and runs under a dedicated user with a controlled environment. A terminal process dies when you log out and isn't restarted.
</details>

<details>
<summary>3. Why is a VPS a better first step than a managed platform?</summary>
It exposes the mechanisms — SSH, systemd, firewalls, process management, backups — that managed services abstract away. Mastering them lets you debug and reason about what a managed service is doing, and makes you a better engineer rather than a button-pusher.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your VPS is compromised. You discover an unknown process running as root and outbound connections to a foreign IP. Walk through your immediate response, how you'd determine the entry vector, and how you'd rebuild the box so it can't happen again.

<details>
<summary>Reference approach</summary>
**Contain:** snapshot the disk for forensics, then isolate the box (block outbound, or take it off the network) to stop data exfiltration and lateral movement. **Investigate:** check `journalctl`, `auth.log` for SSH, running processes (`ps auxf`), listening ports (`ss -tlnp`), cron jobs, systemd units, and recently modified files; look for a weak password, exposed service, or unpatched CVE. **Assume the worst:** rotate all secrets/keys that touched the box. **Rebuild, don't patch:** provision a fresh VPS, apply the hardening baseline (non-root user, key-only SSH, UFW default-deny, fail2ban, unattended-upgrades, least-privilege service users), restore from a **tested backup**, and redeploy via IaC so the config is auditable. **Prevent recurrence:** add monitoring/alerting, restrict outbound egress, and treat the incident as a lesson — document it and update the runbook. The senior move is to treat the box as untrusted and rebuild from code, not to try to "clean" it.
</details>

---
> [!info] Next
> [[Compute]] · Back to [[Software Architecture Roadmap]]
