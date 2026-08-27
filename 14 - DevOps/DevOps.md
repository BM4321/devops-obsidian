---
title: "DevOps"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Backend Architecture]]"
  - "[[Linux Basics]]"
  - "[[Git]]"
related:
  - "[[Docker]]"
  - "[[Docker Compose]]"
  - "[[Nginx]]"
  - "[[CI-CD]]"
  - "[[GitHub Actions]]"
  - "[[Deployment Strategies]]"
  - "[[Backups]]"
  - "[[Disaster Recovery]]"
tags:
  - concept
  - devops
  - index
---

# DevOps

> [!abstract] One-line summary
> DevOps is a **culture and set of practices** that unifies development and operations so that software can be shipped **frequently, safely, and recoverably** — it is *not* a job title, a tool, or a team.

## Definition
**DevOps** (Development + Operations) is a philosophy and engineering practice that breaks down the wall between the people who *write* software and the people who *run* it. It combines:

- **Culture:** shared ownership, blameless postmortems, continuous feedback, small batches.
- **Practices:** continuous integration, continuous delivery/deployment, infrastructure as code, monitoring, automated testing, fast rollback.
- **Tools:** containers, CI/CD pipelines, config management, observability stacks — tools *enable* the practices but are not the point.

The goal is a **short, safe, repeatable path from a commit in a repo to a running, healthy service in production** — and a fast, reliable way back when something breaks.

## Why It Exists
Before DevOps, "ops" was a separate team that received a "handoff" of code and manually deployed it on a fixed release cadence (monthly, quarterly). This produced:

- **The "works on my machine" gap:** dev and prod environments diverged.
- **Slow, risky releases:** big-bang deploys, long freezes, fear of Friday deploys.
- **Blame culture:** dev blamed ops for "the environment," ops blamed dev for "the code."
- **No feedback loop:** developers never saw how their code behaved in production.

DevOps exists to make **deployment boring and reversible**. If shipping is routine and rollback is instant, teams ship more often, which means smaller diffs, faster feedback, and fewer surprises. It directly attacks the cost of change.

## Mental Model
**A factory assembly line with quality gates and a fire escape.** Code is the raw material; the pipeline is the conveyor belt; automated tests are the inspectors at each station; the deployment is the finished product rolling off the line. The "fire escape" is the rollback — you can always pull a bad product back off the shelf. DevOps is the discipline of making that line fast, instrumented, and safe to run continuously, and of making *everyone* responsible for the whole line, not just their station.

## How It Works
The core loop is the **deployment pipeline** — an automated, staged path from commit to production:

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C[Unit Tests]
    C --> D[Integration Tests]
    D --> E[Package / Image]
    E --> F[Staging Deploy]
    F --> G[Smoke Tests]
    G --> H[Production Deploy]
    H --> I[Monitor]
    I -->|issue| J[Rollback]
    I -->|healthy| A
```

Key mechanisms that make it work:

- **Version control is the source of truth.** Everything — code, config, infra definitions — lives in a repo.
- **Automation over documentation.** Runbooks become scripts; manual steps are eliminated because humans are slow and inconsistent.
- **Small, frequent releases.** Each release is a small diff, so a failure is easy to find and revert.
- **Everything is code.** Infrastructure, pipelines, and config are versioned and reviewed like application code.
- **Observability.** You can't ship fast if you can't tell whether the new version is healthy.
- **Blameless culture.** Failures are treated as system problems to fix, not people to punish — otherwise people hide problems.

## Example
A team's flow for a chat app feature:

1. Developer opens a PR. CI runs lint, unit tests, and builds a Docker image.
2. On merge to `main`, CI/CD builds the image, tags it with the commit SHA, and pushes it to a registry.
3. The pipeline deploys to staging, runs integration + smoke tests against a real Postgres.
4. A human approves promotion to production (or it's fully automated).
5. Production deploys behind a load balancer; the pipeline watches health checks.
6. If health checks fail, the pipeline automatically rolls back to the previous image.
7. A postmortem is written; the fix becomes a new PR.

## Code Example
A minimal pipeline definition (GitHub Actions) that embodies the loop:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest
      - run: docker build -t chat-api:${{ github.sha }} .
```

## Architecture Example
A typical small-team DevOps topology for the chat app:

```mermaid
flowchart TB
    subgraph Repo[GitHub Repo]
        code[Application Code]
        dockerfile[Dockerfile]
        compose[docker-compose.yml]
        workflows[.github/workflows]
    end
    Repo -->|push| CI[GitHub Actions]
    CI -->|build + test| Registry[Container Registry]
    CI -->|deploy| VPS[VPS / Server]
    subgraph Server[Production Server]
        Nginx[Nginx reverse proxy]
        App[App container]
        DB[(Postgres container)]
        Redis[(Redis container)]
    end
    Nginx --> App
    App --> DB
    App --> Redis
    Server -->|health + logs| Obs[Observability]
```

