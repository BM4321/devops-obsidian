---
title: "Backend & Language References"
type: reference
related:
  - "[[Backend Engineering]]"
  - "[[API Design]]"
  - "[[Frontend Architecture]]"
tags:
  - reference
  - backend
  - languages
---

# Backend & Language References

> [!abstract] What this covers
> The official documentation for the primary languages and frameworks used across the vault: FastAPI and Python for the backend, TypeScript for typed frontend/Node work, and Flutter/Dart for the client. Consult these for correct API usage, idioms, and language semantics.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| FastAPI Docs | https://fastapi.tiangolo.com/ | The official, interactive documentation for the framework used in the backend labs. Covers path/query params, request bodies, dependency injection, and OpenAPI generation. Consult before writing any endpoint. |
| Python Docs | https://docs.python.org/3/ | The authoritative Python language and standard library reference. Open it for exact semantics of a built-in, a module, or a language feature rather than trusting memory. |
| TypeScript Docs | https://www.typescriptlang.org/docs/ | Official handbook and reference for the type system. Essential for writing typed code correctly — generics, unions, and type narrowing. |
| Flutter Docs | https://docs.flutter.dev/ | Official Flutter documentation: widgets, state management, and platform integration. The source for building the client in the Frontend and Matrix stages. |
| Dart Docs | https://dart.dev/guides | The Dart language tour and library reference. Consult for language semantics and the core libraries Flutter builds on. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Python Packaging Guide | https://packaging.python.org/ | The official guide to packaging and dependency management. Useful when structuring a project or publishing a package. |
| FastAPI Tutorial (SQL databases) | https://fastapi.tiangolo.com/tutorial/sql-databases/ | The official walkthrough of wiring FastAPI to a database — directly relevant to the backend labs. |

## When to Consult

- **Writing an endpoint:** FastAPI docs for request/response handling and validation.
- **Uncertain about a Python feature:** Python docs for exact semantics.
- **Typing a complex structure:** TypeScript docs for generics and type narrowing.
- **Building the client UI:** Flutter docs for widgets and state management.
- **Writing Dart logic:** Dart docs for language semantics.

## Related

- [[Backend Engineering]] · [[API Design]] · [[Frontend Architecture]]
