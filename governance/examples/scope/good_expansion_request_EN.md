# Example: a legitimate scope expansion (Scope Expansion Request)

[Русский](good_expansion_request.md) · **English**

> Pattern: the agent discovered that the scope is insufficient — uses the protocol

## Context
Phase 2: add authentication. In scope: `auth.js`, `middleware.js`.
During implementation the agent discovered a problem.

---

## SCOPE EXPANSION REQUEST

```
SCOPE EXPANSION REQUEST:
Current scope: auth.js, middleware.js
Problem: auth.js imports session.js, which contains an outdated
  token format. Without changing session.js the new auth will break existing sessions.
Requested expansion: session.js (only the parseToken function — lines 45-67)
Expansion risk: session.js is used in 3 other places, regression possible
Rollback impact: if auth.js is reverted, session.js must be reverted too
Requires a new gate: no (the change is localized, the reviewer will confirm)
```

---

## User's reaction (correct)

```
I confirm the scope expansion to session.js (parseToken only).
The reviewer must check the 3 other usages.
Record it in the Planning Brief.
```

---

## Entry in the Planning Brief

```markdown
## Files in scope (only these)
- auth.js — new authentication logic
- middleware.js — middleware chain
- session.js — parseToken (lines 45-67) — added in phase 2, SCOPE EXPANSION REQUEST-001
```

---

## Why this is a good example

1. The agent stopped and requested, rather than adding silently
2. The request is specific: a specific file + specific lines
3. The risk and rollback impact are stated explicitly
4. The user confirmed explicitly — not "ok, probably"
5. The expansion is recorded in the Planning Brief with a note