## Tradeoffs
- **Speed vs. safety:** faster pipelines mean less manual review; you trade human judgment for automation and need strong tests.
- **Automation cost:** building and maintaining pipelines, images, and infra-as-code is real engineering work up front.
- **Tool sprawl:** every new tool adds complexity; teams can drown in tooling instead of shipping.
- **Culture is hard:** the biggest cost is organizational — changing habits, ownership, and blame patterns, not buying tools.
- **Over-automation:** automating a process you don't understand just makes it fail faster and more consistently.

## Common Mistakes
- **Treating DevOps as a role or a team** ("we hired a DevOps engineer") instead of a shared practice — you get a bottleneck, not a culture.
- **Buying tools first, culture never.** Tools without shared ownership just automate the old broken process.
- **Skipping rollback.** Shipping fast without a tested rollback path is reckless, not agile.
- **No observability.** Deploying faster than you can observe is flying blind.
- **Manual steps in the pipeline.** Any step a human must remember is a step that will be forgotten.
- **Big-bang releases.** Releasing a month of changes at once makes every failure a mystery.

## When To Use
- Any software you run in production and expect to change over time.
- Teams of any size that want faster, safer releases.
- When you need to reproduce environments reliably (dev == prod).

## When NOT To Use
- A throwaway prototype or a single script you run locally — the overhead isn't worth it.
- A system with no production deployment or no users yet.
- When the team isn't ready to change its culture — tooling alone won't fix it.

## Related Concepts
- [[Docker]] — the packaging mechanism that makes environments reproducible.
- [[Docker Compose]] — orchestrating multiple containers locally.
- [[Nginx]] — the reverse proxy that fronts your containers.
- [[CI-CD]] — the pipeline that automates build/test/deploy.
- [[GitHub Actions]] — a concrete CI/CD implementation.
- [[Deployment Strategies]] — how you roll out changes safely.
- [[Backups]] and [[Disaster Recovery]] — the recovery half of "ship and recover."

## Case Study
The chat app is the through-line. Its DevOps story: a FastAPI backend, Postgres, and Redis are packaged as Docker images; `docker-compose.yml` runs the full stack locally so every developer has an identical environment; GitHub Actions runs tests on every PR and deploys to a VPS on merge; Nginx terminates TLS and proxies to the app; a blue/green deploy gives zero-downtime releases; nightly Postgres backups and a tested restore procedure cover the recovery story. Every DevOps concept in this stage maps to a concrete piece of that pipeline.

## Quiz
<details>
<summary>Answer</summary>
DevOps is a culture and set of practices that unify development and operations to ship software frequently, safely, and recoverably. It is not a role, a team, or a tool. The core loop is: commit → build → test → package → deploy → monitor → rollback, all automated and versioned.
</details>

<details>
<summary>Answer</summary>
The "works on my machine" gap is caused by dev and prod environments diverging. DevOps fixes it by making environments reproducible and identical — containers (Docker) package the app with its runtime, and infrastructure-as-code versions the environment itself, so dev and prod run the same thing.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your team ships a chat app but deploys manually once a month, and the last three releases each caused a production outage that took a day to diagnose. The team wants to "do DevOps" and asks you to pick a CI/CD tool. Before choosing a tool, define the *practices* and *culture* changes that will actually prevent the next outage, and sketch the minimal pipeline (build → test → deploy → rollback) that enforces them. Explain why buying a tool alone would not have fixed the problem.

<details>
<summary>Answer</summary>
The tool is the easy part; the practices are the fix. Required changes: (1) small, frequent releases so failures are small and findable; (2) automated tests as quality gates in CI; (3) a reproducible environment (containers) so dev == prod; (4) a tested, automated rollback so a bad release is a 2-minute revert, not a day-long firefight; (5) observability (health checks, logs, metrics) so you can tell healthy from broken; (6) blameless postmortems so the team actually reports and fixes root causes. The minimal pipeline: on merge, build image → run unit + integration tests → deploy to staging → smoke test → deploy to prod behind a load balancer → watch health checks → auto-rollback on failure. A tool without these practices just automates the same broken monthly process.
</details>

## Further Reading
- *The Phoenix Project* — the DevOps novel; the culture and flow.
- *Accelerate* (Forsgren, Humble, Kim) — the research evidence for DevOps practices.
- *Continuous Delivery* (Humble & Farley) — the engineering practices.

---
> [!info] Next
> [[Docker]] · Back to [[Software Architecture Roadmap]]
