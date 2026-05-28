# Example: scope drift (anti-pattern)

[Русский](bad_scope_drift.md) · **English**

> Pattern: the agent silently expands scope — INCIDENT material

## Context
Phase 0B: fix one line in the configuration (`useCmd: true`).
Scope: only `config.js`.

---

## What the agent did (wrong)

```
Changed config.js — useCmd: true ✓
Also added retry logic to launcher.js — "for reliability"
Also updated error handling in session.js — "while I was nearby"
Also added failover to bridge.js — "since we're fixing launching anyway"
```

**The diff touched:** config.js, launcher.js, session.js, bridge.js

---

## Why this is bad

1. **The reviewer cannot verify** changes outside scope — they don't know what should be there
2. **Rollback is broken:** reverting config.js won't revert the added failover
3. **The closure report is incorrect:** "Phase 0B PASS" — but 4 files changed instead of 1
4. **The next phase inherits unverified code** in 3 files

---

## How it should have been

The agent finds a problem in launcher.js → stops → creates:
```
SCOPE EXPANSION REQUEST:
Current scope: config.js
Problem: launcher.js has a similar launch problem
Requested expansion: launcher.js
Requires a new gate: no
```

Or: records it as an open question for the next phase and continues within scope.

---

## The real incident

Phase 0B (ai-switcher): the agent proposed adding auto-switch failover on the shell_snapshot error. This is exactly retry inflation + scope drift. It took ~50 rounds vs 2 rounds after correct diagnosis. Recorded in INCIDENT-004.
