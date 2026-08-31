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

## Explain It Yourself
> Without looking at the note, explain: "What is a container, and why is it lighter than a VM?" Then explain what namespaces and cgroups do.

## Common Wrong Mental Models
- **Wrong:** "A container is a lightweight VM."
  **Correct:** A container is a **process** with isolated namespaces/cgroups, sharing the host kernel. A VM runs its own full guest OS. Containers are lighter but less isolated.
- **Wrong:** "Containers provide strong isolation like VMs."
  **Correct:** Containers share the host kernel, so isolation is weaker than VMs. A kernel exploit in a container can affect the host. VMs are the stronger isolation boundary.
- **Wrong:** "A container has its own operating system."
  **Correct:** It shares the host kernel; it only has its own userspace (binaries, libs). That's why it's small and fast to start.
- **Wrong:** "Containers and VMs are interchangeable."
  **Correct:** They solve different problems. Containers: fast, dense, process-level. VMs: strong isolation, full OS. Many systems use both.

## Scenarios

### Scenario 1: "I need strong isolation between tenants"
**Situation:** Untrusted workloads must be isolated.

**Reasoning:** Containers share the host kernel — weaker isolation than VMs.

**What you'd do:** Use VMs (or a sandboxing layer) for untrusted workloads; containers for your own trusted services.

### Scenario 2: "I need to run many services on one host"
**Situation:** Dense, fast deployment.

**Reasoning:** Containers share the kernel, so they're small and start fast.

**What you'd do:** Use containers for density and speed; orchestrate with Compose/Kubernetes.

### Scenario 3: "A containerized app behaves differently in prod"
**Situation:** Works locally, fails in prod.

**Reasoning:** Environment differences (image, config, network).

**What you'd do:** Use the **same image** in CI and prod, and manage config via env/secrets. See [[Docker]].

## Progressive Exercises
1. **Beginner:** Run a container and observe it's a process (ps, namespaces).
2. **Intermediate:** Inspect a container's namespaces and cgroups.
3. **Advanced:** Compare container vs VM isolation for a given workload.
4. **Engineering:** Decide when to use containers vs VMs for a multi-tenant service.

## Reasoning Quiz
<details>
<summary>1. Why is a container lighter than a VM?</summary>
A container shares the host OS kernel (isolating via namespaces/cgroups), so it needs no separate guest OS — faster to start, smaller, and denser per host than a VM, which runs its own full kernel.
</details>

<details>
<summary>2. What do namespaces and cgroups do?</summary>
Namespaces isolate a process's view (PID, network, filesystem, etc.); cgroups limit its resource usage (CPU, memory). Together they make a container a constrained, isolated process.
</details>

<details>
<summary>3. Why is container isolation weaker than VM isolation?</summary>
Containers share the host kernel, so a kernel exploit can affect the host. VMs run their own kernel, providing a stronger isolation boundary.
</details>

<details>
<summary>4. When would you choose a VM over a container?</summary>
When you need strong isolation (untrusted workloads, multi-tenant security) or a full OS environment. Containers are for fast, dense, process-level deployment of your own services.
</details>

## Explain It Yourself
> Without looking at the note, explain: "What is a container, and why is it lighter than a VM?" Then explain what namespaces and cgroups do.

## Common Wrong Mental Models
- **Wrong:** "A container is a lightweight VM."
  **Correct:** A container is a **process** with isolated namespaces/cgroups, sharing the host kernel. A VM runs its own full guest OS. Containers start in seconds and are denser per host; VMs are heavier but more isolated.
- **Wrong:** "Containers provide strong isolation like VMs."
  **Correct:** Containers share the host kernel, so isolation is weaker than a VM. A kernel exploit in a container can affect the host. VMs provide stronger isolation at higher cost.
- **Wrong:** "A container has its own operating system."
  **Correct:** A container shares the host kernel; it packages the app + its dependencies (libraries, binaries), not a full OS. That's why it's small and fast to start.
- **Wrong:** "Containers and VMs are mutually exclusive."
  **Correct:** They're complementary — containers often run *inside* VMs (e.g., in the cloud) for a balance of isolation and density.

## Scenarios

### Scenario 1: "A containerized app behaves differently in production"
**Situation:** Works locally, fails on the server.

**Reasoning:** Environment differences — missing deps, different base image, or the container isn't truly self-contained.

**What you'd do:** Ensure the image packages all dependencies; use the same image in CI and prod (byte-for-byte). See [[Docker]].

### Scenario 2: "I need stronger isolation between tenants"
**Situation:** Multi-tenant workloads need hard isolation.

**Reasoning:** Containers share the kernel; a kernel exploit could cross container boundaries.

**What you'd do:** Use VMs (or a sandboxing layer) for hard isolation, or containers inside VMs. Containers alone may not be enough for hostile tenants.

### Scenario 3: "Containers are using too much host memory"
**Situation:** One container starves others.

**Reasoning:** No resource limits (cgroups).

**What you'd do:** Set memory/CPU limits via cgroups (e.g., Docker `--memory`/`--cpus`) so one container can't starve the host.

## Progressive Exercises
1. **Beginner:** Run a container and observe it's a process on the host (`ps`).
2. **Intermediate:** Set memory/CPU limits and observe cgroup enforcement.
3. **Advanced:** Compare container vs VM isolation and resource overhead.
4. **Engineering:** Design the container strategy for a chat app: what's containerized, resource limits, and when VMs are needed.

## Reasoning Quiz
<details>
<summary>1. Why is a container lighter than a VM?</summary>
A container shares the host OS kernel (isolating via namespaces/cgroups), so it needs no separate guest OS — faster to start, smaller, denser per host. A VM runs its own full kernel.
</details>

<details>
<summary>2. What do namespaces and cgroups do?</summary>
Namespaces isolate a container's view (processes, network, filesystem, PID); cgroups limit and account for its resource usage (CPU, memory). Together they make a container a constrained, isolated process.
</details>

<details>
<summary>3. Why is container isolation weaker than a VM?</summary>
Containers share the host kernel, so a kernel exploit can affect the host. VMs run their own kernel, providing stronger isolation at higher cost.
</details>

<details>
<summary>4. Why do containers often run inside VMs?</summary>
To balance isolation and density — VMs provide hard isolation between tenants, and containers provide efficient packaging/startup within each VM.
</details>

## Quiz
<details>
<summary>Why is a container lighter than a VM?</summary>
A container shares the host OS kernel (isolating via namespaces/cgroups), so it needs no separate guest OS—making it faster to start, smaller, and denser per host than a VM, which runs its own full kernel.
</details>

---
> [!info] Next
> [[Docker]] · Back to [[Software Architecture Roadmap]]
