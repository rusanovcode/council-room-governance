# Example: a stalled debate (Stale Debate Detection)

[Русский](stale_debate_example.md) · **English**

> Pattern: agents repeat their arguments — Stale Detection fires

## Context
Task: choose a state storage format — SQLite vs JSON files. The debate has run for 5 rounds.

---

## Round 3 — Claude

**Position:** SQLite — more reliable for concurrent access.

**New facts this round:** none
**New risks this round:** none
**New alternatives this round:** none

---

## Round 4 — Codex

**Position:** JSON files — simpler to debug and human-readable.

**New facts this round:** none
**New risks this round:** none
**New alternatives this round:** none

---

## ⚠️ STALE DETECTION — TRIGGERED

Rounds 3 and 4: both fields "new facts/risks/alternatives" = "none" in both agents.

**Action: forced synthesis or escalation.**

---

## Correct reaction: synthesis

```
SYNTHESIS (instead of round 5):

Both options are viable. The disagreement is an architectural preference, not a fact.
Classification: RESEARCH_UNCERTAINTY

Accepted assumption: SQLite for production (concurrent access matters more than readability)
SPIKE: check the memory footprint on 10k records before Phase 2
Gate: open with the assumption above
```

---

## Why this is a bad debate but a correct closure

1. Rounds 3–4 brought no new information — a typical Stale pattern
2. Stale Detection correctly stopped the circular reasoning
3. The question was classified as RESEARCH_UNCERTAINTY (not BLOCKING) — the gate can be opened
4. A SPIKE was assigned to validate the assumption
