---
title: "Authorization"
type: concept
stage: "3 - Backend Engineering"
difficulty: advanced
status: learning
prerequisites:
  - "[[Authentication]]"
  - "[[Backend Architecture]]"
related:
  - "[[Authentication]]"
  - "[[OAuth 2.0]]"
tags:
  - concept
  - security
---

# Authorization

## Definition
The process of **verifying permissions** — deciding whether an *authenticated* identity is *allowed* to perform a specific action on a specific resource. It answers "are you allowed to do this?" It is distinct from **authentication** (who are you?).

## Why It Exists
Authentication proves identity but says nothing about what that identity may do. Without authorization, any logged-in user could read, modify, or delete anything. Authorization is the enforcement of the **principle of least privilege**: grant only the minimum access needed.

## Mental Model
Authentication is the **bouncer checking ID**; authorization is the **room list** that decides which rooms you may enter. A user can be fully authenticated (valid ID) yet authorized for nothing. The two are separate checks that must both pass.

## How It Works

### Models
- **RBAC (Role-Based Access Control):** users have roles; roles have permissions. Simple, coarse. E.g., `admin`, `member`, `moderator`.
- **ABAC (Attribute-Based Access Control):** decisions based on attributes (user, resource, context). Fine-grained, flexible, more complex. E.g., "allow if user is a member of *this* conversation."
- **ACL (Access Control List):** explicit per-resource list of who may do what. Precise but hard to maintain at scale.

### Enforce at every layer
Authorization must be checked **in the service layer**, not just the controller. A controller check is bypassed if another entry point (background job, internal call) reaches the service directly. The rule "only a conversation member may post" must live where the business logic lives.

## Example
A user is authenticated (valid JWT) but tries to `DELETE /conversations/42`. Authorization checks: does this user have the `delete_conversation` permission on conversation 42? If they're not the owner or an admin, return 403 — even though they're perfectly authenticated.

## Code Example
```python
from fastapi import FastAPI, Depends, HTTPException

app = FastAPI()

def require_member(conversation_id: int, user_id: str = Depends(get_current_user)):
    if not is_member(user_id, conversation_id):   # service-layer check
        raise HTTPException(status_code=403, detail="Not a member")
    return user_id

@app.delete("/conversations/{conversation_id}")
async def delete_conversation(
    conversation_id: int,
    user_id: str = Depends(require_member),
):
    # authorization already enforced in the dependency/service
    conversation_service.delete(conversation_id, user_id)
    return {"ok": True}
```

**Key point:** the check `is_member` lives in the service layer, so it's enforced regardless of entry point — not just when called via HTTP.

## Architecture Example
A chat app uses **RBAC** for coarse roles (admin/member/moderator) and **ABAC** for fine-grained rules (membership in a specific conversation, ownership of a message). Every service method that mutates a resource calls an authorization check first. The controller only handles HTTP; the service enforces permissions. This prevents a background job or internal call from bypassing the check.

## Tradeoffs
| Model | Pros | Cons |
|-------|------|------|
| RBAC | Simple, easy to reason about | Coarse; can't express "this specific conversation" |
| ABAC | Fine-grained, expressive | Complex, harder to audit |
| ACL | Precise per-resource | Doesn't scale, hard to maintain |

## Common Mistakes
- **Confusing authN with authZ:** checking "is logged in" but not "is allowed."
- **Enforcing only in the controller:** bypassable via other entry points.
- **Trusting client-supplied IDs:** using a `user_id` from the request instead of the authenticated identity.
- **Missing checks on object-level access** (IDOR): user A can access user B's resource by guessing an ID.
- **Over-granting:** giving everyone `admin` because it's easier.
- **Not applying least privilege** to service accounts and background jobs.

## When To Use
- Use RBAC for broad, stable roles.
- Use ABAC for fine-grained, resource-specific rules.
- Always enforce in the service layer, not just the API layer.

## When NOT To Use
- Don't use ACLs for large, dynamic user bases.
- Don't build a custom authorization engine when a well-tested library (e.g., Casbin, Oso) suffices.
- Don't put authorization logic in the database layer — it belongs in the service/domain layer.

## Related Concepts
[[Authentication]] · [[OAuth 2.0]] · [[Backend Architecture]] · [[Validation]]

