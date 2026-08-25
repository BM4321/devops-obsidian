---
title: "Functional vs Non-Functional Requirements"
type: concept
stage: "Requirements Engineering"
difficulty: beginner
status: learning
prerequisites:
  - "[[Software Development Lifecycle]]"
related:
  - "[[Assumptions Constraints and Risks]]"
  - "[[Use Cases and User Flows]]"
tags:
  - concept
---

# Functional vs Non-Functional Requirements

## Definition
- **Functional requirements (FRs):** *what* the system does — behavior, features, outputs. "Users can send messages."
- **Non-functional requirements (NFRs):** *how well* it does it — quality attributes such as performance, availability, security, scalability, usability, maintainability. "Messages arrive within 500ms, 99.9% availability."

## Why It Exists
Functional requirements alone don't determine architecture; NFRs do. The same "send a message" feature is architected very differently if the NFR says 10 users/day vs 10M users/day. NFRs are where most architectural decisions actually come from.

## Mental Model
Functional = the menu of things the app can do. Non-functional = the quality bar each dish must meet. You can't choose the kitchen equipment (architecture) until you know whether you're a food cart or a five-star restaurant.

## How It Works
NFRs should be **SMART**: Specific, Measurable, Achievable, Relevant, Testable. A good NFR has a number and a measurement method.
- Performance: latency (p50/p95/p99), throughput (RPS).
- Scalability: "support 1M DAU with horizontal scaling."
- Reliability: availability %, RPO/RTO.
- Security: auth, encryption, compliance.
- Usability, maintainability, portability, cost.

## Example
| Type | Example |
|------|---------|
| Functional | "A user can upload a file up to 50MB in a chat." |
| Functional | "A user can send an encrypted message to one other user." |
| NFR | "Message send latency p95 < 2s on a normal connection." |
| NFR | "System availability ≥ 99.9% (downtime < 43 min/month)." |
| NFR | "Recover from a database failure in ≤ 15 minutes (RTO)." |

## Common Mistakes
- Writing NFRs without numbers ("fast", "scalable") — untestable.
- Confusing a design choice ("use WebSockets") with a requirement.
- Ignoring NFRs until architecture is already locked.
- Over-specifying requirements that constrain the design prematurely.

## When To Use
Every project. Write NFRs *first* where possible, because they drive architecture.

## Related Concepts
[[Assumptions Constraints and Risks]] · [[Capacity Estimation]] · [[SLO SLA SLI]]

## Quiz
<details>
<summary>Why is "fast" not a valid non-functional requirement?</summary>
It isn't measurable, so it can't be tested, verified, or used to choose architecture. You need a concrete target with a metric (e.g., p95 latency under X users).
</details>

## Senior Engineer Challenge
> [!challenge] Challenge
> You're told "build the chat app for up to 10M users." The engineering manager says "just scale it with Docker." What non-functional requirements must you pin down *before* choosing any technology? What questions would you ask to make the NFRs measurable?

## Further Reading
- [[ISO 25010]] quality model — why this reference: a structured taxonomy of quality attributes.
