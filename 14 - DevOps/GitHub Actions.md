---
title: "GitHub Actions"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Git]]"
  - "[[CI-CD]]"
  - "[[Docker]]"
related:
  - "[[CI-CD]]"
  - "[[Docker]]"
  - "[[Deployment Strategies]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - ci-cd
---

# GitHub Actions

> [!abstract] One-line summary
> GitHub Actions is a CI/CD platform built into GitHub where **workflows** (YAML files) define **jobs** made of **steps** that run on **events** — letting you build, test, and deploy from the same place your code lives.

## Definition
**GitHub Actions** is GitHub's built-in automation/CI/CD platform. You define **workflows** in YAML files under `.github/workflows/`. A workflow is triggered by an **event** (push, PR, schedule, manual) and runs one or more **jobs** (on runners), each made of **steps** (commands or actions). It provides:

- **Events:** triggers that start a workflow.
- **Jobs:** units of work that run on a runner (a VM/container).
- **Steps:** individual commands or reusable actions within a job.
- **Actions:** reusable, shareable units (checkout, setup-python, docker, etc.).
- **Secrets & environments:** secure storage for credentials and per-environment config.
- **Caching & artifacts:** speed up builds and pass files between jobs.
- **Matrix builds:** run the same job across multiple OS/version combinations.

## Why It Exists
CI/CD needs a place to run, and GitHub Actions puts it **where the code already lives** — no separate CI server to provision, no external service to wire up. Benefits:

- **Zero infrastructure to manage:** GitHub hosts the runners.
- **Native integration:** PRs, branches, and events are first-class.
- **YAML in the repo:** pipelines are versioned and reviewed like code.
- **Reusable actions:** a huge ecosystem of prebuilt steps.
- **Secrets management:** encrypted secrets scoped to repos/environments.
- **Matrix builds:** test across OSes and versions easily.

## Mental Model
**A factory floor with a control board.** The control board (workflow YAML) says: "When a new order arrives (event), run these production lines (jobs). Each line has stations (steps)." Some stations are standard machines you rent (actions), some are custom. The board also has a locked cabinet for keys (secrets) and a schedule for which lines run when. You write the board once, and the factory runs it automatically every time the trigger fires.

## How It Works

### Anatomy of a workflow
```mermaid
flowchart TB
    Event[Event: push / PR / schedule] --> WF[Workflow]
    WF --> J1[Job 1: test]
    WF --> J2[Job 2: build]
    J1 --> S1[Step: checkout]
    J1 --> S2[Step: setup-python]
    J1 --> S3[Step: run pytest]
    J2 --> S4[Step: docker build]
    J2 --> S5[Step: docker push]
```

- **Workflow:** one YAML file, one automation.
- **Event:** what triggers it (`on:`).
- **Job:** runs on a runner; jobs run in parallel by default, or sequentially via `needs:`.
- **Step:** a command or action; steps in a job share the same runner/filesystem.
- **Action:** a reusable step (`uses:`).

### Key YAML elements
```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:   # manual trigger

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest
```

## Example
A full CI/CD workflow for the chat app:

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:

env:
  IMAGE: registry.example.com/chat-api

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt
      - run: pytest

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t $IMAGE:${{ github.sha }} .
      - run: docker push $IMAGE:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            docker pull $IMAGE:${{ github.sha }}
            docker compose up -d
```

## Code Example
Matrix build — test across multiple Python versions:

```yaml
name: Matrix Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -r requirements.txt
      - run: pytest
```

Caching dependencies to speed up builds:

```yaml
steps:
  - uses: actions/setup-python@v5
    with:
      python-version: "3.12"
      cache: pip
  - run: pip install -r requirements.txt
```

## Architecture Example
The chat app's CI/CD with environments and secrets:

```mermaid
flowchart TB
    PR[Pull Request] -->|on: pull_request| Test[Job: test]
    Main[push to main] -->|on: push| Test
    Test -->|needs| Build[Job: build + push image]
    Build -->|needs| Deploy[Job: deploy]
    Deploy -->|environment: production| Prod[Production VPS]
    Secrets[Repo secrets: HOST, USER, SSH_KEY] --> Deploy
    Reg[(Container Registry)]
    Build --> Reg
    Deploy -->|docker pull| Reg
