---
title: "Terraform Concepts"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: advanced
status: learning
prerequisites:
  - "[[Infrastructure as Code]]"
  - "[[Cloud Fundamentals]]"
  - "[[Git]]"
related:
  - "[[Infrastructure as Code]]"
  - "[[Autoscaling]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
tags:
  - concept
  - cloud
  - infrastructure
  - devops
  - iac
---

# Terraform Concepts

## Definition
**Terraform** is the leading **Infrastructure as Code** tool by HashiCorp. It uses a declarative language (**HCL**) to define infrastructure across many providers (AWS, GCP, Azure, DigitalOcean, etc.). Core concepts: **providers** (plugins that talk to a cloud API), **resources** (the things you create), **state** (the record of what exists), **plan/apply** (the safe change workflow), **drift** (reality diverging from code), and **modules** (reusable building blocks).

## Why It Exists
Terraform exists to make infrastructure **reproducible, reviewable, and safe** across any provider. It gives you a single workflow — `init`, `plan`, `apply` — that works the same on AWS, GCP, or DigitalOcean, so your team learns one tool instead of many consoles. Its **plan** step shows exactly what will change before anything happens, and its **state** lets it update or destroy resources cleanly. It's the standard way teams manage cloud infrastructure.

## Mental Model
Terraform is a **contractor who reads your blueprint and reconciles the building to match it**:

- **Provider** = the contractor's license to work with a specific builder (AWS, DigitalOcean).
- **Resource** = each thing in the blueprint (a VM, a database, a bucket).
- **State** = the contractor's ledger of what's already built.
- **Plan** = the contractor's estimate: "here's what I'll build, change, or tear down."
- **Apply** = doing the work.
- **Drift** = someone changed the building without telling the contractor; the next plan reveals the mismatch.

## How It Works
```mermaid
flowchart LR
    HCL[main.tf - desired state] --> Init[terraform init]
    Init -->|download providers| Plan[terraform plan]
    State[(state file)] --> Plan
    Plan -->|diff desired vs current| Apply[terraform apply]
    Apply -->|API calls| Cloud[Cloud provider]
    Cloud -->|records created| State
```
- **`init`** downloads the providers and sets up the working directory.
- **`plan`** reads the desired state (HCL) and the current state (state file), and computes the diff.
- **`apply`** executes the plan against the provider API and updates the state.
- **`destroy`** tears down everything in the state.

### Core concepts
| Concept | What it is | Example |
|---------|-----------|---------|
| **Provider** | Plugin to talk to a cloud API | `digitalocean/digitalocean`, `aws` |
| **Resource** | A thing you create/manage | `digitalocean_droplet` |
| **Data source** | Read existing infrastructure | `data "digitalocean_ssh_key"` |
| **Variable** | Input parameter | `var.do_token` |
| **Output** | Expose a value | the droplet's IP |
| **Module** | Reusable group of resources | a "web server" module |
| **State** | Record of what exists | `terraform.tfstate` |

## Example
Define a VPS, a managed database, and an object storage bucket, then create them:
```hcl
resource "digitalocean_droplet" "api" {
  name     = "chat-api"
  region   = "fra1"
  size     = "s-2vcpu-4gb"
  image    = "ubuntu-24-04"
}

resource "digitalocean_database_cluster" "chat" {
  name       = "chat-db"
  engine     = "pg"
  version    = "16"
  size       = "db-s-2vcpu-4gb"
  region     = "fra1"
  node_count = 2
}
```
```bash
terraform init
terraform plan
terraform apply
```

## Code Example
A module for a web server, reused across environments:
```hcl
# modules/web-server/main.tf
variable "name" {}
variable "size" { default = "s-2vcpu-4gb" }

resource "digitalocean_droplet" "this" {
  name   = var.name
  region = "fra1"
  size   = var.size
  image  = "ubuntu-24-04"
}

output "ip" { value = digitalocean_droplet.this.ipv4_address }
```
```hcl
# main.tf - use the module for staging and prod
module "staging" {
  source = "./modules/web-server"
  name   = "chat-api-staging"
  size   = "s-1vcpu-2gb"
}
module "prod" {
  source = "./modules/web-server"
  name   = "chat-api-prod"
}
```

