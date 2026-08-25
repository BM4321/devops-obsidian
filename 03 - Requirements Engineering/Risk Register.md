---
title: "Risk Register"
type: concept
stage: "Requirements Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Assumptions Constraints and Risks]]"
related:
  - "[[Threat Modeling]]"
tags:
  - concept
---

# Risk Register

## Definition
A living document that records identified project risks, their likelihood, impact, and mitigation plan, so they can be tracked and acted upon rather than forgotten.

## Why It Exists
Risk that isn't recorded is risk that gets rediscovered mid-incident. A risk register turns "this might go wrong" from an intuition into a tracked item with an owner and a mitigation, reviewed over time.

## Mental Model
A storm tracker: you don't stop the storm, but you log it, rate its severity, and prepare shelters. The register is the shared map of all storms on the horizon.

## How It Works
For each risk, record:
- **Risk** (what could go wrong)
- **Likelihood** (low/med/high or probability)
- **Impact** (low/med/high)
- **Priority** = likelihood × impact
- **Mitigation** (what to do to reduce likelihood/impact)
- **Owner** and **Status**

Prioritize by Priority; act on high items, watch medium, accept low.

## Example
| Risk | Likelihood | Impact | Priority | Mitigation |
|------|-----------|--------|----------|-----------|
| Redis goes down during spike | Medium | High | High | Graceful degradation, alerts (see [[Graceful Degradation]]) |
| DB schema change breaks old clients | Low | High | Med | Versioned API + backward-compatible migrations |

## Common Mistakes
- Writing risks but never reviewing them.
- Listing risks without mitigations (no action plan).
- Only tracking "interesting" risks, not the likely-impactful ones.

## When To Use
Every project from requirements onward. Keep it small — a handful of real risks beat a hundred aspirational ones.

## Related Concepts
[[Assumptions Constraints and Risks]] · [[Threat Modeling]] · [[Incident Management]]

## Quiz
<details>
<summary>What makes a risk item actionable rather than decorative?</summary>
A concrete mitigation with an owner and status. Without a mitigation, a "risk" is just anxiety; without tracking, it's forgotten.
</details>
