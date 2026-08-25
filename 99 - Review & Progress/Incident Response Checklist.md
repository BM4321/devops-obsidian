---
title: "Incident Response Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Incident Response Checklist

> [!tip] When to use
> During an active incident. See [[Incident Management]]. Goal: mitigate first, then learn.

## Detect & Triage
- [ ] Confirm the incident and severity
- [ ] Stop the bleeding — isolate if needed
- [ ] Notify the right people / on-call
- [ ] Open a timeline log (what, when, who)

## Mitigate
- [ ] Prefer mitigation (rollback, scale, failover) over debugging live
- [ ] Apply graceful degradation if possible — see [[Graceful Degradation]]
- [ ] Stabilize service within SLO

## Investigate
- [ ] Check logs, metrics, traces for the window
- [ ] Identify root cause (hypothesis → evidence) — see [[Debugging]]
- [ ] Confirm mitigation actually resolved it

## Learn (blameless postmortem)
- [ ] Write blameless postmortem
- [ ] Document timeline + root cause + impact
- [ ] List action items to prevent recurrence
- [ ] Update runbooks / monitoring

---
> [!info] Related
> [[Incident Management]] · [[Alerts]] · [[Checklists Index]]
