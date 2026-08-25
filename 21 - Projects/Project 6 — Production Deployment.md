---
title: "Project 6 — Production Deployment"
type: project
stage: "11 - DevOps"
status: not-started
prerequisites:
  - "[[Project 5 — Chat Application]]"
  - "[[DevOps]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 6 — Production Deployment

> [!abstract] Outcome
> Take the Project 5 chat app and deploy it to a real VPS with Docker, Nginx, HTTPS, CI/CD, backups, and monitoring. Proves you understand the DevOps and Cloud stages.

## Requirements
Run the chat app in production on a single VPS, protected by HTTPS, built via CI/CD, with backups and basic monitoring.

## Feature List
- [ ] Docker + Docker Compose for app, postgres, redis, nginx (see [[Docker]], [[Docker Compose]])
- [ ] Nginx reverse proxy + TLS termination (see [[Nginx]], [[HTTPS]])
- [ ] Domain + DNS pointing at the VPS (see [[DNS]])
- [ ] GitHub Actions CI/CD pipeline: test → build → deploy (see [[GitHub Actions]], [[CI-CD]])
- [ ] PostgreSQL backups (see [[Backups]])
- [ ] Basic monitoring: health checks, logs (see [[Observability]])
- [ ] Deployment strategy with rollback (see [[Deployment Strategies]])

## Architecture
Single VPS, all services containerized.

```mermaid
flowchart TD
    User --> Nginx[Nginx :443 TLS]
    Nginx --> API[App container]
    Nginx --> WS[WebSocket]
    API --> PG[(Postgres)]
    API --> RD[(Redis)]
```

## Database Design
As in Project 5, now with automated backups.

## API Specification
Unchanged from Project 5.

## Milestones
- [ ] M1: Containerize all services with Compose
- [ ] M2: Nginx + HTTPS via certbot
- [ ] M3: CI/CD pipeline deploying to VPS
- [ ] M4: Backups + monitoring

## Implementation Tasks
- [ ] Write Dockerfiles + compose file
- [ ] Configure Nginx with TLS
- [ ] Set up GitHub Actions deploy workflow
- [ ] Schedule DB backups
- [ ] Add health-check endpoints + logging aggregation

## Testing Requirements
- [ ] Staging environment mirrors production
- [ ] Verify deployment rollback works

## Failure Scenarios
- [ ] Server reboot → services restart (systemd/restart policies)
- [ ] Disk full → alert
- [ ] DB corruption → restore from backup

## Security Requirements
- [ ] HTTPS only, secrets in env, non-root container user
- [ ] Firewall open only to 80/443/SSH

## Final Assessment
Demonstrate a deploy that requires zero manual steps, HTTPS enforced, backups restorable, and a rollback that works.

---
> [!info] Next
> [[Project 7 — Distributed Chat System]]
