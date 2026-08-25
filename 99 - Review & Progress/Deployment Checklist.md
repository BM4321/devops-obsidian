---
title: "Deployment Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Deployment Checklist

> [!tip] When to use
> Before and during each deploy. See [[Deployment Strategies]].

## Before Deploy
- [ ] Tests pass in CI — see [[CI-CD]]
- [ ] Security review passed
- [ ] Migrations are additive / reversible — see [[Migrations]]
- [ ] Config/secrets set correctly for environment
- [ ] Rollback plan ready

## During Deploy
- [ ] Deployment strategy chosen (blue/green, canary, rolling)
- [ ] Health checks verified after deploy
- [ ] Downtime (if any) within SLO
- [ ] Monitoring confirms the new version is healthy

## After Deploy
- [ ] Logs and metrics checked
- [ ] No elevated error rate
- [ ] Backup verified post-change
- [ ] Release noted/communicated

## Rollback Trigger
- [ ] Error rate spike
- [ ] Failed health check
- [ ] SLO breach

---
> [!info] Related
> [[Deployment Strategies]] · [[Production Readiness Checklist]] · [[Checklists Index]]