## Architecture Example
```mermaid
flowchart TB
    subgraph Modules[Reusable modules]
        M1[web-server]
        M2[managed-db]
        M3[object-storage]
    end
    subgraph Env[Environment]
        M1 --> M2
        M1 --> M3
    end
    State[(Remote state - shared, locked)]
    Env --> State
```
Modules are reused across environments; **remote state** (stored in a shared backend, e.g. S3 + DynamoDB lock) lets a team collaborate safely.

## Tradeoffs
| Criterion | Terraform | Console / scripts |
|-----------|-----------|-------------------|
| Reproducibility | High | Low |
| Review/audit | Git history | None |
| Safety | Plan before apply | No preview |
| Multi-provider | One tool | Per-console |
| Learning curve | Medium | Low |
| State management | Must handle carefully | N/A |

## Common Mistakes
- **Storing state locally** → lost state = orphaned resources. Use remote state with locking.
- **Committing secrets** (API tokens) to config → use variables + a secrets manager.
- **Not using modules** → copy-pasted config drifts apart.
- **Ignoring drift** → reality diverges from code; run `plan` regularly.
- **Applying without reviewing the plan** → accidental destructive changes.
- **Not pinning provider versions** → unexpected upgrades break things.

## When To Use
- Any infrastructure you want **reproducible and reviewable**.
- **Multiple environments** that must match.
- **Teams** — infrastructure changes go through code review.
- **Disaster recovery** — recreate everything from code.

## When NOT To Use
- A **throwaway** experiment.
- When the **tooling overhead** exceeds the value (a single static server).
- When you need **interactive, exploratory** changes and don't care about reproducibility.

## Related Concepts
- [[Infrastructure as Code]] — the practice Terraform implements.
- [[Cloud Fundamentals]] — the resources Terraform manages.
- [[Autoscaling]] — defined as Terraform resources.
- [[Managed Databases]] / [[Object Storage]] — provisioned with Terraform.
- [[Git]] — version control for your Terraform code.

## Case Study
The chat app's entire cloud environment — the API's auto scaling group, the managed PostgreSQL, the object storage bucket, the load balancer — is defined in Terraform. The team uses **modules** for the web server and database, reused across staging and production. **Remote state** (shared, locked) lets the team collaborate without conflicts. A **CI pipeline** runs `terraform plan` on every PR and `terraform apply` on merge. When a region had an outage, they recreated the environment in another region in minutes. The lesson: Terraform turns infrastructure into a reviewable, reproducible, recoverable artifact.

## Quiz
<details>
<summary>1. What is the difference between `terraform plan` and `terraform apply`?</summary>
`plan` computes and shows the diff between the desired state (HCL) and the current state (state file) without changing anything — a safe preview. `apply` executes that plan against the provider API and updates the state. You review the plan, then apply.
</details>

<details>
<summary>2. What is drift, and how does Terraform detect it?</summary>
Drift is when the real infrastructure diverges from what your code (and state) says it should be — e.g. someone changed a resource in the console. Terraform detects it on the next `plan`/`apply` by comparing the desired state to the actual state reported by the provider, and shows the changes needed to converge.
</details>

<details>
<summary>3. Why should state be stored remotely and locked?</summary>
State records what Terraform owns. Storing it remotely (e.g. S3) means the team shares one source of truth and it survives local machine loss. Locking (e.g. DynamoDB) prevents two people from running `apply` at the same time and corrupting state or creating conflicting resources.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your Terraform state is stored locally on a laptop that was lost. You have no remote state. The cloud account still has all the resources running. Describe how you'd recover ownership of those resources without downtime or data loss, and how you'd prevent this from happening again.

<details>
<summary>Reference approach</summary>
First, **reconstruct the config** from your git history (the HCL should be versioned even if state wasn't). Then **import** each existing resource into state (`terraform import`) so Terraform knows it owns them and won't try to recreate or destroy them. Run `terraform plan` and carefully review — it should show no destructive changes once everything is imported; adopt-or-revert any diffs deliberately. **Validate in staging** first if possible. Then **fix the process**: move state to a **remote backend with locking** (e.g. S3 + DynamoDB), store the backend config in code, and add a CI pipeline that runs `plan` on PRs and `apply` on merge so state is never local again. The senior answer: import to reclaim ownership, verify with a clean plan, and move to remote state with locking to prevent recurrence.
</details>

---
> [!info] Next
> [[Testing Strategy]] · Back to [[Software Architecture Roadmap]]
