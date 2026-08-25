---
title: "Architecture Review Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Architecture Review Checklist

> [!tip] How to use
> Run this against every architecture design (every project, every challenge, the capstone). It encodes the curriculum's teaching principles into a reviewable form.

## Requirements & Assumptions
- [ ] Functional requirements captured
- [ ] Non-functional requirements have concrete numbers (latency, availability, scale)
- [ ] Assumptions stated explicitly
- [ ] Constraints identified

## Estimates
- [ ] Traffic/QPS estimated
- [ ] Storage estimated
- [ ] Bandwidth estimated
- [ ] Cache size estimated

## Design
- [ ] The single bottleneck is named
- [ ] Components are justified (each earns its complexity — see [[Progressive Architecture]])
- [ ] Data model is normalized and indexed
- [ ] Communication is consistent (sync vs async where appropriate)
- [ ] The design avoids premature distribution (monolith first unless justified)

## Failure Handling
- [ ] Each component's failure mode is described
- [ ] Graceful degradation is designed (see [[Graceful Degradation]])
- [ ] Retries + idempotency are in place for critical operations
- [ ] Backups + DR plan exist (RPO/RTO)

## Scalability
- [ ] Where the system scales next is identified
- [ ] Statelessness where needed for horizontal scaling
- [ ] Hotspots / single points of failure identified

## Security
- [ ] AuthN/AuthZ enforced at every boundary
- [ ] Secrets not in code
- [ ] Input validation at the edge
- [ ] TLS in transit, encryption at rest where needed

## Observability
- [ ] Logs, metrics, and health checks present
- [ ] Alerts defined; SLO/SLI chosen

## Tradeoffs
- [ ] Every key choice has a documented alternative + reasoning (ADRs)
- [ ] Cost/complexity/ops tradeoffs acknowledged honestly

## Review Decision
- [ ] Approve
- [ ] Approve with changes (list them)
- [ ] Revise

---
> [!info] Related
> [[Architecture Decision Records]] · [[Architecture Principles]] · [[Checklists Index]]