## Case Study
A chat app had an IDOR vulnerability: `GET /messages/{id}` checked only that the user was authenticated, not that they were a member of the message's conversation. A user could read any message by iterating IDs. Fix: moved the membership check into the service layer (`require_member`), so every read and mutation of a message verifies conversation membership. The bug was a classic "authN but not authZ" failure.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between authentication and authorization, and why must authorization be enforced in the service layer, not just the controller?" Then explain what IDOR is.

## Common Wrong Mental Models
- **Wrong:** "If the user is authenticated, they can access any resource."
  **Correct:** Authentication proves who you are; **authorization** proves what you may do. An authenticated user must still be checked for permission on each specific resource.
- **Wrong:** "Authorization checks belong only in the controller."
  **Correct:** The controller is one entry point. Background jobs, internal calls, and scheduled tasks reach the service directly — if the check is only in the controller, those paths bypass it. Enforce in the service layer.
- **Wrong:** "IDOR is a rare edge case."
  **Correct:** IDOR (Insecure Direct Object Reference) is a common, serious vulnerability — an attacker changes an object id to access resources they don't own. It's an authN-but-not-authZ failure.
- **Wrong:** "One authorization model fits everything."
  **Correct:** RBAC (roles), ABAC (attributes), and ACLs (per-object) each fit different needs. Choose by your permission structure.

## Scenarios

### Scenario 1: "A user can read any message by iterating IDs"
**Situation:** `GET /messages/{id}` checks only authentication, not membership.

**Reasoning:** This is **IDOR** — an authN-but-not-authZ failure.

**What you'd do:** Move the membership check into the service layer (`require_member`) so every read/mutation verifies conversation membership. See the Case Study above.

### Scenario 2: "A background job bypasses authorization"
**Situation:** A scheduled task reaches the service directly, skipping the controller check.

**Reasoning:** The check lived only in the controller.

**What you'd do:** Enforce authorization in the service layer so every entry point (controller, jobs, internal calls) is covered.

### Scenario 3: "I need different permission models for different features"
**Situation:** Public channels, private conversations, DMs, and admin moderation.

**Reasoning:** A single model may not fit. RBAC for roles, ABAC for attribute-based rules, ACLs for per-object membership.

**What you'd do:** Design the model per feature and define which layer enforces each check. See the Senior Challenge above.

## Progressive Exercises
1. **Beginner:** Identify the difference between authN and authZ in a sample endpoint.
2. **Intermediate:** Reproduce an IDOR and fix it with a service-layer membership check.
3. **Advanced:** Move authorization into the service layer and verify background-job paths are covered.
4. **Engineering:** Design the authorization model for a chat app (public/private/DM/admin) and audit that no path bypasses it.

## Reasoning Quiz
<details>
<summary>1. Why must authorization be enforced in the service layer and not only the controller?</summary>
The controller is one entry point. Background jobs, internal calls, and scheduled tasks reach the service directly. If the check is only in the controller, those paths bypass it. Enforce in the service so the rule holds for every entry point.
</details>

<details>
<summary>2. What is IDOR and what causes it?</summary>
Insecure Direct Object Reference — an attacker changes an object id to access resources they don't own. It's an authN-but-not-authZ failure: the user is authenticated but not checked for permission on the specific resource.
</details>

<details>
<summary>3. What's the difference between RBAC, ABAC, and ACL?</summary>
RBAC grants by role; ABAC grants by attributes (user, resource, context); ACL grants per-object. Choose by your permission structure (roles vs attributes vs per-object membership).
</details>

<details>
<summary>4. Why is 'authenticated = authorized' a dangerous assumption?</summary>
Authentication proves identity, not permission. An authenticated user may lack permission for a specific resource; you must check authorization on each access.
</details>

## Quiz
<details>
<summary>Why must authorization be enforced in the service layer and not only in the controller?</summary>
Because the controller is only one entry point. Background jobs, internal service calls, and scheduled tasks can reach the service directly. If the check lives only in the controller, those paths bypass it. Enforcing in the service guarantees the rule holds for every entry point.
</details>

> [!challenge]
> Senior Engineer Challenge: Design an authorization model for a chat app with public channels, private conversations, direct messages, and admin moderation. Choose between RBAC/ABAC/ACL (or a mix), define the permission checks, and specify exactly which layer enforces each check. Then describe how you'd audit that no path bypasses authorization.

---
> [!info] Next
> [[Error Handling]] · Back to [[Software Architecture Roadmap]]
