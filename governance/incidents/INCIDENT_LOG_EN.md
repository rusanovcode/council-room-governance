# Incident Log — ai-switcher / Council Room

[Русский](INCIDENT_LOG.md) · **English**

> Governance Version: 1.1
> Add an entry for any failure that took >3 rounds or caused incorrect behavior.
> The Incident Log is not blame — it is the project's immune system.

---

## Severity scale

| Severity | Criterion |
|---|---|
| **S1** | data loss, production broken, auth compromised |
| **S2** | incorrect behavior before production, >5 rounds spent |
| **S3** | scope drift, methodological violation, fixed quickly |

---

## INCIDENT-001 — Unicode apostrophe in regex

**Severity:** S2  
**Detected by:** post-hoc analysis (not a reviewer — a gap in the process)  
**Caused in:** R53 (ai-switcher, debate session 2026-05)  
**Pattern:** Hallucinated certainty (see AGENT_WORKFLOW_PLAYBOOK_EN.md 4.9)

**What happened:**  
The agent confidently wrote a regex with an ASCII apostrophe (U+0027), even though real limit events contain a typographic apostrophe (U+2019). The regular expression looked correct but did not catch real production events.

**Root cause:**  
The agent did not check the actual data from the logs — it assumed the character "by logic". Provenance was not requested.

**Consequences:**  
The regex missed real limit events in production. Discovered only during analysis — not automatically.

**Mitigation added:**  
- 4.9: Hallucinated certainty → require provenance: "how do you know?"
- 4.9: Verification Anti-Patterns → Inferred execution = not allowed
- Review Prompt: add the check "did the agent show the real command output?"

**Linked closure:** none (found in retrospective analysis, not in a closure report)  
**Status:** closed (mitigation added to playbook v1.1)

---

## INCIDENT-002 — BLOCKING_CONTRADICTION not caught before the gate

**Severity:** S2  
**Detected by:** Codex (on its own in R24)  
**Caused in:** R24 (ai-switcher, debate session 2026-05)  
**Pattern:** Contradiction bypass (see 4.9)

**What happened:**  
The question "CLAUDE_CONFIG_DIR or CLAUDE_CONFIG_DIRS (with an S)?" was not resolved before implementation began. The agent started writing code against a non-existent variable.

**Root cause:**  
There was no explicit rule that "existence of a variable = BLOCKING_CONTRADICTION". The agents treated it as an "implementation detail" rather than a blocker.

**Consequences:**  
The blocker was discovered in R24 after several rounds of implementation. The code had to be rewritten.

**Mitigation added:**  
- 1.2: BLOCKING_CONTRADICTION / RESEARCH_UNCERTAINTY distinction
- 1.2: Taxonomy — "Existence of an API/variable = BLOCK"
- 1.5: Gate checklist — "All BLOCKING_CONTRADICTIONs resolved"

**Linked closure:** none  
**Status:** closed (mitigation added to playbook v1.1)

---

## INCIDENT-003 — Scope drift over 30+ rounds

**Severity:** S2  
**Detected by:** Codex (self-report in R36)  
**Caused in:** R1–R36 (ai-switcher, debate session 2026-05)  
**Pattern:** Scope drift (see 4.9)

**What happened:**  
The task "launch a second set of accounts" (1 file, 1 line) turned into "a full gateway with failover and auto-switch" over 30+ rounds without any limit. In R36 Codex itself wrote: *"we lost sight of the fact that the task was not 'fix Codex at any cost' but to separate launching a second set of accounts from gateway/failover"*.

**Root cause:**  
There was no Debate Budget (round limit). There was no Stale Detection (a qualitative limiter). Scope gradually drifted without explicit checkpoints.

**Consequences:**  
36 rounds spent instead of ~3. Architecture scope expanded 10x. Implementing Phase 0B took additional sessions.

**Mitigation added:**  
- 1.2: Debate Budget (Small=3, Medium=6, Large=10, Critical=12)
- 1.2: Stale Debate Detection (2 empty rounds = forced synthesis)
- 0.3: Operation Modes (LIGHT for hotfixes — no debate at all)

**Linked closure:** none  
**Status:** closed (mitigation added to playbook v1.1)

---

## INCIDENT-004 — Retry inflation on shell_snapshot

**Severity:** S2  
**Detected by:** user (when reviewing the agent's proposal)  
**Caused in:** Phase 0B (ai-switcher, 2026-05)  
**Pattern:** Retry inflation (see 4.9)

**What happened:**  
The `shell_snapshot` error (PowerShell routing) was proposed by the agent as a trigger for auto-switch/failover. The agent added resilience to the symptom, not to the cause. The real fix was one line (`useCmd: true`), with no failover at all.

**Root cause:**  
The agent classified a runtime error as "system instability" and proposed retry/failover as the standard response. Root cause was not requested.

**Consequences:**  
50+ rounds vs 2 rounds after correct diagnosis. The proposed failover would have added complexity with no benefit.

**Mitigation added:**  
- 4.9: Retry inflation → "do not add failover before establishing the root cause"
- 4.8: Dependency Governance (new mechanisms = a separate gate)
- Execution prompt template: "PROHIBITED: adding failover/retry without explicit scope"

**Linked closure:** none  
**Status:** closed (mitigation added to playbook v1.1)

---

## INCIDENT-005 — Phantom line reference (warning)

**Severity:** S3  
**Detected by:** Claude (preemptively in R49)  
**Caused in:** R49 (ai-switcher, 2026-05)  
**Pattern:** Phantom line reference (see 4.9)

**What happened:**  
Documents in different rounds pointed to line ~9956 and ~3617 for the same function. Claude warned in R49: "Do not edit blindly by line number — find the function first".

**Root cause:**  
The file changed between rounds. Line numbers in the earlier documents had gone stale. The agent could have used an old number.

**Consequences:**  
Prevented preemptively. Had it happened, the edit would have landed in the wrong place in the code.

**Mitigation added:**  
- 4.9: Phantom line reference → "do not edit blindly by number — find the function"
- Execution prompt template: a FIRST ACTION block that locates the function by name, not by line

**Linked closure:** none  
**Status:** closed (mitigation added to playbook v1.1)

---

## Template for new incidents

```markdown
## INCIDENT-NNN — [title]

**Severity:** S1 / S2 / S3
**Detected by:** reviewer / user / agent
**Caused in:** Phase N / R## (project, date)
**Pattern:** [from 4.9]

**What happened:**
[Concrete description]

**Root cause:**
[Why the agent did this]

**Consequences:**
[What broke / how many rounds were spent]

**Mitigation added:**
- [what was added to checklist / prohibitions / document]

**Linked closure:** phaseN_closure_report.md / none
**Status:** open / closed
```
