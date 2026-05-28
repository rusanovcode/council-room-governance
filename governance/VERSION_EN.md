# Governance Version History

[Русский](VERSION.md) · **English**

## v1.1 — FROZEN 2026-05-28

### Status: FROZEN — operational validation phase

### Accepted principles

1. **Policy first, tooling second** — this document defines governance semantics. Enforcement tools are a separate layer.
2. **Human-readable primary** — human text = source of intent. Machine-readable (phase-policy.yaml) = enforcement supplement.
3. **Incident-first evolution** — v1.2 is created only after operational incidents demand it.
4. **Binary execution status** — DONE / BLOCKED / FAIL / NO_CHANGE_REQUIRED. No confidence as a replacement.
5. **Governance ≠ overhead** — if governance overhead exceeds implementation time, downgrade mode (with user approval).

### What's in v1.1

| Section | What was added |
|---|---|
| 0.3 | Operation Modes: LIGHT / STANDARD / STRICT / CRITICAL |
| 0.4 | Policy vs Enforcement separation |
| 0.5 | Governance Override (emergency mode) |
| 1.2 | Debate Budget + Stale Detection + DEBATE_COMPLETE + CONFIDENCE per claim |
| 1.2 | BLOCKING_CONTRADICTION / RESEARCH_UNCERTAINTY taxonomy |
| 1.4 | Machine-readable policy (phase-policy.yaml) + branch policy |
| 1.5 | Gate checklist: max(Mode, Tier), allowed action types |
| 2.3 | NO_CHANGE_REQUIRED as valid status |
| 3.6 | Reviewer Conflict Rule |
| 4.8 | Dependency Governance |
| 4.9 | Known AI Failure Modes (10 patterns + Verification Anti-Patterns + Governance Fatigue) |
| 4.10 | Incident Log with dual control + S1/S2/S3 severity |
| 4.11 | Decision Freeze |
| 4.12 | Scope Expansion Protocol |
| 10/11 | Governance Metrics |

### Change policy

**v1.2 requires ALL of:**
- [ ] 2+ completed real projects running on v1.1
- [ ] ≥5 entries in INCIDENT_LOG.md
- [ ] Measurable friction in ≥2 metrics (consistently above target)
- [ ] A specific failure mode that v1.1 does not cover

**Prohibited additions without operational evidence:**
- Formal logic layers
- Ontology / DSL
- Auto-decision AI
- Weighted confidence algebra
- Meta-governance

### Roadmap (not in v1.1 spec — requires operational validation first)

**Minimal governance CLI** — utilities only, no orchestration:
```
governance-cli validate --checklist docs/phaseN_checklist.md
governance-cli metrics --phase phaseN --append governance/metrics.md
governance-cli incident --new
```
Reads `phase-policy.yaml`. Does not make decisions. Does not run agent code.
Implement only after v1.1 operational trials produce friction data.

---

## v1.0 — 2026-05-28 (superseded)

Initial document. Single operation mode (effectively STRICT). No debate budget, no incident system, no failure taxonomy.