```

## Tradeoffs
- **Vendor lock-in:** workflows are GitHub-specific; migrating to GitLab CI or Jenkins means rewriting.
- **Runner limits/cost:** hosted runners have quotas; heavy builds may cost money or need self-hosted runners.
- **YAML complexity:** complex pipelines get hard to read and debug.
- **Secrets management:** secrets are encrypted but you must scope them carefully (repo vs environment).
- **Debugging:** failures can be opaque; you often iterate by pushing commits.

## Common Mistakes
- **Putting secrets in the YAML** instead of GitHub Secrets — they're exposed in the repo.
- **Not scoping secrets to environments** — production secrets visible to all jobs.
- **Running everything in one giant job** — no parallelism, no `needs:` dependency graph.
- **No caching** — reinstalling dependencies every run makes pipelines slow.
- **Using `latest` image tags** — non-reproducible; tag with the commit SHA.
- **Ignoring `if:` conditions** — running deploy jobs on every PR.
- **Not pinning action versions** — `@v4` vs `@main`; unpinned actions can change behavior.

## When To Use
- Any GitHub-hosted project that wants CI/CD without managing a CI server.
- Building, testing, and deploying from the same platform as your code.
- Teams that want matrix builds, caching, and a rich action ecosystem.

## When NOT To Use
- When you're not on GitHub (use the platform's native CI).
- When you need very heavy, long-running builds that exceed hosted runner limits (consider self-hosted runners or a dedicated CI).
- When you need complex, stateful pipelines better served by a dedicated CI tool.

## Related Concepts
- [[CI-CD]] — the practices GitHub Actions implements.
- [[Docker]] — the artifact it builds and deploys.
- [[Deployment Strategies]] — how the deploy job rolls out changes.
- [[DevOps]] — the culture it operationalizes.

## Case Study
The chat app uses GitHub Actions for its entire CI/CD. On every PR, a `test` job runs lint and unit tests. On merge to `main`, a `build` job (which `needs: test`) builds the `chat-api` Docker image tagged with the commit SHA and pushes it to a registry. A `deploy` job (which `needs: build`, scoped to the `production` environment) SSHes into the VPS using repo secrets, pulls the image, and runs `docker compose up -d`. A matrix job tests the app across Python 3.11–3.13, and pip caching keeps the pipeline fast. Because the image is tagged with the SHA, every deploy is reproducible and rollback is a matter of redeploying a previous SHA.

## Explain It Yourself
> Without looking at the note, explain: "What are workflows, jobs, steps, and events in GitHub Actions, and how do jobs depend on each other?" Then explain how secrets are stored and why environment-scoped secrets matter.

## Common Wrong Mental Models
- **Wrong:** "All jobs run in sequence."
  **Correct:** Jobs run in **parallel by default**; you control ordering with `needs:`. Steps within a job run sequentially on the same runner.
- **Wrong:** "Secrets go in the YAML file."
  **Correct:** Secrets live in GitHub's encrypted Secrets store and are referenced as `${{ secrets.NAME }}`. They're never written into the YAML.
- **Wrong:** "A workflow is a single job."
  **Correct:** A workflow is a YAML file triggered by an event; it contains jobs (which can depend on each other), each with steps (commands or reusable actions).
- **Wrong:** "CI and CD must be in one workflow."
  **Correct:** You can split them — a `test` workflow on PR, a `build`+`deploy` workflow on merge. Use environments to gate production deploys.

## Scenarios

### Scenario 1: "The deploy runs before tests pass"
**Situation:** Deploy happens even when tests fail.

**Reasoning:** The deploy job doesn't depend on the test job.

**What you'd do:** Add `needs: test` to the build/deploy job so it only runs after tests pass. See the Case Study above.

### Scenario 2: "Production credentials are exposed to test jobs"
**Situation:** A test job can read production secrets.

**Reasoning:** Secrets are repo-level, not environment-scoped.

**What you'd do:** Use **environment-scoped secrets** so production credentials are only available to jobs targeting the `production` environment.

### Scenario 3: "Every deploy is a different build"
**Situation:** Deploys aren't reproducible.

**Reasoning:** The image isn't tagged with a unique identifier.

**What you'd do:** Tag the image with the commit SHA so every deploy is reproducible and rollback is redeploying a previous SHA.

## Progressive Exercises
1. **Beginner:** Write a workflow that runs lint + unit tests on every PR.
2. **Intermediate:** Add a build job with `needs: test` that tags the image with the commit SHA.
3. **Advanced:** Add a deploy job scoped to the `production` environment using environment-scoped secrets.
4. **Engineering:** Design the GitHub Actions CI/CD for a chat app: test on PR, build+deploy on merge, environments, and rollback.

## Reasoning Quiz
<details>
<summary>1. What are workflows, jobs, steps, and events?</summary>
A workflow is a YAML file triggered by an event. It contains jobs, which run on runners and can depend on each other via `needs:`. Each job has steps — commands or reusable actions. Events (push, PR, schedule) start the workflow; jobs run in parallel by default.
</details>

<details>
<summary>2. How are secrets stored, and why environment-scoped?</summary>
In GitHub's encrypted Secrets store, referenced as `${{ secrets.NAME }}`, never in the YAML. Environment-scoped secrets are only available to jobs targeting that environment, so production credentials aren't exposed to test jobs.
</details>

<details>
<summary>3. Why tag the image with the commit SHA?</summary>
So every deploy is reproducible and traceable to a commit, and rollback is redeploying a previous SHA.
</details>

<details>
<summary>4. Why do jobs run in parallel by default, and how do you order them?</summary>
Jobs are independent by default for speed; use `needs:` to create dependencies (e.g., deploy needs test). Steps within a job run sequentially on the same runner.
</details>

## Quiz
<details>
<summary>Answer</summary>
A workflow is a YAML file triggered by an event. It contains jobs, which run on runners and can depend on each other via `needs:`. Each job contains steps — commands or reusable actions. Events (push, PR, schedule) start the workflow; jobs run in parallel by default; steps within a job share the same runner.
</details>

<details>
<summary>Answer</summary>
Secrets are stored in GitHub's encrypted Secrets store (repo-level or environment-scoped) and referenced as `${{ secrets.NAME }}`. They're never written into the YAML. Environment-scoped secrets are only available to jobs that target that environment, so production credentials aren't exposed to test jobs. This keeps credentials out of the repo and limits their blast radius.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's GitHub Actions pipeline has three problems: (1) the deploy job runs on every PR, not just merges to `main`; (2) the production SSH key is stored as a repo secret, so any PR-triggered job could read it; (3) every run reinstalls all dependencies, making the pipeline slow. Redesign the workflow to fix all three, and explain how you'd make the deploy job safe and reproducible.

<details>
<summary>Answer</summary>
(1) Guard the deploy job with `if: github.ref == 'refs/heads/main'` and make it `needs: build`, so it only runs on merges to main, not PRs. (2) Move the SSH key and host to an **environment-scoped secret** (`environment: production`) and set the deploy job's `environment: production`, so only that job can access production credentials — PR-triggered jobs can't read them. (3) Add dependency caching (e.g., `actions/setup-python` with `cache: pip`, or a pip cache action) so installs are reused across runs. For reproducibility, tag the image with the commit SHA, deploy that exact SHA, and make rollback a redeploy of a previous SHA. This keeps credentials scoped, prevents accidental deploys, and makes the pipeline fast and deterministic.
</details>

## Further Reading
- GitHub Actions official docs — *Workflow syntax* and *Security hardening*.
- GitHub docs — *Encrypted secrets* and *Environments*.
- GitHub Actions Marketplace — reusable actions.

---
> [!info] Next
> [[Deployment Strategies]] · Back to [[Software Architecture Roadmap]]
