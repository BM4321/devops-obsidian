---
title: "Infrastructure as Code"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Cloud Fundamentals]]"
  - "[[VPS Concepts]]"
  - "[[Git]]"
related:
  - "[[Terraform Concepts]]"
  - "[[Autoscaling]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
tags:
  - concept
  - cloud
  - infrastructure
  - devops
---

# Infrastructure as Code

## Definition
**Infrastructure as Code (IaC)** is the practice of defining and managing your infrastructure (servers, networks, databases, load balancers) in **declarative, version-controlled files** instead of clicking through a console or running ad-hoc commands. The tool reads the desired state, compares it to the current state, and makes the changes to converge them. The canonical example is **Terraform** (see [[Terraform Concepts]]).

## Why It Exists
Manual infrastructure is **fragile, unrepeatable, and un-auditable**: a server configured by hand is a snowflake that no one can reproduce, and a console click can't be reviewed, versioned, or rolled back. IaC makes infrastructure **reproducible** (recreate from scratch), **reviewable** (code review like any other code), **auditable** (git history), and **safe** (plan before apply). It's what turns "the server that Bob set up" into "the environment defined in `main.tf`."

## Mental Model
Think of IaC as a **recipe vs. a chef's improvisation**:

- **Imperative** = a chef who says "do this, then that, then this" — a sequence of steps. If you run it twice, you might get different results.
- **Declarative** = a recipe that says "the dish should be this" — you describe the **desired end state**, and the tool figures out the steps to get there.

IaC is **declarative**: you write *what* you want (a VM with 4GB RAM, a database, a load balancer), and the tool computes *how* to make reality match. Running it twice converges to the same state — that's **idempotency**.

## How It Works
```mermaid
flowchart LR
    Code[Declarative config files] -->|desired state| Tool[IaC tool]
    State[(State file)] --> Tool
    Tool -->|plan: diff desired vs current| Plan[Plan]
    Plan -->|apply| Cloud[Cloud provider API]
    Cloud -->|current state| State
```
- **Desired state** lives in config files (e.g. `main.tf`).
- The tool reads the **current state** (from a state file and/or the provider).
- It computes a **plan** — the exact changes to converge.
- **Apply** executes the plan against the provider API.
- The **state file** records what was created, so the tool knows what to update or destroy.

### Declarative vs imperative
| Aspect | Declarative (IaC) | Imperative (scripts) |
|--------|-------------------|----------------------|
| Describes | Desired end state | Sequence of steps |
| Idempotent | Yes | Often not |
| Reproducible | Yes | Depends on order |
| Reviewable | Yes (diff) | Harder |
| Drift handling | Detects & fixes | Doesn't know |

## Example
Instead of clicking through a console to create a VPS, you write:
```hcl
resource "digitalocean_droplet" "api" {
  name     = "chat-api"
  region   = "fra1"
  size     = "s-2vcpu-4gb"
  image    = "ubuntu-24-04"
}
```
Then `terraform plan` shows what would be created, and `terraform apply` creates it. Delete the file and `terraform apply` destroys it. The whole environment is in git.

## Code Example
A minimal Terraform setup (see [[Terraform Concepts]] for depth):
```hcl
terraform {
  required_providers {
    digitalocean = { source = "digitalocean/digitalocean" }
  }
}

provider "digitalocean" {
  token = var.do_token
}

resource "digitalocean_droplet" "api" {
  name     = "chat-api"
  region   = "fra1"
  size     = "s-2vcpu-4gb"
  image    = "ubuntu-24-04"
}
```
```bash
terraform init      # download providers
terraform plan      # show the diff (desired vs current)
terraform apply     # make it so
terraform destroy   # tear it all down
```

## Architecture Example
```mermaid
flowchart TB
    subgraph Env[Environment: staging]
        V1[VPS] --> DB1[(Managed DB)]
        V1 --> OS1[(Object storage)]
    end
    subgraph Env2[Environment: production]
        V2[VPS] --> DB2[(Managed DB)]
        V2 --> OS2[(Object storage)]
    end
    Code[Same IaC code] --> Env
    Code --> Env2
```
The **same IaC code** defines staging and production — only the variables differ. This guarantees environments are identical, eliminating "works on staging, breaks in prod."

