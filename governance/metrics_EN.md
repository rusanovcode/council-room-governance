# Governance Metrics

[Русский](metrics.md) · **English**

> Governance Version: 1.1 | Project: ai-switcher / Council Room
> Update after each completed phase.

---

## How to fill in

After each phase, add a row to the phase table and update the summary counters.

**Stale rounds** — rounds where all three fields "New facts / risks / alternatives" = "none".  
**Scope expansions** — number of SCOPE EXPANSION REQUESTs in the phase.  
**Frozen reopened** — number of DECISION REOPENED events.  
**Human interventions** — explicit escalations to the user (not a round count, but the number of "what should we do?" events).  
**Checklist violations** — number of checklist violations explicitly flagged by the reviewer.

---

## Metrics by phase

| Phase | Project | Mode | Rounds | Stale rounds | Scope exp. | Frozen reopened | Incidents | Rollback | Human inter. | Checklist viol. | Result |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Phase 0B | ai-switcher | STRICT | ~50* | ~30* | 0 | 0 | 1 (S2) | 0 | 3 | — | PASS |
| Phase 1 | ai-switcher | STRICT | ~15 | ~3 | 0 | 0 | 1 (S2) | 0 | 2 | — | BLOCKED |

> \* Pre-v1.1 data — estimated, no exact records. Phase 0B ran without a governance framework.

---

## Summary indicators (all-time)

| Metric | Value | Target (norm) | Status |
|---|---|---|---|
| Avg debate rounds / phase | ~32 (pre-v1.1) | ≤6 (STANDARD) | ⚠️ historically high |
| % stale rounds | ~60% (Phase 0B estimate) | ≤20% | ⚠️ |
| Scope expansion frequency | 0 / phase | — | ✅ |
| Reopened frozen decisions | 0 | 0 | ✅ |
| Incident count S1 | 0 | 0 | ✅ |
| Incident count S2 | 2 | ≤1 / 3 phases | ⚠️ |
| Incident count S3 | 2 | — | — |
| Rollback frequency | 0 | — | ✅ |
| Human intervention freq. | ~5 / phase (estimate) | — | — |
| Checklist violation count | — | — | not collected before v1.1 |

---

## Frozen decisions (Decision Freeze Registry)

| ID | Decision | Frozen in | Date | Status |
|---|---|---|---|---|
| DF-001 | Use cmd.exe for shell_snapshot in Codex (not PowerShell routing) | Phase 0B / R49 | 2026-05 | closed |

---

## Threshold for v1.2

Create v1.2 only when ALL conditions are met:
- [ ] 2+ completed projects on v1.1
- [ ] ≥5 incidents in INCIDENT_LOG.md
- [ ] Measurable friction in ≥2 metrics (value consistently above the norm)
- [ ] A specific failure mode that v1.1 does not cover
