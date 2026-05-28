# Council Room Governance — Agent Workflow Playbook

[Русский](README.md) · **English**

A methodology for governing AI agents across the full software development lifecycle (SDLC): **before / during / after**. The regulation crystallized through 7 rounds of external review and is frozen as **Governance v1.1**.

## What this is

Council Room is a local debate server where two agents (Codex + Claude Code) discuss a task before implementation. This repository is the governance layer: the rules by which agents run debates, pass the Implementation Gate, log incidents, and close phases.

Key principles:

- **Policy first, tooling second** — the document defines the semantics; enforcement tooling is secondary.
- **No implementation without an explicit Implementation Gate** — debates are strictly read-only until the gate opens.
- **Incident-first evolution** — version v1.2 is created only after real operational incidents.
- **Governance ≠ overhead** — if the regulation costs more than the implementation, the mode is downgraded (with user approval).

## Documents

| File | Description |
|---|---|
| [AGENT_WORKFLOW_PLAYBOOK.md](AGENT_WORKFLOW_PLAYBOOK.md) | Main regulation (RU) |
| [AGENT_WORKFLOW_PLAYBOOK_EN.md](AGENT_WORKFLOW_PLAYBOOK_EN.md) | Main playbook (EN) |
| [AGENT_WORKFLOW_PLAYBOOK_EXAMPLES.md](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES.md) | Appendix: real chat examples (RU) |
| [AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md) | Appendix: real chat examples (EN) |
| [governance/](governance/) | VERSION, metrics, incident log, rule-application examples |

All documents are available in two languages: Russian is the primary file, English is the file with the `_EN` suffix. Files under `governance/` also have `_EN` versions (`VERSION_EN.md`, `metrics_EN.md`, `INCIDENT_LOG_EN.md`, `*_EN.md` under `examples/`).

Part structure (0–10): system principles · before development · during · after · special cases · spec (TZ) structure · prompt templates · handover · quick reference · subagents · governance metrics.

## Final engineering assessment

| Category | Score |
|---|---|
| Semantic coherence | 10/10 |
| Governance discipline | 10/10 |
| Operational realism | 10/10 |
| Failure modeling | 10/10 |
| Extensibility restraint | 10/10 |
| Overengineering resistance | 9.5/10 |
| Human-agent practicality | 9/10 |
| Long-term viability | 9.5/10 |

**Average: 9.75/10.**

## Version

Governance v1.1 — frozen 2026-05-28. Subsequent changes only based on real incidents (see [governance/VERSION_EN.md](governance/VERSION_EN.md)).
