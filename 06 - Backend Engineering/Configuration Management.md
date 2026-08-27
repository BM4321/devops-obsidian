---
title: "Configuration Management"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Backend Architecture]]"
related:
  - "[[Secrets Management]]"
  - "[[Logging]]"
tags:
  - concept
  - devops
---

# Configuration Management

## Definition
The practice of managing the settings that vary between environments (dev, staging, prod) — database URLs, feature flags, ports, and secrets — separately from code, so the same codebase runs anywhere without modification.

## Why It Exists
Code should be environment-agnostic. If connection strings and secrets are hardcoded, you can't deploy the same build to dev and prod, and you risk committing secrets to the repo. Configuration management separates *what the code does* from *where it runs*.

## Mental Model
Configuration is the **control panel** of your application. The code is the machine; the config is the dials and switches. You don't rebuild the machine to change a dial — you turn the dial. The **12-factor app** principle: config that varies between environments should be stored in the *environment*, not in code.

## How It Works

### Sources of config
- **Environment variables:** the 12-factor standard. Simple, portable, per-deployment.
- **Config files:** YAML/TOML/JSON for complex, non-secret settings. Loaded at startup.
- **Secret management:** dedicated tools (Vault, AWS Secrets Manager) for secrets — never in code or plaintext files. See [[Secrets Management]].
- **Config as code:** config stored in version control, reviewed, and deployed like code.

### 12-factor config
- Store config in the environment.
- Never hardcode values that differ between environments.
- Never commit secrets to the repo.

### Never secrets in code
- Secrets (API keys, DB passwords, tokens) must come from a secret manager or environment, never from source code or config files committed to git.

## Example
A chat app reads `DATABASE_URL`, `REDIS_URL`, and `JWT_SECRET` from the environment. In dev, these point to local services; in prod, to managed ones. The same Docker image runs in both — only the environment differs.

## Code Example
```python
import os
from pydantic import BaseSettings

class Settings(BaseSettings):
    app_name: str = "chat"
    database_url: str
    redis_url: str
    jwt_secret: str
    log_level: str = "INFO"
    max_message_length: int = 4000

    class Config:
        env_file = ".env"   # dev convenience; prod uses real env vars

settings = Settings()

# usage: settings.database_url, settings.jwt_secret, etc.
```

**Key rule:** `jwt_secret` comes from the environment or a secret manager — never from a committed `.env` or source file.

## Architecture Example
A chat app uses a `Settings` object loaded once at startup from environment variables. Secrets (DB password, JWT secret, third-party API keys) come from a secret manager injected at deploy time. Non-secret config (feature flags, limits) lives in a versioned config file. The same build artifact deploys to dev, staging, and prod with different environments.

## Tradeoffs
| Source | Pros | Cons |
|--------|------|------|
| Env vars | Simple, 12-factor, portable | Flat, no structure, hard to manage many |
| Config files | Structured, readable | Risk of committing secrets |
| Secret manager | Secure, auditable, rotatable | Extra infra, latency, cost |
| Config as code | Reviewable, versioned | Secrets must be excluded carefully |

## Common Mistakes
- **Committing secrets to the repo** — the #1 error.
- **Hardcoding environment-specific values** (URLs, ports) in code.
- **No defaults or validation** — app crashes with cryptic errors on missing config.
- **Loading config lazily** in many places instead of once at startup.
- **Storing secrets in plaintext config files.**
- **Not separating secrets from non-secret config.**

## When To Use
- Use env vars for environment-specific settings.
- Use a config object loaded once at startup.
- Use a secret manager for all secrets.
- Validate config at startup so misconfiguration fails fast.

## When NOT To Use
- Don't put secrets in env vars that get logged or committed.
- Don't use config files for secrets.
- Don't hardcode config that varies between environments.

## Related Concepts
[[Secrets Management]] · [[Logging]] · [[Backend Architecture]] · [[Dependency Injection]]

## Case Study
A chat app's `JWT_SECRET` was hardcoded in a config file that got committed to git. The repo was public, and attackers used the leaked secret to forge admin tokens. Remediation: (1) rotated the secret, (2) moved all secrets to a secret manager injected at deploy, (3) added a git hook to block secret patterns, (4) added startup validation so missing secrets fail fast. The lesson: secrets in code are a critical vulnerability, not a convenience.

## Quiz
<details>
<summary>Why should secrets be stored in a secret manager rather than environment variables or config files?</summary>
Because env vars and config files are often committed to git, logged, or visible in process listings. A secret manager provides encryption at rest, access control, audit logging, and rotation — so a leaked or rotated secret doesn't require redeploying code.
</details>

> [!challenge]
> Senior Engineer Challenge: Design a configuration strategy for a chat app deployed across dev, staging, and prod with multiple secrets (DB, JWT, third-party APIs). Specify what goes in env vars vs config files vs a secret manager, how you validate config at startup, and how you prevent secrets from ever reaching the repo or logs.

---
> [!info] Next
> [[Dependency Injection]] · Back to [[Software Architecture Roadmap]]
