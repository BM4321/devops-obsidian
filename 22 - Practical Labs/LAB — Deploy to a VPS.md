---
title: "LAB — Deploy to a VPS"
type: lab
stage: "6 - DevOps"
difficulty: hard
status: pending
prerequisites:
  - "[[Docker]]"
  - "[[Linux]]"
  - "[[SSH]]"
  - "[[Nginx]]"
  - "[[Linux/Services/Systemd]]"
related:
  - "[[Docker]]"
  - "[[Nginx]]"
  - "[[Linux/Services/Systemd]]"
  - "[[CI-CD]]"
  - "[[HTTPS]]"
tags:
  - lab
  - devops
  - deployment
  - vps
---

# LAB — Deploy to a VPS

> [!abstract] Objective
> Deploy a Dockerized app to a real VPS: provision a server, harden SSH, install Docker, run the app as a service, and put Nginx in front as a reverse proxy. You'll take a local container and make it a production deployment.

## Prerequisites
- [[Docker]] — the app you're deploying.
- [[Linux]] — the server OS.
- [[SSH]] — secure remote access.
- [[Nginx]] — the reverse proxy.
- [[Linux/Services/Systemd]] — running the app as a service.

## Goal
Build: a production deployment on a VPS with a hardened SSH config, a Dockerized app running under systemd, and Nginx reverse-proxying to it.

## Requirements
- [ ] Provision a VPS and connect via SSH.
- [ ] Harden SSH (key auth, disable root login).
- [ ] Install Docker and Docker Compose.
- [ ] Deploy the app and its dependencies.
- [ ] Run the app as a systemd service that restarts on failure.
- [ ] Nginx reverse-proxies to the app.
- [ ] The app is reachable from the public internet.

## Step-by-Step

### Step 1: Provision and connect
```bash
ssh root@YOUR_VPS_IP
# create a deploy user
adduser deploy
usermod -aG sudo deploy
```

### Step 2: Harden SSH
```bash
# copy your public key
ssh-copy-id deploy@YOUR_VPS_IP
# edit /etc/ssh/sshd_config:
#   PermitRootLogin no
#   PasswordAuthentication no
sudo systemctl restart sshd
```

### Step 3: Install Docker
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker deploy
sudo systemctl enable --now docker
```

### Step 4: Deploy the app
```bash
# on the server, clone or copy your repo
git clone https://github.com/you/myapp.git
cd myapp
docker compose up -d --build
```

### Step 5: Run under systemd
Create `/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=MyApp
After=docker.service
Requires=docker.service

[Service]
User=deploy
WorkingDirectory=/home/deploy/myapp
ExecStart=/usr/bin/docker compose up
ExecStop=/usr/bin/docker compose down
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
```

### Step 6: Nginx reverse proxy
Create `/etc/nginx/sites-available/myapp`:
```nginx
server {
    listen 80;
    server_name myapp.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```
```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### Step 7: Verify
```bash
curl http://YOUR_VPS_IP/
sudo systemctl status myapp
```

## Deliverables
- A hardened VPS with key-based SSH.
- A Dockerized app running under systemd.
- Nginx reverse-proxying to the app.
- A short note on your deployment and rollback plan.

## Verification
- [ ] SSH with a key works; password and root login are disabled.
- [ ] `docker compose up -d` starts the app and dependencies.
- [ ] `systemctl status myapp` shows active (running).
- [ ] Killing the app process causes systemd to restart it.
- [ ] `curl http://YOUR_VPS_IP/` returns the app.

## Stretch Goals
- Add HTTPS with certbot (see [[LAB — Add HTTPS]]).
- Add a CI/CD pipeline that deploys on push.
- Add a rollback script that redeploys the previous image.

## Common Pitfalls
- Leaving root login and password auth enabled.
- Running the app in the foreground — it dies when SSH closes.
- No systemd — the app doesn't restart on crash or reboot.
- Nginx not reloaded after config changes.
- Forgetting to open the firewall port.

## Reflection Questions
- Why disable root login and password auth?
- What does systemd give you over running the app manually?
- How would you roll back a bad deployment?

---
> [!info] Related
> [[LAB — Dockerize an Application]] · [[LAB — Add HTTPS]] · [[LAB — Add Monitoring]] · [[Nginx]]
