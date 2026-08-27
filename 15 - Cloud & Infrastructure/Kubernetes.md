---
title: "Kubernetes"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: advanced
status: learning
prerequisites:
  - "[[Docker]]"
  - "[[Docker Compose]]"
related:
  - "[[Docker Compose]]"
  - "[[Autoscaling]]"
tags:
  - concept
---

# Kubernetes (k8s)

## Definition
A container orchestration platform that automates deploying, scaling, networking, and operating containers across a cluster of machines.

## Why It Exists
When you have many containers, many machines, and need self-healing, rolling updates, and autoscaling, doing it by hand (or with Compose) breaks down. Kubernetes provides a control plane that decides where containers run and keeps them running.

## Mental Model
Docker Compose is one server's choreographer; Kubernetes is a datacenter's operating system. It abstracts the cluster as a pool of resources and moves your workload around to meet the declared desired state.

## How It Works (core objects)
- **Pod:** one or more containers (the smallest unit).
- **Deployment:** declares desired replica count; k8s reconciles reality to it.
- **Service:** stable network endpoint/load balancing to a set of pods.
- **ConfigMap/Secret:** config and secrets injection.
- **Ingress:** external HTTP routing.

```mermaid
flowchart LR
    User --> Ingress
    Ingress --> SVC[Service]
    SVC --> P1[Pod]
    SVC --> P2[Pod]
    P1 --> node1[Node]
    P2 --> node2[Node]
```

## Tradeoffs
| Aspect | Docker Compose | Kubernetes |
|--------|----------------|-----------|
| Scale | Single host | Multi-node cluster |
| Ops burden | Low | High (control plane) |
| Learning curve | Low | High |
| Fits | Dev/small prod | Large, many services |
| When | Most apps | Large platforms |

## When To Use
Large systems needing autoscaling, self-healing, multi-host networking, rolling updates at scale.

## When NOT To Use
- Most single-server or small apps — [[Docker Compose]] is far simpler and cheaper to run.

## Common Mistakes
- Adopting k8s before the complexity is justified (see [[When Complexity Is Justified]], [[Progressive Architecture]]).
- Running k8s as a box-ticking exercise without the operational skill.
- Not understanding containers first.

## Related Concepts
[[Docker]] · [[Docker Compose]] · [[Autoscaling]] · [[Progressive Architecture]]

## Quiz
<details>
<summary>Why is Kubernetes not a prerequisite in this curriculum's cloud stage?</summary>
Because most applications start on a single VPS or a small cluster where Docker Compose suffices. k8s is an advanced tool whose operational complexity only pays off at real scale, so it's taught later, optionally.
</details>

---
> [!info] Next
> [[Terraform Concepts]] · Back to [[Software Architecture Roadmap]]