## Tradeoffs
| Criterion | Manual | IaC |
|-----------|--------|-----|
| Reproducibility | Low | High |
| Review/audit | None | Git history |
| Speed of change | Fast (but risky) | Slower (plan/apply) |
| Learning curve | Low | Medium |
| Safety | Low | High (plan, rollback) |
| Drift | Undetected | Detected & fixed |

## Common Mistakes
- **Not versioning the state file** (or storing it locally) → lost state = orphaned resources.
- **Clicking the console to "fix" something** → drift between code and reality.
- **Not using environments** (staging vs prod) → surprises in production.
- **Storing secrets in config** → use variables + a secrets manager.
- **Treating IaC as imperative scripts** → non-idempotent, unrepeatable.
- **No plan review** → applying changes without understanding the diff.

## When To Use
- Any infrastructure you want to be **reproducible, reviewable, and auditable**.
- **Multiple environments** (staging, prod) that must match.
- **Teams** — so infrastructure changes go through code review.
- **Disaster recovery** — recreate the environment from scratch.

## When NOT To Use
- A **throwaway** experiment you'll delete in an hour.
- When the **tooling overhead** exceeds the value (a single static server you never change).
- When you need **interactive, exploratory** changes and don't care about reproducibility.

## Related Concepts
- [[Terraform Concepts]] — the leading IaC tool.
- [[Cloud Fundamentals]] — the resources IaC manages.
- [[Autoscaling]] — defined as code.
- [[Managed Databases]] / [[Object Storage]] — resources you provision with IaC.
- [[Git]] — version control for your infrastructure.

## Case Study
The chat app's infrastructure used to be a hand-configured VPS — a "snowflake" no one could reproduce. The team adopted **Terraform**: the VPS, managed database, object storage bucket, and load balancer are all defined in code, versioned in git, and reviewed like any PR. Staging and production use the same code with different variables. When a server was lost, they recreated the entire environment in minutes with `terraform apply`. The lesson: infrastructure as code turns "the server Bob set up" into a reproducible, auditable, reviewable artifact.

## Quiz
<details>
<summary>1. What does "declarative" mean in IaC, and why does it make infrastructure idempotent?</summary>
Declarative means you describe the desired end state, not the steps to get there. The tool computes the steps and converges reality to the desired state. Because it compares desired vs current, running it twice yields the same result — idempotent — unlike imperative scripts that may behave differently on repeat runs.
</details>

<details>
<summary>2. Why is the state file important, and what happens if you lose it?</summary>
The state file records what resources the tool created, so it knows what to update or destroy. If you lose it, the tool no longer knows what it owns — you can't cleanly destroy or update resources, and you risk orphaned resources and drift.
</details>

<details>
<summary>3. How does IaC help with multiple environments?</summary>
The same IaC code defines staging and production with different variables, guaranteeing the environments are identical. This eliminates "works on staging, breaks in prod" and makes changes reviewable and reproducible across environments.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your team has been "fixing" production by clicking in the cloud console, and now the Terraform state is out of sync with reality — `terraform plan` wants to destroy a database that's in use. Walk through how you'd safely reconcile the drift without downtime or data loss.

<details>
<summary>Reference approach</summary>
First, **stop the bleeding**: prevent further console changes and put the environment in a known state. **Import** the drifted resources into state (`terraform import`) so the tool knows they exist and won't try to recreate/destroy them. **Diff carefully**: run `terraform plan` and review each change; for the database, ensure the plan shows no destructive change once imported. **Adopt the code to reality** where the console change was intentional (update the config to match), and **revert** where it wasn't. **Test in staging first** — reproduce the same drift and reconcile there. Then **enforce the rule**: no console changes; all changes via IaC with plan review. The senior answer: import to reconcile state, adopt-or-revert each diff deliberately, validate in staging, and fix the process so drift can't recur.
</details>

---
> [!info] Next
> [[Terraform Concepts]] · Back to [[Software Architecture Roadmap]]
