---
title: "Production Readiness Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Production Readiness Checklist

> [!tip] When to use
> Before shipping to production. See [[DevOps]] and [[Observability & Reliability]].

## Reliability
- [ ] Health checks exposed and used — see [[Health Checks]]
- [ ] Graceful degradation designed — see [[Graceful Degradation]]
- [ ] Retries + idempotency for critical ops
- [ ] Backups configured and restorable — see [[Backups]]
- [ ] DR plan exists (RPO/RTO) — see [[Disaster Recovery]]

## Observability
- [ ] Structured logging — see [[Logging]]
- [ ] Metrics + dashboards — see [[Metrics]]
- [ ] Alerts defined, not noisy — see [[Alerts]]
- [ ] SLOs defined — see [[SLO SLA SLI]]

## Security
- [ ] Security review passed — see [[Security Review Checklist]]
- [ ] HTTPS enforced
- [ ] Secrets managed safely

## Operations
- [ ] CI/CD pipeline — see [[CI-CD]]
- [ ] Rollback path tested — see [[Deployment Strategies]]
- [ ] Environment config via env vars — see [[Configuration Management]]
- [ ] Runbooks / on-call documented — see [[Incident Management]]

## Performance
- [ ] Load tested — see [[Load Testing]]
- [ ] No known bottleneck left unaddressed

---
> [!info] Related
> [[Deployment Checklist]] · [[Checklists Index]]
