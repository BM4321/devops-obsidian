---
title: "Assumptions Constraints and Risks"
type: concept
stage: "Requirements Engineering"
difficulty: beginner
status: learning
prerequisites:
  - "[[Functional vs Non-Functional Requirements]]"
related:
  - "[[Threat Modeling]]"
tags:
  - concept
---

# Assumptions, Constraints, and Risks

## Definition
- **Assumption:** something taken to be true without proof ("users connect from phones with push notifications available").
- **Constraint:** a hard limit you must design within (budget, legacy system, compliance, a fixed deadline).
- **Risk:** a possible future event that would harm the project ("a key vendor might deprecate an API").

## Why It Exists
Requirements never come complete. Surfacing assumptions and constraints early prevents building on false premises; naming risks lets you plan mitigations instead of being surprised.

## Mental Model
Assumptions are bets; constraints are walls; risks are storms on the horizon. The responsible engineer names the bets, accepts the walls, and stocks shelters for the storms.

## How It Works
- Write assumptions explicitly and revisit them as reality unfolds.
- Turn assumptions into risks when they're likely to be violated, and risks into action items when probability × impact is high.
- Constraints shape the option space before you even start — so the architecture must respect them by construction.

## Example
For the chat app:
- **Assumption:** "Mobile clients have intermittent connectivity; offline support is required."
- **Constraint:** "Budget allows a single VPS initially; we cannot run Kubernetes."
- **Risk:** "If Redis dies during a traffic spike, message delivery degrades" → mitigation: fall back to DB, alert on Redis latency.

## Common Mistakes
- Hiding constraints until after the design is finished.
- Treating assumptions as facts and discovering they're false mid-build.
- Ignoring risks because they're low-probability without weighing high impact.

## Related Concepts
[[Functional vs Non-Functional Requirements]] · [[Threat Modeling]] · [[Architecture Decision Records]]

## Quiz
<details>
<summary>Is "we have no budget for a second server" a requirement, assumption, or constraint?</summary>
Constraint — it's a hard limit on the design space, not a behavior of the product and not a guess.
</details>

## Senior Engineer Challenge
> [!challenge] Challenge
> You must deliver a chat MVP in 8 weeks on a single server, but the product team wants E2EE, offline sync, and multi-device support. Where do assumptions, constraints, and risks conflict? What would you push back on, and what would you accept?

## Further Reading
- [[Risk Register]] template — why: turns risks into tracked mitigation items.
