---
title: "Error Handling"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Validation]]"
related:
  - "[[Logging]]"
  - "[[Background Jobs]]"
tags:
  - concept
---

# Error Handling

## Definition
The systematic way a system detects, classifies, and responds to failures — producing **structured, consistent error responses** to clients, logging the details for operators, and never leaking internal implementation details.

## Why It Exists
Errors are inevitable; unhandled ones are not. Without a strategy, clients get inconsistent, opaque failures, operators get no signal, and internal details (stack traces, SQL, file paths) leak to attackers. Good error handling turns failures into predictable, debuggable, safe responses.

## Mental Model
Error handling is a **triage system**. Every failure is classified: is it the *client's* fault (4xx) or the *server's* fault (5xx)? The client gets a clean, actionable message; the operator gets the full detail in logs; the attacker gets nothing sensitive. The two audiences (client vs operator) get *different* information.

## How It Works

### Error taxonomy
- **Client errors (4xx):** bad request, unauthorized, forbidden, not found, conflict. The client can fix these by changing the request.
- **Server errors (5xx):** internal error, unavailable, timeout. The server is at fault; retry may help.

### HTTP status codes
- `400` Bad Request, `401` Unauthorized, `403` Forbidden, `404` Not Found, `409` Conflict, `422` Unprocessable Entity (validation).
- `500` Internal Server Error, `502` Bad Gateway, `503` Service Unavailable, `504` Gateway Timeout.

### Exceptions vs results
- **Exceptions:** raise on error, caught by a global handler. Idiomatic in Python; good for unexpected failures.
- **Results:** return a value that encodes success/failure. Explicit, forces handling, but verbose.

### Don't leak internals
- Return a generic message to the client; log the full detail (stack trace, query) server-side.
- Never expose stack traces, SQL, file paths, or secrets in responses.

### Idempotency on retry
- If a client retries a failed request, the system must not double-apply the effect. Use idempotency keys or make operations naturally idempotent (see [[Background Jobs]]).

## Example
A `POST /messages` fails because the conversation is full. The client gets `409 Conflict` with `{"detail": "Conversation is at capacity"}`. The server logs the full error with a correlation ID. The client can retry after the situation changes; the operator can trace the failure.

## Code Example
```python
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse

app = FastAPI()

class ConversationFullError(Exception):
    pass

@app.exception_handler(ConversationFullError)
async def handle_conversation_full(request: Request, exc: ConversationFullError):
    return JSONResponse(status_code=409, content={"detail": "Conversation is at capacity"})

@app.exception_handler(Exception)
async def handle_unexpected(request: Request, exc: Exception):
    # log full detail server-side, return generic to client
    logger.exception("unhandled error", path=request.url.path)
    return JSONResponse(status_code=500, content={"detail": "Internal server error"})

@app.post("/messages")
async def send_message(body: SendMessage):
    try:
        conversation_service.send(body)
    except ConversationFullError:
        raise  # handled by the specific handler above
    return {"ok": True}
```

## Architecture Example
A chat app defines a small set of domain exceptions (`ConversationFullError`, `NotAMemberError`, `MessageTooLongError`), each mapped to a specific status code by a global handler. Unexpected exceptions fall through to a catch-all that logs the full traceback and returns a generic 500. Every response includes a correlation ID so the client and operator can reference the same failure.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| Exceptions + global handler | Centralized, idiomatic | Unexpected errors can be missed |
| Results | Explicit, forces handling | Verbose, clutters happy path |
| Generic client errors | Safe, no leakage | Less actionable for the client |

## Common Mistakes
- **Leaking stack traces / SQL to the client.**
- **Returning 500 for client errors** (e.g., validation failures).
- **Swallowing exceptions** with bare `except: pass` — no log, no signal.
- **Inconsistent error shapes** across endpoints.
- **No idempotency** — retries cause duplicate side effects.
- **Logging secrets** (passwords, tokens) in error logs.

## When To Use
- Use a global error handler for consistent responses.
- Classify errors as client (4xx) vs server (5xx).
- Log full detail server-side; return minimal detail to the client.
- Make mutating operations idempotent for safe retries.

## When NOT To Use
- Don't catch exceptions you can't meaningfully handle — let them propagate to the global handler.
- Don't return detailed internal errors to clients.
- Don't use exceptions for expected control flow where a result is clearer.

