---
title: "Containers"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
related:
  - "[[Docker]]"
  - "[[Docker Compose]]"
tags:
  - concept
---

# Containers

## Definition
A lightweight, isolated execution environment that packages an application with its dependencies (libraries, config, runtime) so it runs identically anywhere — sharing the host OS kernel.

## Why It Exists
"Works on my machine" is the classic problem. Containers bundle everything an app needs, decoupling it from the host, enabling reproducible builds and consistent environments from dev to production.

## Mental Model
A shipping container: standardized, self-contained, and portable. You pack the app and its dependencies into a box, ship it anywhere, and it loads the same way regardless of the destination dock.

## How It Works
- **Image:** a read-only template (app + deps) built from a Dockerfile.
- **Container:** a running instance of an image, isolated via Linux namespaces (process/network/filesystem) and cgroups (CPU/memory limits).
- Shares the host kernel — lighter than a VM (no separate OS).

## Containers vs VMs
| Aspect | Container | VM |
|--------|-----------|-----|
| Isolation | Process-level (shares kernel) | Full OS |
| Startup | Seconds | Minutes |
| Density | High | Lower |
| Security boundary | Weaker | Stronger |

## Common Mistakes
- Baking secrets into the image.
- Huge images (bad practice, slow pulls).
- Forgetting volumes, so data is lost on restart.

## When To Use
Reproducible deploys, microservice-ish setups, CI/CD. The basis of [[Docker]] and [[Kubernetes]].

## Related Concepts
[[Docker]] · [[Docker Compose]] · [[Kubernetes]] · [[CI-CD]]

## Quiz
<details>
<summary>Why is a container lighter than a VM?</summary>
A container shares the host OS kernel (isolating via namespaces/cgroups), so it needs no separate guest OS—making it faster to start, smaller, and denser per host than a VM, which runs its own full kernel.
</details>

---
> [!info] Next
> [[Docker]] · Back to [[Software Architecture Roadmap]]
