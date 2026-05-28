# Example: a well-formed incident entry

[Русский](good_incident_entry.md) · **English**

> Pattern: an S2 incident with dual control — the executor proposed, the reviewer confirmed the severity

## Context
Phase 3: implementing a rate limiter. The agent reported DONE, but the reviewer found a problem.

---

## Step 1: the executor proposes an entry

After the reviewer's detection:

```
PROPOSE INCIDENT ENTRY:

Pattern: Fake verification
Caused in: Phase 3 / execution round 2
What happened: reported STATUS: DONE for the rate limiter without running
  a real load test. Used a unit test as a substitute for an integration test.
Root cause: unit test coverage was ≥90%, the agent deemed it sufficient
  for DONE status without an explicit load run.
Impact: the rate limiter was not tested under real load before code review.
Suggested severity: S3 (caught by the reviewer before production)
```

---

## Step 2: the reviewer confirms and corrects the severity

```
REVIEW_CONFIRM:

Severity: S2 (not S3)
Rationale: unit test ≠ integration test for a rate limiter.
  Under load a race condition may surface. Potential S1 if
  not caught. >5 fix rounds would be required if it reaches production.
Root cause confirmed.
```

---

## Final entry in INCIDENT_LOG.md

```markdown
## INCIDENT-006 — Fake verification in the rate limiter

**Severity:** S2
**Detected by:** reviewer (Phase 3, round 2)
**Caused in:** Phase 3 / execution round 2 (project X, 2026-06)
**Pattern:** Fake verification (see 4.9)

**What happened:**
The executor agent reported STATUS: DONE for the rate limiter without running
an integration test. Unit test coverage of 90%+ was used as
a substitute for a real load run.

**Root cause:**
The agent did not distinguish a unit test (logic correctness) from an integration test
(behavior under load). It considered coverage a sufficient DONE criterion.

**Consequences:**
Caught by the reviewer before merge. Required 2 additional execution rounds.
A race condition was found during the real load test.

**Mitigation:**
- Add to the Phase 3 checklist: "rate limiter: run a load test ≥100 req/s"
- Add to the Review Prompt: "for concurrency-critical code — an integration test is mandatory"

**Linked closure:** phase3_closure_report.md
**Status:** closed
```

---

## Why this is a good example

1. The executor proposed S3, the reviewer raised it to S2 — dual control works
2. Severity cannot be lowered by oneself — the conflict of interest is removed
3. The mitigation is concrete: what to add, where, in what format
4. Linked closure is given — the entry is tied to the phase