## Related Concepts
[[Logging]] · [[Validation]] · [[Background Jobs]] · [[Request Lifecycle]]

## Case Study
A chat app's `POST /messages` was not idempotent. When a client timed out and retried, the message was sent twice. Fix: the client sent an `Idempotency-Key` header; the server stored the key with the result and returned the cached response on retry. Combined with structured error responses and a global handler, retries became safe and failures became traceable.

## Explain It Yourself
> Without looking at the note, explain: "Why should a client get a generic error while the operator gets the full stack trace?" Then explain how idempotency keys make retries safe.

## Common Wrong Mental Models
- **Wrong:** "Return the stack trace to the client so they can debug."
  **Correct:** The client can't act on it, and it leaks internals (file paths, SQL, library versions) that help attackers. Send the full detail to logs with a correlation ID; give the client a generic, structured error.
- **Wrong:** "All errors are the same; just return 500."
  **Correct:** Use a consistent **error taxonomy** — 4xx for client errors, 5xx for server errors, with structured bodies. This lets clients and monitoring act correctly.
- **Wrong:** "Retrying a failed request is always safe."
  **Correct:** Only if the operation is idempotent. A non-idempotent POST retried causes duplicates. Use an idempotency key so retries return the same result.
- **Wrong:** "Error handling is just try/catch in the handler."
  **Correct:** It spans a global handler, structured responses, logging with correlation IDs, and idempotency — a system, not a single try/catch.

## Scenarios

### Scenario 1: "A retry sent the message twice"
**Situation:** A client timed out and retried; the message was sent twice.

**Reasoning:** The POST wasn't idempotent.

**What you'd do:** Use an `Idempotency-Key` header; the server stores the key + result and returns the cached response on retry. See the Case Study above.

### Scenario 2: "The client sees a stack trace"
**Situation:** A 500 response leaks internal details.

**Reasoning:** The error handler returned the exception to the client.

**What you'd do:** Return a generic structured error; log the full detail with a correlation ID.

### Scenario 3: "Failures aren't traceable"
**Situation:** Operators can't correlate a client error to server logs.

**Reasoning:** No correlation ID links the response to the log entry.

**What you'd do:** Generate a correlation ID per request, include it in the response and logs, so failures are traceable end-to-end.

## Progressive Exercises
1. **Beginner:** Implement a global error handler returning structured errors.
2. **Intermediate:** Add a correlation ID to responses and logs.
3. **Advanced:** Implement idempotency keys for a POST and verify retries return the same result.
4. **Engineering:** Design the error-handling strategy for a chat API: taxonomy, status codes, idempotency, and what goes in logs vs responses.

## Reasoning Quiz
<details>
<summary>1. Why should a client receive a generic error while the operator gets the full stack trace?</summary>
The client can't act on a stack trace, and exposing it leaks internals (file paths, SQL, library versions) that help attackers. The operator needs the detail, so it goes to logs with a correlation ID — not to the client.
</details>

<details>
<summary>2. Why is a consistent error taxonomy important?</summary>
It lets clients and monitoring act correctly — 4xx for client errors, 5xx for server errors, with structured bodies. Inconsistent errors break client logic and observability.
</details>

<details>
<summary>3. Why is retrying a non-idempotent request dangerous?</summary>
It repeats the side effect (e.g., a duplicate message/order). An idempotency key makes retries return the same result instead of duplicating.
</details>

<details>
<summary>4. What role does a correlation ID play in error handling?</summary>
It links a client-facing error to the server logs, so operators can trace a failure end-to-end across services.
</details>

## Quiz
<details>
<summary>Why should a client receive a generic "Internal server error" while the operator receives the full stack trace?</summary>
Because the client can't act on a stack trace and exposing it leaks internal details (file paths, SQL, library versions) that help attackers. The operator needs the full detail to debug, so it goes to logs with a correlation ID — not to the client.
</details>

> [!challenge]
> Senior Engineer Challenge: Design an error-handling strategy for a chat API that must (a) return consistent, structured errors, (b) never leak internals, (c) support safe retries of message sends, and (d) give operators a way to trace a failure end-to-end. Specify the error taxonomy, status codes, idempotency mechanism, and what goes in logs vs responses.

---
> [!info] Next
> [[Logging]] · Back to [[Software Architecture Roadmap]]
