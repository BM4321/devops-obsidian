---
title: "DevOps and Cloud References"
type: reference
related:
  - "[[DevOps]]"
  - "[[Cloud & Infrastructure]]"
  - "[[Docker]]"
  - "[[Kubernetes]]"
tags:
  - reference
  - devops
  - cloud
---

# DevOps and Cloud References

> [!abstract] What this covers
> The official documentation for the tools that ship and run software: Docker, Kubernetes, GitHub Actions, and Terraform, plus the 12-factor methodology that guides how applications should be built to run well in the cloud. Consult these when containerizing, orchestrating, automating, or provisioning.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Docker Docs | https://docs.docker.com/ | The official Docker documentation: images, containers, Dockerfiles, and Compose. Consult before writing a Dockerfile or debugging a container. |
| Kubernetes Docs | https://kubernetes.io/docs/ | The authoritative Kubernetes reference: concepts, workloads, networking, and configuration. Consult when designing or debugging a cluster deployment. |
| GitHub Actions Docs | https://docs.github.com/en/actions | The official guide to CI/CD with GitHub Actions: workflows, events, and reusable actions. Consult when building the pipeline for this vault's projects. |
| Terraform Docs | https://developer.hashicorp.com/terraform/docs | The official Terraform documentation for infrastructure as code. Consult when provisioning cloud resources reproducibly. |
| The Twelve-Factor App | https://12factor.net/ | The methodology for building cloud-native applications: config, processes, backing services, and more. Consult as the design checklist for any service meant to run in the cloud. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Docker Compose Docs | https://docs.docker.com/compose/ | The official Compose reference for defining multi-container apps. Useful for local development and small deployments. |
| Kubernetes Concepts | https://kubernetes.io/docs/concepts/ | The conceptual overview of how Kubernetes works. Read before the API reference to build the mental model. |

## When to Consult

- **Containerizing an app:** Docker docs.
- **Orchestrating containers:** Kubernetes docs.
- **Automating build/test/deploy:** GitHub Actions docs.
- **Provisioning infrastructure:** Terraform docs.
- **Designing a cloud-ready service:** the 12-factor app.

## Related

- [[DevOps]] · [[Cloud & Infrastructure]] · [[Docker]] · [[Kubernetes]]
