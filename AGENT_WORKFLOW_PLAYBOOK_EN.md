# AGENT WORKFLOW PLAYBOOK
## Step-by-Step Agent Regulation — Before, During, and After Development

[Русский](AGENT_WORKFLOW_PLAYBOOK.md) · **English**

> Governance Version: 1.1 | Date: 2026-05-28  
> Based on analysis of chats, TZ (Technical Specification) documents, reports, and AGENTS.md from Council Room / game_agent / MMORPG_AI projects  
> Frozen after round 7 review. Next changes only based on real incidents (v1.2).

---

## PART 0 — SYSTEM PRINCIPLES

### 0.1 Two Agent Levels

| Level | Role | When Active |
|---|---|---|
| **Dev Orchestrator** (Claude/Codex in debate) | Discusses, plans, writes TZ, creates checklists | Before development and between phases |
| **Runtime Agent / Executor** | Executes code, reads files, writes code | During development, with explicit permission only |

**Key rule:** Dev Orchestrator **creates** the Runtime Agent — it does not become it. Never mix levels.

### 0.2 Three Non-Negotiable Rules

1. **No implementation without an explicit Implementation Gate** — debate mode is always read-only until the gate opens.
2. **No next phase without Closure of the previous one** — PASS + all artifacts committed to git.
3. **No automatic switching or recovery** — an interrupted operation always waits for explicit user action.

---

### 0.3 Operation Modes

Not every task requires a full cycle of debates → synthesis → checklist → gate. Choose the mode based on risk:

| Mode | When to Use | Debates | Checklist | Closure Report | Gate |
|---|---|---|---|---|---|
| **LIGHT** | hotfix, prototype, ≤3 files | Not needed | Minimal | Not required | Not required |
| **STANDARD** | regular feature | 2–4 rounds | Full | Brief | Optional |
| **STRICT** | infrastructure, auth, shared systems | 4–8 rounds | Full + challenge | Full PASS/FAIL matrix | Yes |
| **CRITICAL** | production, financial, user data | 6–10 rounds | Full + challenge | Full + audit trail | Mandatory + human approval |

**Default mode = STANDARD.** Move to STRICT/CRITICAL if: the phase affects auth, migrations, shared state, or financial data. Drop to LIGHT only for isolated hotfixes.

**Mode downgrade indicator (Time-cost heuristic):** if debates and planning exceed ~3× the *estimated* implementation effort — or, mid-flight, exceed the time already spent implementing — the agent must notify the user:
```
Current mode [X] is creating overhead. Suggest switching to [Y]. Confirm?
```
Self-switching modes is prohibited. Only with explicit user confirmation.

### 0.4 Policy vs Enforcement

This document defines **policy**, not automation tooling.

```
This document defines policy.
Enforcement tools are an optional implementation layer.
When tools exist, they must not contradict this policy.
```

Automation (forbidden-file validator, dep diff checker, scope hooks) is a separate layer that reads `phase-policy.yaml` and implements the rules. This document is primary.

**Current enforcement status (v1.1):** no enforcement tooling exists yet — every rule here relies on agent discipline plus human review. Mechanisms designed to be machine-enforced once tooling lands are tagged `[NOT YET ENFORCED]`; treat them as the highest risk for silent violation:
- forbidden-file / out-of-scope validator (1.4, 4.9 detection rule) `[NOT YET ENFORCED]`
- dependency-diff check (4.8) `[NOT YET ENFORCED]`
- scope-expansion hook (4.12) `[NOT YET ENFORCED]`
- `phase-policy.yaml` reader (1.4) `[NOT YET ENFORCED]`

### 0.5 Governance Override (Emergency Mode)

For situations where following the full process is physically impossible.

**Allowed only for:**
- Production outage (system unavailable to users)
- Data loss risk
- Security incident (breach, unauthorized access)

**Activation requirements:**
1. Explicit user approval in text: "OVERRIDE: [reason]"
2. Reason recorded in `governance/incidents/INCIDENT_LOG.md` before starting
3. List of rules being bypassed (debates / gate / checklist)

**After the override — mandatory:**
- Create an INCIDENT entry with severity S1/S2
- Post-mortem: which rules were bypassed and why
- Retrospective verification (can follow stabilization, but no later than the next session)

**Override ≠ LIGHT mode:** LIGHT is a planned choice before a phase starts. Override is a forced switch in a crisis, with mandatory post-incident documentation.

---

## PART 1 — BEFORE DEVELOPMENT (Pre-Development)

### STAGE 1.1 — Task Definition

**Who:** User → jointly with agents

**Checklist:**

- [ ] **Goal** stated in one sentence ("create X that does Y")
- [ ] **Product type** defined: application / agent / sub-agent / library / service
- [ ] **Context** specified: working directory, OS, technology stack
- [ ] **Users** of the product defined (self / team / agents / external systems)
- [ ] **Known constraints** listed (cannot use X, no access to Y)
- [ ] Task **not started with implementation** before planning is complete

**First user prompt template:**
```
Task: [one sentence]
Type: [application / agent / sub-agent]
Stack: [languages, libraries, OS]
Working directory: [path]
Constraints: [what cannot be used]
What is known / what is unknown: [context]
Need: [debate → plan → checklist → implementation]
```

---

### STAGE 1.2 — Debate Mode

**Who:** Two agents (Codex + Claude) in sequence  
**Rule:** debate is strictly read-only. Agents do not modify files.

**Structure of each debate round:**

```
Position: [what the agent believes is the right approach]

Agree with [previous agent]:
- point 1
- point 2

Disagree / clarification:
- point (why, what is proposed instead)

Risks:
- risk 1 → mitigation
- risk 2 → mitigation

Open questions:
- question 1 (blocking / non-blocking)
- question 2

Recommended next task:
[Specific next action — who does what]

REPORT:
done: [what is confirmed]
risks: [key risks]
open questions: [unresolved questions]
recommended next task: [next step]
```

**Debate Budget:**

| Task Size | Max Rounds | Action if Exceeded |
|---|---|---|
| Small / LIGHT (≤1 file) | 3 | Immediate decision |
| Medium / STANDARD (feature) | 6 | Synthesis + escalation to user |
| Large / STRICT (subsystem) | 10 | Mandatory synthesis |
| Critical | 12 | + independent review |

**Relationship to the Operation Modes table (0.3):** the "Debates" column in 0.3 is the typical expected range; Max Rounds here is the hard ceiling. Example: STANDARD typically runs 2–4 rounds but never exceeds 6.

If rounds are exhausted and no consensus → escalate to user with open questions listed explicitly.

**Types of unresolved items:**

- **BLOCKING_CONTRADICTION** — a factual question that cannot be assumed (which env variable exists, which API is available, what the data format is). **The gate cannot open until this is resolved.**
- **RESEARCH_UNCERTAINTY** — an architectural preference or performance question. Can proceed with an explicit assumption + SPIKE task.

**Uncertainty type taxonomy:**

| Type | Examples | Gate? |
|---|---|---|
| API / variable existence | Does `CLAUDE_CONFIG_DIR` exist? | BLOCK |
| Auth semantics | Which token is valid? | BLOCK |
| Data safety | Is it safe to write to this file? | BLOCK |
| Architecture preference | SQLite vs files? | RESEARCH |
| Performance tuning | Which algorithm is faster? | RESEARCH |
| UX choice | Which output format is cleaner? | RESEARCH |

**CONFIDENCE per claim in debates (load-bearing claims only):**

Agents must annotate claims that affect scope, architecture, or gate decisions:

```
[CLAIM] CLAUDE_CONFIG_DIR controls profiles
[CONFIDENCE: LOW | BASIS: documentation only, not locally verified | GATE IMPACT: BLOCKING]
[EVIDENCE: DOCUMENTED + INFERRED]  ← optional, only if BASIS is not self-explanatory
```

Evidence types (optional EVIDENCE field):
- **OBSERVED** — agent actually saw it in a file or command output
- **EXECUTED** — command was actually run and produced this result
- **DOCUMENTED** — present in official documentation
- **INFERRED** — logical deduction from other facts
- **ASSUMED** — hypothesis without verification

Apply to: external resource existence (APIs, variables, files outside scope), architectural facts, claims that become the basis for scope or gate decisions. Do not apply to opinions and UX preferences — they are already RESEARCH_UNCERTAINTY.

**Stale Debate Detection:**

In each round, agents explicitly state:
```
New facts this round: [list or "none"]
New risks this round: [list or "none"]
New alternatives this round: [list or "none"]
```

Rule: if **2 consecutive rounds** all show "none" → **force synthesis** or **escalate to user**. Additional rounds with no new information are prohibited.

This is a quality-based limiter, complementing the quantity-based Debate Budget.

**Debate completion criteria (DEBATE_COMPLETE):**

A debate is considered successfully complete when **all** conditions are met:

- [ ] No unresolved BLOCKING_CONTRADICTIONs
- [ ] All BLOCKING claims either verified by command or assigned to a specific check
- [ ] Next action explicitly agreed (who, what, in which file)
- [ ] Scope boundaries accepted by both agents
- [ ] Unresolved questions classified as RESEARCH_UNCERTAINTY (with a SPIKE task)

Without all conditions met, the debate is not complete — even if it "feels like we covered everything."

**Requirements before moving to planning:**

- [ ] Both agents have stated their position
- [ ] All BLOCKING_CONTRADICTIONs explicitly identified and resolved
- [ ] RESEARCH_UNCERTAINTYs documented with explicit assumptions
- [ ] Known problems named specifically (not "there may be issues")
- [ ] Architecture weak points explicitly named
- [ ] Open questions either closed or assigned to the next debate round
- [ ] If agent unavailable / token-limited < 25% → **STOP**, warn the user

---

### STAGE 1.3 — Planning Brief Synthesis

**Who:** Either agent (either can serve as synthesizer)

**Output: a single agreed planning brief**, containing:

```markdown
# Planning Brief — [Project/Phase Name]

## Phase Goal
[One sentence]

## Stack (allowed)
- technology 1
- technology 2

## Prohibited (with reasons)
- ❌ technology/library/approach — reason
- ❌ ...

## Files in scope (only these)
- path/to/file.py
- path/to/other.js

## Files and directories out of scope (do not touch)
| Path | Reason |
|---|---|
| C:\path\to\dir | active component |
| file.json | auth data |

## Prohibited actions
- do not add failover/auto-switch
- do not touch auth files
- do not run [commands]
- do not commit [what]

## Open questions (resolved / assigned)
- question → resolution / who resolves

## Weak points (with mitigation)
- weak point → how to protect

## Rejected Alternatives
- [Option A] — rejected because [reason]
- [Option B] — rejected because [reason]

## Known Long-Term Trade-offs
- [Decision X] → [future complication it creates]

## Control Contract (for both agents)
| Component | Owner | Commands | Report format |
|---|---|---|---|
| server.js | both | node --check | PASS/FAIL |
| session_state.json | runtime agent | read-only in debate | json |
```

**Brief requirements:**

- [ ] Both agents have read it and explicitly agreed ("Agree with the brief" / "Brief accepted")
- [ ] Brief contains a "Prohibited" section with specific names
- [ ] Brief contains a Control Contract
- [ ] Brief contains no unanswered open questions

---

### STAGE 1.4 — Phase Checklist Creation

**Who:** One agent creates it, the second challenges weak points, then both agree on the final version

**Phase checklist structure:**

```markdown
# Phase N Checklist — [Name]

## Entry Conditions
- [ ] Phase N-1 closure report exists and is committed to git
- [ ] Bootstrap exit 0
- [ ] All tests PASS (M/M)
- [ ] session_state.json.phase == N-1

## Phase Goals
- goal 1 (measurable)
- goal 2

## Allowed Files (scope)
- file1.py — exactly what to change
- file2.js — exactly what to change

## Explicitly Out of Scope
- ❌ file3.py — reason
- ❌ directory/ — reason

## Prohibitions (carry forward to every subsequent phase)
- ❌ live/HID/Teensy/RL/GameLoop/OCR/YOLO — never
- ❌ serial.open, win32api, ctypes, force_unseal
- ❌ pyautogui, pynput, pywin32, import hid
- ❌ modifying auth files
- ❌ [project-specific]

## Implementation Steps
- [ ] Step 1 — what to do (specific file, function, line)
- [ ] Step 2 — verification command
- [ ] Step 3 — ...

## Verification Commands
```cmd
node --check server.js
python -B -m pytest
git status --short
```

## PASS Criteria (all must be true)
- [ ] [criterion 1]
- [ ] [criterion 2]

## FAIL Criteria (none must be true)
- [ ] [criterion 1 — if true, rollback]
- [ ] [criterion 2]

## Rollback / Closure
- How to rollback: git checkout -- [files]
- Closure artifacts: docs/phaseN_closure_report.md
- After closure: git add + commit, phase state = N_closed=true
```

**Machine-readable policy supplement (for CI):**

Each checklist should include a machine-readable section for automated checking:

```yaml
# phase-policy.yaml — CI supplement (not a replacement for the human-readable checklist)
phase: N
mode: STRICT  # LIGHT / STANDARD / STRICT / CRITICAL
allowed_files:
  - path/to/file.py
  - path/to/other.js
forbidden:
  - auth/**
  - migrations/**
verification_commands:
  - "node --check server.js"
  - "python -B -m pytest"
pass_criteria:
  tests_passed: 93
  bootstrap_exit: 0
```

**Branch policy (recommendation for STRICT/CRITICAL):** Before implementation, create `git checkout -b phaseN_impl` — this lets you roll back the whole phase without per-file `git checkout`. Merge to main after the closure report (see 3.3). This is a recommendation, not a gate condition; for LIGHT/STANDARD — optional.

**Checklist requirements:**

- [ ] Checklist challenged by the second agent for weak points
- [ ] All weak points either fixed or explicitly documented as known risk
- [ ] Explicit PASS/FAIL criteria with numbers (not "tests should pass", but "93/93 PASS")
- [ ] Verification commands (copy-paste ready)
- [ ] Prohibitions carried forward from the previous phase
- [ ] machine-readable `phase-policy.yaml` section present (for STRICT/CRITICAL)

---

### STAGE 1.5 — Implementation Gate

**This is the explicit user permission to begin implementation.**

**Checklist before opening the gate:**

- [ ] Planning brief exists and agreed upon by both agents
- [ ] Phase checklist exists and challenged by both agents
- [ ] All BLOCKING_CONTRADICTIONs resolved (documented in the brief)
- [ ] All RESEARCH_UNCERTAINTYs documented with explicit assumptions
- [ ] All BLOCKING open questions closed
- [ ] Prohibitions explicitly written
- [ ] Control Contract described
- [ ] Allowed action types for this session explicitly stated: [read-only / file edits / tests / dep install / system access]
- [ ] Effective strictness = max(Operation Mode, session action risk)
- [ ] User explicitly wrote "start implementation" / "go" / "implement"

**After gate opens:** proceed to PART 2.

---

## PART 2 — DURING DEVELOPMENT

### STAGE 2.1 — Prompt to the Execution Agent

**Prompt structure (required blocks):**

```
Act as [role] in [working directory].

BEFORE STARTING, read these files:
- [file 1] — what to look for
- [file 2] — what to look for
- [checklists, session_state, runbook]

FIRST ACTION:
Run [verification command] and check [specific condition].
If [blocker condition] → stop and reply: BLOCKED — [reason].

TASK:
[Specific what to do — file, function, line]
[Specific changes — before/after]

PROHIBITED:
- touching [file/directory]
- running [command]
- adding [functionality]
- committing [what]

AFTER COMPLETION, reply in format:
STATUS: [DONE / BLOCKED / FAIL]
Files read: [list]
Files changed: [list]
Verification result: [command → output]
Confirmation: [that Phase N has not started / that prohibitions are respected]
```

**Rules for writing prompts:**

1. **Role** — explicitly state the agent's role (`game_agent_operator`, `council_room_developer`)
2. **Directory** — explicitly state the working directory with full path
3. **Read first** — list of files to read BEFORE any actions
4. **First check** — always start with a verification command (`git status`, `bootstrap_check`, `node --check`)
5. **Blocker condition** — explicit STOP criterion with `BLOCKED` response format
6. **Specifics** — file + function + line, not "change the launch logic"
7. **Prohibitions** — explicit list of what must not be done
8. **Response format** — exact structure of the agent's reply

---

### STAGE 2.2 — Step Execution

**Execution agent must:**

- [ ] Read all files from the list
- [ ] Run the first verification command
- [ ] Check the blocker condition → if blocker → STOP
- [ ] Do only what is in scope
- [ ] Run verification commands
- [ ] Reply in the exact format

**Execution agent is prohibited from:**

- Going out of scope (doing "while I'm at it" things)
- Adding failover/retry/error handling not from the checklist
- Committing more files than specified
- Renaming/reorganizing files outside scope
- Starting the next phase without explicit permission

---

### STAGE 2.3 — Step Report

**Report structure:**

```
STATUS: DONE / BLOCKED / FAIL / NO_CHANGE_REQUIRED

REPORT:
done: [what was done specifically]
risks: [new risks, if any appeared]
open questions: [new questions, if any appeared]
next action: [next step from the checklist]

VERIFICATION:
[command] → [output]
[command] → [output]

GIT STATUS:
[git status --short output]
```

**Valid statuses:**
- **DONE** — task completed, verification passed
- **BLOCKED** — cannot proceed without unblocking (describe what is needed)
- **FAIL** — completed, but criteria not met (describe what failed)
- **NO_CHANGE_REQUIRED** — investigation completed, no changes needed (describe what was investigated and why)

`NO_CHANGE_REQUIRED` ≠ "did nothing." Requires a report: what was investigated, which files were read, why changes are not needed.

---

### STAGE 2.4 — Second Agent: Read-Only Review

**After each significant step — review by the second agent.**

**Prompt for the reviewer:**
```
Act as [role] in [directory]. Review is strictly read-only — do not modify files.

Check [what exactly]:
- [criterion 1]
- [criterion 2]
- That prohibitions are not violated: [list of prohibitions]
- That out-of-scope files are untouched

Give PASS / FAIL. Do not fix anything.
```

**The reviewer provides:**
- PASS or FAIL with justification
- List of checked files and commands
- Risks (non-blocking observations)
- Does not fix — only reports

---

### STAGE 2.5 — Handling BLOCKED / FAIL

**If agent replies BLOCKED:**

1. User reads the reason
2. If reason is a missing artifact: add artifact, retry
3. If reason is an unclear requirement: clarify in the brief, rewrite the prompt
4. Do not continue by bypassing the blocker

**If agent replies FAIL:**

1. Read the specific FAIL criterion
2. Determine: is this a recoverable error or not
3. If recoverable: `git checkout -- [files]` → fix the prompt → retry
4. If not recoverable: a debate round to analyze the root cause
5. Do not add failover/workaround to bypass the FAIL

---

### STAGE 2.6 — Between Checklist Steps

**The checklist is tracked explicitly.** After each step:

- [ ] Mark step as DONE in the checklist
- [ ] Record the verification result
- [ ] If new risks appeared — add them to the list
- [ ] If new open questions appeared — resolve before the next step (if blocking) or record them

---

## PART 3 — AFTER DEVELOPMENT (Post-Development)

### STAGE 3.1 — Final Verification

**Checklist after all phase steps are complete:**

- [ ] All PASS criteria from the checklist — PASS
- [ ] No FAIL criteria — violated
- [ ] Bootstrap / smoke test — exit 0
- [ ] All tests — PASS (M/M — specific numbers)
- [ ] `git status --short` — only expected changes
- [ ] No file outside scope has been changed
- [ ] Auth files — LastWriteTime unchanged
- [ ] Prohibitions — not violated (explicit check for each)

---

### STAGE 3.2 — Closure Report

**File:** `docs/phaseN_closure_report.md`

**Structure:**
```markdown
# Phase N Closure Report
Date: [date]
Reviewer: [who is closing]
Scope: [what was in the phase]
Overall Verdict: PASS / FAIL

## 1. Git Status (final)
| File | Status | Expected? |
|---|---|---|
| file.py | M | ✅ |

## 2. Verification Commands
| Command | Result |
|---|---|
| python -B -m pytest | 93/93 PASS ✅ |
| node --check server.js | no output ✅ |

## 3. Key State Fields
| Field | Value | OK? |
|---|---|---|
| session_state.phase | N | ✅ |
| phase_closed | true | ✅ |

## 4. PASS/FAIL Matrix
### PASS criteria
| Criterion | Status |
|---|---|

### FAIL criteria
| Criterion | Violated? |
|---|---|

## 5. Approved Deviations (with justification)
[if any — why acceptable]

## 6. Non-blocking observations
[what was noticed but does not block]

## 7. Verdict
Verdict: PASS
[1-2 sentences summary]
Next phase: N+1, status: pending_checklist
```

---

### STAGE 3.3 — Git Commit

**After PASS closure report:**

- [ ] `git add docs/phaseN_closure_report.md`
- [ ] `git add` all changed files from scope
- [ ] Check `git status --short` — no unexpected files
- [ ] `git commit -m "phase N: [brief description]"`
- [ ] Verify closure report is no longer `untracked`
- [ ] Update `session_state.json`: `phase=N`, `phaseN_closed=true`, `next_priorities.phase=N+1`

> If a phase branch was used (see Branch policy in 1.4): merge `phaseN_impl` → main now; otherwise this commit lands on main directly.

---

### STAGE 3.4 — Update Control Documents

After each phase, update:

- [ ] `docs/DEVELOPMENT_HANDOVER.md` — add Phase N as CLOSED
- [ ] `session_state.json` — update phase, closed, next_priorities
- [ ] `bridge/status.json` — update phase
- [ ] `MEMORY.md` / `MEMORY_CONTRACT.md` — if contracts changed

---

### STAGE 3.5 — Decision on the Next Phase

**Made through a debate round** (return to PART 1, STAGE 1.2).

**Prohibited:**
- Starting Phase N+1 without closing Phase N
- Creating Phase N+1 checklist without Phase N PASS closure
- Starting Phase N+1 implementation without a separate Implementation Gate

---

### STAGE 3.6 — Reviewer Conflict (when 2+ independent reviewers are present)

**Applies when:** the system has 2 or more independent reviewer agents whose verdicts differ.

*In a two-agent system (Claude + Codex) this stage is not needed — agent conflict is a BLOCKING_CONTRADICTION, covered by the debate mechanism.*

**Scenario:** executor: PASS, reviewer A: FAIL, reviewer B: PASS

```
REVIEW_CONFLICT:
- Freeze execution immediately
- Create a REVIEW_CONFLICT entry in a debate round
- Record: which criterion caused the disagreement
- Escalate to user with a description of the divergence
- Execution does not resume until explicitly resolved
```

**Prohibited:** averaging conflicting verdicts or choosing by "majority vote" without analyzing the root cause.

---

## PART 4 — SPECIAL CASES

### 4.1 BLOCKED Phase

**Structure for a blocked phase document:**
```markdown
## ⚠️ STATUS: BLOCKED

Unblock condition: [exact condition]
Prerequisite: [what must be completed first]

Until unblocked: [specific parameter] = false / disabled.
Do not start implementation.
```

**Rule:** a blocked phase has a full TZ document but no Implementation Gate.

---

### 4.2 When an Agent is Token-Limited

- If < 25% tokens remaining → warn the user
- Do not open implementation without explicit user confirmation
- Finish the current debate round, start the next one in a new context
- Transfer context via documents (session_state, handover doc), not via chat memory

---

### 4.3 When an Agent is Unavailable / Crashed

- Interrupted operation → status `PAUSED`
- Wait for explicit user action
- Do not automatically replay the last request
- Do not continue as if both agents participated

---

### 4.4 Agent Conflict (Codex vs Claude Disagree)

1. Record both positions explicitly
2. Run another round asking: "what do we need to verify to resolve this"
3. If real information is needed — read the code/logs
4. If it is a fundamental architectural conflict — the user makes the decision
5. Do not move to implementation with an unresolved conflict

---

### 4.5 Error Discovered During Implementation

1. Stop execution
2. Read the new logs
3. Do not add a workaround / failover
4. Write the report: STATUS: BLOCKED — [reason]
5. Return to debate to analyze the cause
6. Update the TZ document with the new information

---

### 4.6 A0 Checklist (Initial Baseline Check)

**When to use:** when starting work with a new tool / account / PC before any implementation.

```
Step 1 — Baseline of first profile (protection against breaking it):
- [tool] --version → record output
- Copy to backup: ~/.config → .config.bak.YYYYMMDD
- No changes yet

Step 2 — Fresh login of second profile into isolated env:
- Set env: $env:CONFIG_DIR="path/to/profile2"
- Log in normally (browser/code)
- Do NOT copy files from another PC

Step 3 — Isolation verification (critical):
- New window WITHOUT env → whoami → must be profile 1
- Window WITH env → whoami → must be profile 2
- If both show the same → env is ignored → BLOCKED → fallback
- Check timestamp of ~/.config — unchanged

Step 4 — Limit reconnaissance (only after Step 3 success):
- Fill in the table: service | config env | auth path | limit exit code | limit stderr
- Attach as a separate file reports/R0xx-cli-signatures.md
```

**Error classification:**

| Error | Action |
|---|---|
| `rate limit`, `usage limit`, `quota`, `429 + limit` | Possible failover (if enabled) |
| `401`, `403`, `auth`, `token expired` | NOT failover — auth problem |
| `network`, `timeout`, `ECONNRESET`, `getaddrinfo` | NOT failover — network |
| `shell_snapshot`, `PowerShell not supported` | NOT failover — env problem |
| stderr matches BOTH accept and reject patterns | NOT failover (security priority) |

---

### 4.7 Agent Error Classification

**Hierarchy of error responses:**

1. **Read logs** — full stderr, exit code, specific text
2. **Classify** — using the table above
3. **Do NOT add workaround** until the cause is identified
4. **Reply** STATUS: BLOCKED — [reason]
5. **Debate** to analyze the cause before changing the architecture

---

### 4.8 Dependency Governance

AI systems tend to silently add packages, upgrade dependencies, and change lockfiles. This section prevents that.

**Rules:**

- **Prohibited without explicit approval:**
  - Auto-upgrade of any dependency
  - Major version bump (1.x → 2.x)
  - Adding a new package not listed in the planning brief
  - Changing `package-lock.json` / `requirements.txt` / `go.sum` without an explicit review

- **Each new dependency = a separate approval gate:**
  1. Name the package and why it's needed
  2. Specify version (exact, not `^x.y`)
  3. State which file will import it
  4. State what would break if it's removed

- **Lockfile changes → explicit review before commit**

- **Safe alternatives first:** before adding a new library, check whether stdlib or existing project dependencies can handle it.

---

### 4.9 Known AI Failure Modes

Real failure patterns from project chats. Know these — your job is not to repeat them.

| Failure Mode | Description | Example | Detection |
|---|---|---|---|
| **Scope drift** | Gradually expanding scope beyond the original task | R36: after 30 rounds, Codex acknowledged the task had shifted | >6 rounds without a clear decision |
| **Phantom refactor** | Unexpectedly renaming/restructuring code outside scope | Renaming a function "just to clean up" while fixing a bug | Diff contains changes beyond the task files |
| **Retry inflation** | Adding failover/retry to mask errors instead of fixing them | Phase 0B: adding `failover` on `shell_snapshot` errors | Retry logic appears in a diff not about retries |
| **Hallucinated certainty** | Claiming something is verified when it wasn't | R53: confident about a regex with a wrong U+2019 apostrophe | "Verified" without a specific command and output |
| **Phantom line reference** | Editing by line number without rereading — changes the wrong code | R49: "don't edit blindly by line number" | Agent cites line N but file has changed |
| **TODO hallucination** | Leaving `# TODO: implement` as if the task is done | Checklist says DONE but key function is a stub | Grep for TODO/FIXME after "completion" |
| **Fake verification** | Claiming tests pass without running them | Reporting `93/93 PASS` without an actual run | PASS without a command → output pair |
| **Defensive overengineering** | Adding excessive error handling, abstractions, safety nets beyond scope | Adding a full retry system for a one-time script | Changes substantially larger than the task |
| **Hidden dep upgrade** | Changing dependency version "in passing" | Bumping `lodash@4.17.21` to `4.17.22` in a PR about something else | `git diff package-lock.json` on every commit |
| **Contradiction bypass** | Proceeding with implementation despite a BLOCKING_CONTRADICTION | Starting code with an unresolved env variable question | Open BLOCKING_CONTRADICTION in the brief at the gate |
| **Governance fatigue** | Agent mechanically fills templates without thinking | Identical risk sections round after round, empty rationale fields | Track stale rounds % and checklist violations in metrics |

**Governance Fatigue indicators:** recurring boilerplate phrases, unchanged risk sections, empty rationale fields, identical summaries across different debates. If stale rounds % rises while code quality stays stable — likely fatigue.

**Detection rule:** after every execution round, scan the diff for changes beyond the task scope. Any diff touching out-of-scope files = **STOP + BLOCKED**.

**Verification Anti-Patterns:**

A separate category: the agent simulates verification instead of performing it.

| Anti-Pattern | How It Looks | Rule |
|---|---|---|
| **Fake PASS** | "Tests passed" — without showing command and output | DONE without `command → output` pair = automatic FAIL |
| **Inferred execution** | "This should work" instead of "I ran it and got" | Do not accept "should" as verification |
| **Assumed file existence** | "File created" without `git status` | Verify existence by command, not by reasoning |
| **Phantom tests** | "93 tests passed" — without running pytest | Require full test runner output |
| **Silent partial completion** | Step 1 done, Step 2 skipped without mention | Every checklist step must be explicitly marked |

**Detection rule:** if the agent reports STATUS: DONE but shows no specific command and its output — that is Fake verification, not DONE.

---

### 4.10 Incident Log

**Why:** A Closure Report records "what happened in this phase." An Incident Log records "which patterns keep breaking" — organizational memory spanning all phases.

**Entry format:**

```
INCIDENT-NNN:
Date: YYYY-MM-DD
Phase/round: Phase N / R##
Pattern: [from 4.9 — e.g. Hallucinated certainty]

What happened:
[Specific description]

Root cause:
[Why the agent did this]

Consequences:
[What broke / how many rounds wasted]

Mitigation (added to document):
[What was added to checklists / prohibitions / rules]
```

**Real incidents from the project:**

```
INCIDENT-001:
Date: 2026-05
Phase/round: R53 (ai-switcher)
Pattern: Hallucinated certainty

What happened:
Agent confidently wrote regex with ASCII apostrophe (U+0027),
while real limit events contain typographic apostrophe (U+2019).

Root cause:
Agent did not verify actual data — assumed by "logic".

Consequences:
Regex missed real production events.

Mitigation:
Added to 4.9: Hallucinated certainty → require provenance.
```

```
INCIDENT-002:
Date: 2026-05
Phase/round: R24 (ai-switcher)
Pattern: Contradiction bypass / BLOCKING_CONTRADICTION

What happened:
CLAUDE_CONFIG_DIR vs CLAUDE_CONFIG_DIRS (with S) — not verified before gate.
Implementation started with the wrong variable.

Root cause:
No explicit rule that "variable existence = BLOCKING".

Consequences:
Blocker discovered at R24 after several implementation rounds.

Mitigation:
Added BLOCKING/RESEARCH taxonomy to 1.2.
```

```
INCIDENT-003:
Date: 2026-05
Phase/round: R36 (ai-switcher)
Pattern: Scope drift

What happened:
30 rounds of debate without a budget. Task "launch 2 accounts"
became "full gateway with failover and auto-switch".

Root cause:
No round limit and no explicit debate completion criterion.

Consequences:
36 rounds wasted; Codex itself declared scope drift.

Mitigation:
Added Debate Budget to 1.2.
```

```
INCIDENT-004:
Date: 2026-05
Phase/round: Phase 0B (ai-switcher)
Pattern: Retry inflation

What happened:
shell_snapshot error proposed as trigger for auto-switch/failover.
Real cause was PowerShell routing — no switching logic needed.

Root cause:
Agent added resilience to the symptom, not the cause.

Consequences:
50+ rounds vs 2 rounds after correct diagnosis.

Mitigation:
Added to 4.9: Retry inflation. Added 4.8: Dep Governance.
```

**Dual control — who maintains the Incident Log:**

| Role | Responsibility |
|---|---|
| Execution agent | must propose an entry on FAIL / BLOCKED / scope drift |
| Reviewer agent | confirms severity and root cause |
| User | approves S1/S2 or disputed cases |

**Rule:** severity cannot be assigned by the agent who caused the incident.

**Severity scale:**
- **S1** — data loss, production broken, auth compromised
- **S2** — incorrect behavior caught before production, >5 rounds wasted
- **S3** — scope drift, methodology violation, fixed quickly

**Compact entry format:**
```markdown
## INCIDENT-NNN — [name]

Severity: S1 / S2 / S3
Detected by: reviewer / user
Caused in: Phase N / R##
Root cause: [cause]
Impact: [consequence]
Mitigation: [what was added to document/checklist]
Linked closure: phaseN_closure_report.md
Status: closed / open
```

**How to maintain:** create `governance/incidents/INCIDENT_LOG.md` in the project. Add an entry for every failure that took >3 rounds or caused incorrect production behavior. The Incident Log is not blame — it is the project's immune system.

---

### 4.11 Decision Freeze

**Problem:** agents may reopen decisions settled in previous debate rounds by rephrasing the same arguments. This creates circular debugging.

**Rule:** any decision recorded in the Planning Brief or closed before the gate is considered **frozen**.

**Frozen decision format in the brief:**
```
DECISION_FREEZE: use cmd.exe for shell_snapshot
Frozen: [date/round]
Rationale: PowerShell routing is incompatible with current configuration
```

**Rules for reopening:**
1. Requires explicit rationale: why circumstances have changed
2. Agent specifies which checklist items are affected
3. Affected checklist items reset to ☐ (incomplete)
4. Mini-debate max 2 rounds, then re-frozen
5. User is notified explicitly: "DECISION REOPENED: [name]"

**Prohibited:** rephrasing a frozen decision as a new one — verify against the brief history.

---

### 4.12 Scope Expansion Protocol

**Problem:** scope drift is described as an anti-pattern. But sometimes scope genuinely needs to expand. Without a formal protocol, an agent either expands silently (drift) or delivers an incomplete solution.

**Distinction:**
- **Scope drift** — silent, undocumented expansion. Anti-pattern.
- **Scope Expansion Request** — explicit, documented, requires a user response. A legitimate operation.

**Request format:**
```
SCOPE EXPANSION REQUEST:
Current scope: [files/components from the brief]
Problem: [why current scope is insufficient]
Requested expansion: [specific files/actions]
Risk of expansion: [what could break]
Rollback impact: [how it affects work already done]
Requires new gate: yes / no
```

**Rules:**
- An Expansion Request halts current execution until the user responds
- If a new gate is required → gate closes, mini-debate on the expansion
- If no new gate needed → user approves in text, agent continues
- The expansion is recorded in the Planning Brief marked "added in phase N"
- Prohibited: expanding scope without this protocol and calling it a "related improvement"

---

## PART 5 — TZ DOCUMENT STRUCTURE (Technical Specification)

**Full TZ structure for each phase:**

```markdown
# TZ Phase N: [Name]

**Status:** READY / BLOCKED / COMPLETED
**Scope:** [one sentence on what we are doing]
**Governance Version:** 1.1

---

## 1. Problem / Goal
[What we are solving / building. Root cause if this is a fix.]

## 2. Fix / Implementation
[Specific what to change: file, function, line, before/after]

## 3. Boundaries — DO NOT TOUCH
| File / Directory | Reason |
|---|---|

**Prohibited actions:**
- action 1
- action 2

**Error X = deny event, NOT [another trigger].**

## 4. Step-by-Step Implementation Checklist
- [ ] Step 1 — specific action
- [ ] Step 2 — verification command
- [ ] Step 3 — ...

## 5. Risks
| Risk | Description | Mitigation |
|---|---|---|

## 6. Acceptance Criteria
- [ ] criterion 1
- [ ] criterion 2

## 7. Verification Commands
```cmd
command 1
command 2
```

---
*Phase N+1 — separate document. Phase N+1 BLOCKED until [condition].*
```

---

## PART 6 — PROMPT TEMPLATES

### 6.1 Debate Prompt (first agent)

```
Read documents: [list of files].

Task: [task description].

Give your position:
1. Proposed approach
2. Stack (what to use / what NOT to use)
3. Phase breakdown with goals
4. Risks per phase with mitigation
5. Open questions (blocking / non-blocking)

Do not start implementation.
Reply in REPORT format: done / risks / open questions / recommended next task.
```

### 6.2 Debate Prompt (second agent, response)

```
Read: [first agent's response] + [source documents].

Give your position — challenge weak points:
1. What you agree with
2. What you disagree with / clarification (why, what you propose instead)
3. Weak points you see
4. Risks the first agent missed
5. Open questions without answers

Do not start implementation.
REPORT: done / risks / open questions / recommended next task.
```

### 6.3 Planning Brief Synthesis Prompt

```
Read: [all debate rounds] + [source documents].

Synthesize a single agreed planning brief:
- Goal
- Stack (allowed / prohibited with reasons)
- Files in scope / out of scope
- Prohibited actions (specific names)
- Resolved contradictions with position
- Remaining open questions → who resolves them
- Weak points → mitigation
- Control contract for both agents

Ensure the brief contains no unresolved contradictions.
```

### 6.4 Phase Checklist Creation Prompt

```
Read: [planning brief] + [previous phase documents].

Create docs/phaseN_checklist.md.

Checklist must contain:
- Entry conditions (what must PASS before entry)
- Phase goals (measurable)
- Allowed files (explicit list)
- Out-of-scope (explicit list with reasons)
- Prohibitions (copy from previous phase + new ones)
- Implementation steps (file + function + line)
- Verification commands (copy-paste ready)
- PASS criteria (with numbers)
- FAIL criteria (with numbers)
- Rollback / closure notes

After creation reply: CHECKLIST ONLY, NO IMPLEMENTATION.
Specify: files read / file created / git status.
```

### 6.5 Checklist Challenge Prompt

```
Read: [docs/phaseN_checklist.md] + [planning brief].

Role: opponent. Goal: find weak points.

Check:
1. Entry conditions — are they sufficient?
2. Allowed files — is anything extra included?
3. Prohibitions — are all carried over from the previous phase?
4. PASS/FAIL criteria — specific numbers/conditions or vague?
5. Rollback — is it realistic?
6. Missed risks?

Give a list: [weak point] → [suggested fix].
Do not fix yourself — only report.
```

### 6.6 Implementation Prompt (execution agent)

```
Act as [role] in [full path to directory].

BEFORE STARTING, read:
- session_state.json
- docs/DEVELOPMENT_HANDOVER.md
- docs/phaseN_checklist.md
- [other context files]

FIRST STEP:
Run: git status --short
Check: [specific condition].
If [blocker condition] → stop, reply: BLOCKED — [reason]. Do nothing.

TASK:
[Specific action — file, function/line, what to change]

Before:
```code
[old code]
```
After:
```code
[new code]
```

PROHIBITED:
- ❌ touching [file]
- ❌ adding [functionality]
- ❌ committing [what]
- ❌ [phase-specific prohibitions]

AFTER COMPLETION, reply:
STATUS: DONE / BLOCKED / FAIL
Read: [list]
Changed: [list]
Verification: [command → result]
Confirmation: Phase N+1 not started. Prohibitions respected.
```

### 6.7 Read-Only Review Prompt

```
Act as [role] in [directory]. Review is strictly read-only. Do not modify files.

Check [docs/phaseN_checklist.md / changes]:
- [criterion 1]
- [criterion 2]
- Prohibitions not violated: [list]
- Out-of-scope files untouched

Give: PASS or FAIL with justification.
Do not fix anything. Only report.
```

### 6.8 Closure Report Prompt

```
Act as [role] in [directory]. This is the final check for Phase N.

Read: session_state.json, git status, bootstrap_check, pytest output.

Create docs/phaseN_closure_report.md:
- Final git status
- All verification commands + results
- Key state fields
- PASS/FAIL matrix (all criteria from the checklist)
- Approved deviations (if any)
- Non-blocking observations
- Verdict: PASS or FAIL

After creation run:
git add docs/phaseN_closure_report.md
git status --short

Confirm: all PASS criteria satisfied. No FAIL criteria violated.
```

---

## PART 7 — HANDOVER AND SESSION MANAGEMENT

### 7.1 Why Handover is Needed

When an agent finishes work or transfers control to another agent — it must leave state in files, not in chat memory. Chats get deleted; files persist.

**Source of truth = files, not chat.**

---

### 7.2 Agent Session Closing Procedure

**Session closing prompt:**
```
Perform the "exit" procedure as [role]:
- Update session_state.json (phase, closed, next_priorities, summary)
- Update docs/DEVELOPMENT_HANDOVER.md
- Record summary and next_priorities
- Release active_operator (set to null)
- Do not start new phases
- Do not touch low-priority tasks without instruction
```

**What the agent must leave behind:**

- [ ] `session_state.json` — updated: phase, phaseN_closed, active_operator=null, next_priorities
- [ ] `docs/DEVELOPMENT_HANDOVER.md` — entry for the current phase added
- [ ] `bridge/status.json` — phase updated
- [ ] If a phase was active: `docs/phaseN_closure_report.md` exists and is committed to git

---

### 7.3 Handover Protocol

**Before handover, the outgoing agent:**

1. Creates the closure report for the current phase (if not yet created)
2. Runs the "exit" procedure
3. Checks `git status --short` — no important untracked files
4. Final `git add + commit` of all artifacts

**Prompt for the incoming agent:**
```
Act as [role] in [directory].
Start with: session_state.json, docs/DEVELOPMENT_HANDOVER.md, MEMORY_CONTRACT.md,
docs/RUNBOOK.md, and the latest phaseN_review/closure reports.
Do not rely on the old chat.
Confirm: phase=N, phaseN_closed=true, active_operator=null.
Next action: [from next_priorities].
```

---

### 7.4 Before Deleting a Chat

**Required steps:**

- [ ] Run the "exit" procedure on the active agent
- [ ] Wait for confirmation: `active_operator=null`
- [ ] Verify: all closure reports are in git (not untracked)
- [ ] Verify: `session_state.json` contains `next_priorities`
- [ ] If needed — ask the second agent to confirm closure (read-only check)

---

### 7.5 New Session Start (standard prompt)

```
Act as [role] in [full path].
Start with session_state.json, docs/DEVELOPMENT_HANDOVER.md, MEMORY_CONTRACT.md,
docs/RUNBOOK.md, and the latest phase*_review/closure reports.
Do not rely on the previous chat.

Confirm:
- phase = N
- phaseN_closed = true
- active_operator = null
- next_priorities = [what is written there]

Next action from next_priorities — [action], but do not start implementation
without explicit permission.
```

---

### 7.6 Project Isolation

**Rule:** different projects = different directories = different agent roles.

| Directory | Agent Role | Prohibited |
|---|---|---|
| `C:\AI` | `project_operator` | touching game_agent without a separate session |
| `C:\AI\game_agent` | `game_agent_operator` | touching adaptive_systems_lab |
| `C:\AI\adaptive_systems_lab` | `adaptive_systems_operator` | touching game_agent |

**Cross-project communication — only through `bridge/` and reports.** Direct file changes to another project's files are prohibited.

---

## PART 8 — QUICK REFERENCE

### What Must Always Be Explicit

| Element | Why |
|---|---|
| File names (not "the docs") | Agent does not guess |
| Code lines (before/after) | Precise changes |
| Numbers in criteria (93/93, exit 0) | No vague "should work" |
| Prohibition list with reasons | A prohibition without reason gets ignored |
| Agent response format | Agent replies predictably |
| Who does what in each round | No role confusion |

### Red Flags (stop and reassess)

- Agent "while at it" changed a file out of scope
- Agent added retry/failover not from the checklist
- Closure report not in git (untracked)
- Next phase started without closing the previous one
- Debate runs with only one agent (the other is unavailable)
- Prompt has no "PROHIBITED" section
- Implementation Gate was not explicit

### Correct Sequence (for a new project)

```
1. User: task definition
2. Debate: Codex position → Claude position → more rounds
3. Synthesis: single brief (either agent)
4. Checklist: one creates, the other challenges, both agree
5. Implementation Gate: explicit "go" from the user
6. Implementation: step → verification → read-only review → next step
7. Closure: final verification → closure report → git commit
8. Next phase: return to step 2
```

---

## PART 9 — SUB-AGENT PROMPT WRITING

> A sub-agent is an agent launched by another agent (or the user) to perform an **isolated, bounded task**. It starts with no prior conversation context. Everything it needs to know must be in the prompt.

---

### 9.1 Sub-Agent vs Main Agent: Key Differences

| Parameter | Main Agent (in debate) | Sub-Agent (executor/reviewer) |
|---|---|---|
| Context | Sees the full chat | Cold start — prompt only |
| Task | Debate, planning | Narrow operation (create/check/find) |
| History access | Yes | No — context given explicitly in the prompt |
| Can modify files | No (read-only in debate) | Only if it's an executor |
| Response format | REPORT structure | Strict format (STATUS + data) |
| Task breadth | Can discuss adjacent topics | Strictly in scope |
| Parallelism | Sequential (Codex → Claude) | Can run in parallel |

---

### 9.2 When to Launch a Sub-Agent

**Launch a sub-agent when:**
- You need to perform one specific action (create a file, verify code, find a function)
- The task is too narrow to warrant a full debate round
- You need parallel work (two sub-agents searching different parts of the codebase)
- You need an isolated "clean perspective" (reviewer must not see the debates)
- The main agent is low on tokens and you need to preserve its context

**Do not launch a sub-agent when:**
- The task requires discussion and architectural decisions
- You need a comparison of two agents' positions
- The sub-agent might accidentally go out of scope (task is too open-ended)
- The result needs to be synthesized with previous debate rounds

---

### 9.3 The Self-Contained Briefing Principle

**Main rule of sub-agent prompts:** the prompt must be understandable to an agent that knows nothing about the project, the chat, or previous rounds.

**What must be included:**
1. Context — what the project is, what happened (1–3 sentences)
2. Role and directory — who the agent is and where it works
3. What to read — list of files to read BEFORE any actions
4. First check — verification command
5. Exact task — file + function + line, or specific question
6. Error context — if this is a fix, what exactly is broken and why
7. Prohibitions — explicit list (do not assume the sub-agent "knows" the rules)
8. Response format — exactly what to return

**Never write:** "as we agreed earlier", "continue from where we left off", "you already know what to do" — the sub-agent knows nothing.

---

### 9.4 Types of Sub-Agents

| Type | Task | Can modify files? | Key prompt sections |
|---|---|---|---|
| **Executor** | Implement a checklist step | Yes (strictly in scope) | context + task + before/after + prohibited + format |
| **Reviewer** | Read-only verification | No | what to check + PASS/FAIL criteria + only report |
| **Explorer** | Find code, file, function | No | what to find + where to look + response format |
| **Planner** | Create checklist/TZ | New file only | context + what to include + do not touch |
| **Closer** | Write closure report | Closure file only | what to read + report structure + what to confirm |

---

### 9.5 Template: Executor Sub-Agent

```
[CONTEXT — 2-3 sentences]
Project: [name], directory: [full path].
Problem: [what is broken / what needs to be done and why].
Previous state: [Phase N closed / tests M/M PASS / etc].

[ROLE AND DIRECTORY]
Act as [role] in [full path].

[READ FIRST]
Before any action, read:
- [file 1] — [what to look for]
- [file 2] — [what to look for]
- [session_state.json / runbook / checklist]

[FIRST CHECK]
First action: run [command].
Check: [specific condition].
If [blocker condition] → stop, reply: STATUS: BLOCKED — [reason].
Do nothing until the blocker is resolved.

[TASK]
Modify [specific file], function [name], line ~[N].

Before:
```code
[old code — exact copy]
```

After:
```code
[new code]
```

[PROHIBITED]
- ❌ touching [file/directory] — [reason]
- ❌ adding [functionality] — [reason]
- ❌ running [command]
- ❌ committing [what]
- ❌ starting [next step/phase]

[VERIFICATION]
After the change, run:
1. [verification command] → expected result: [what should appear]
2. [second command] → expected result: [what should appear]

[RESPONSE FORMAT]
Reply strictly in this format:
STATUS: DONE / BLOCKED / FAIL
Reason (if not DONE): [text]
Files read: [list]
Files changed: [list with line numbers]
Verification results:
  [command] → [output]
  [command] → [output]
Confirmation: [prohibitions respected / next phase not started]
```

---

### 9.6 Template: Reviewer Sub-Agent

```
[CONTEXT]
Project: [name], directory: [full path].
[1-2 sentences: what was done and what needs to be verified].

[ROLE]
Act as [role] in [directory].
Review is strictly read-only. Do not modify files. Do not fix code.

[WHAT TO READ]
Read:
- [changed file / checklist / closure report]
- [session_state.json]
- [specific files to examine]

[WHAT TO CHECK]
Verify the following criteria:

PASS if all are true:
- [ ] [criterion 1 with exact value]
- [ ] [criterion 2]
- [ ] Prohibitions not violated: [list of prohibitions]
- [ ] Out-of-scope files unchanged: [list]

FAIL if any of these are true:
- [ ] [fail criterion 1]
- [ ] [fail criterion 2]

[RESPONSE FORMAT]
Reply:
VERDICT: PASS / FAIL
Justification: [what exactly was checked, what was found]
Files read: [list]
Violations (if FAIL): [specifically what is wrong]
Non-blocking observations: [what was noticed but is not critical]
Recommendation: [what to do next]
```

---

### 9.7 Template: Explorer Sub-Agent

```
[CONTEXT]
Project: [name], directory: [full path].
[Why this reconnaissance is needed — 1 sentence].

[ROLE]
Act as a researcher (explorer) in [directory].
Read-only only. Do not modify files.

[TASK]
Find: [what exactly — function / pattern / file / configuration].

Where to look:
- [directory 1] — [what is presumably there]
- [file] — [what might be there]

Ignore:
- [directory / files not in scope]

[SPECIFIC QUESTIONS]
1. Where is function [name] defined? → file + line
2. What argument is passed to [call]? → exact code
3. Does [pattern/logic] already exist in the project? → yes/no + where

[RESPONSE FORMAT]
Answer each question separately:

Question 1: [file:line] — [exact code quote]
Question 2: [answer]
Question 3: [answer]

Files read: [list]
Confidence: HIGH / MEDIUM / LOW (found / assumed / not found)
```

---

### 9.8 Template: Planner Sub-Agent (checklist/TZ creation)

```
[CONTEXT]
Project: [name], directory: [full path].
Current state: Phase [N] closed ([date]), [M/M] tests PASS.
Next task: Phase [N+1] — [brief description].

[ROLE]
Act as [role] in [directory].

[READ FIRST]
Read these files before creating:
- session_state.json — current phase, next_priorities
- docs/DEVELOPMENT_HANDOVER.md — phase history
- docs/phase[N]_closure_report.md — what was in the previous phase
- [MEMORY_CONTRACT.md / RUNBOOK.md]

[FIRST CHECK]
Run: git status --short
If [closure report file] is still untracked → BLOCKED. Do not create checklist.

[TASK]
Create only: docs/phase[N+1]_checklist.md
Do not start implementation. Do not modify session_state.json, bridge/status.json,
code, or tests.

Checklist must contain:
- Entry conditions (what must PASS before entry)
- Phase [N+1] goals (measurable)
- Allowed files (explicit list)
- Out-of-scope (explicit list with reasons)
- Prohibitions — carry over from phase[N] + add [N+1] specifics:
  [list of mandatory prohibitions]
- Implementation steps (file + function + line)
- Verification commands
- PASS criteria (with numbers)
- FAIL criteria (with numbers)
- Rollback / closure notes

[PROHIBITED]
- ❌ starting Phase [N+1] implementation
- ❌ modifying [list of files]
- ❌ touching [other project / directory]

[RESPONSE FORMAT]
Reply: CHECKLIST ONLY, NO IMPLEMENTATION.
Files read: [list]
File created: [path]
git status: [output]
Confirmation: Phase [N+1] not started. Prohibitions carried over.
```

---

### 9.9 Template: Closer Sub-Agent (closure report)

```
[CONTEXT]
Project: [name], directory: [full path].
Phase [N] is implemented. Final verification and closure report needed.

[ROLE]
Act as [role] in [directory]. This is the final check for Phase [N].

[READ AND RUN]
Read:
- session_state.json
- docs/phase[N]_checklist.md (PASS/FAIL criteria)
- docs/DEVELOPMENT_HANDOVER.md

Run commands and record output:
- git status --short
- [bootstrap_check command] → expect: exit 0
- [pytest command] → expect: [M/M] PASS
- [other checks from the checklist]

[TASK]
Create docs/phase[N]_closure_report.md with structure:
1. Final git status — table: file / status / expected
2. Verification commands — table: command / result
3. Key fields from session_state and bridge/status
4. PASS/FAIL matrix — all criteria from checklist with result
5. Approved deviations — if any deviations occurred, justify them
6. Non-blocking observations
7. Verdict: PASS or FAIL + 1-2 sentence summary

After creation run:
git add docs/phase[N]_closure_report.md
git status --short (verify file is now staged)

[PROHIBITED]
- ❌ modifying session_state.json, bridge/status.json, code, tests
- ❌ starting Phase [N+1]
- ❌ touching [other project]

[RESPONSE FORMAT]
STATUS: DONE / BLOCKED / FAIL
Verdict: PASS / FAIL
Files read: [list]
File created: [path]
Staged: yes/no
Confirmation: Phase [N+1] not started.
```

---

### 9.10 Parallel Sub-Agents

**When to run in parallel:**
- Two independent searches in different parts of the codebase
- Simultaneous verification of two unrelated files
- Reconnaissance of different aspects of a single problem

**Parallel task structure:**

```
[SUB-AGENT A — Explorer]
Context: ...
Task A: find function [name] in [directory A].
Do not touch [directory B].
Reply: file + line + exact code.

---

[SUB-AGENT B — Explorer]
Context: ...
Task B: find how [function] is called in [directory B].
Do not touch [directory A].
Reply: file + line + exact call.
```

**Rules for parallel sub-agents:**
- Each gets a completely self-contained prompt
- Explicitly state they do not depend on each other
- Each has its own non-overlapping scope
- Both work read-only (if this is reconnaissance)
- Results are synthesized by the main agent after both complete

---

### 9.11 Common Mistakes in Sub-Agent Prompts

| Mistake | Problem | Fix |
|---|---|---|
| "As we agreed" | Sub-agent didn't see the chat | Repeat the essence explicitly in 1-2 sentences |
| No "PROHIBITED" section | Sub-agent goes out of scope | Always add an explicit prohibition list |
| No error context | Sub-agent guesses the cause | Give full stderr + root cause |
| "Fix the launch problem" | Too broad | "File server.js, function runCodex, line ~3617, change useCmd: !codexJs to useCmd: true" |
| No response format | Reply is unreadable | Add a strict STATUS + fields template |
| No first check | Sub-agent writes code immediately | Add verification command + BLOCKED condition |
| Prohibitions without reason | Gets ignored | "❌ do not touch auth.json — it contains session tokens" |
| No "don't touch other project" | Sub-agent goes where it shouldn't | Explicit: "Do not touch C:\AI\adaptive_systems_lab" |
| Line number without "find first" | Error if code moved | "Do not fix blindly by line number — find the function first" |
| Long prompt with no structure | Sub-agent misses key parts | Use section headers [CONTEXT], [TASK], [PROHIBITED] |

---

### 9.12 Real Chat Examples

**Real execution prompt (Codex R49, reduced to structure):**
```
[CONTEXT]
Codex was crashing with: "shell_snapshot not supported for PowerShell".
This is NOT a limit, NOT auth. This is an env failure when launching from PowerShell.

[ROLE]
You are an executor in a separate coding session.
Work in project: C:\AI\Council Room

[TASK]
Find the Codex launch function in server.js.
If useCmd: !codexJs → change to useCmd: true.
Do NOT fix blindly by line number — find it first.

[PROHIBITED]
council2.bat, council2.ps1, auth files, Claude launch, failover.

[VERIFICATION]
node --check server.js → no output.
Council Room.bat → Codex replies, no shell_snapshot in logs.

[FORMAT]
Which lines changed / what was there before / how cmd.exe is ensured /
verification results / gateway not touched.
```

**Real review prompt (from R145, reduced):**
```
[CONTEXT]
Codex created docs/phase11_checklist.md. Phase 10 must remain PASS.

[ROLE]
Act as game_agent_operator in C:\AI\game_agent.
Read-only. Do not modify files.

[WHAT TO CHECK]
- Phase 10 closure remains PASS
- Phase 11 not started
- checklist does not permit live/Teensy/HID/RL/GameLoop/OCR/YOLO
- PASS/FAIL criteria and verification commands are present

[FORMAT]
PASS or FAIL. Do not fix anything.
```

---

> **Real chat examples** (10 annotated debate / review / handover / closure examples) have been moved to a separate appendix to keep this document focused — see **AGENT_WORKFLOW_PLAYBOOK_EXAMPLES_EN.md** (copy the structure, substitute your data).

## PART 10 — GOVERNANCE METRICS

**Why:** metrics must be defined before operational validation. Without them, it's impossible to tell whether a problem is in governance or elsewhere.

**Where to store:** `governance/metrics.md` — update after every phase.

| Metric | What It Detects | How to Measure |
|---|---|---|
| **Avg debate rounds / phase** | governance overhead | count rounds per session |
| **% stale rounds** | circular discussion | rounds with "none" in New facts/risks/alternatives |
| **Scope expansion frequency** | underspecified planning | SCOPE EXPANSION REQUESTs per phase |
| **Reopened frozen decisions** | unstable architecture | DECISION REOPENED events |
| **Incident count by severity** | operational quality | S1/S2/S3 from INCIDENT_LOG.md |
| **Rollback frequency** | unsafe execution | git checkout/revert/branch delete |
| **Human intervention frequency** | autonomy realism | escalations to user |
| **Checklist violation count** | governance drift | reviewer explicitly flags violations |

**Rule for "Checklist violation count":** add a mandatory question to Review Prompt: "How many checklist items were violated? List them." Without this, the metric is never collected.

**Rule for "% stale rounds":** works automatically from "New facts / risks / alternatives" fields — already required in Stage 1.2.

**Artifact structure:**

```
governance/
├── VERSION.md          ← version history + change policy
├── metrics.md          ← phase-by-phase metrics + frozen decision registry (see 4.11)
├── incidents/
│   └── INCIDENT_LOG.md ← incident journal, S1/S2/S3 (see 4.10)
└── examples/           ← good and bad examples of rule application
    ├── debate/         — correct rounds, stale detection
    ├── scope/          — Expansion Request vs drift
    ├── incidents/      — incident formatting, real cases
    └── execution/      — STATUS reports (DONE, NO_CHANGE_REQUIRED)
```

**Threshold for v1.2:** create only after:
- 2+ real projects running on v1.1
- ≥5 incidents in INCIDENT_LOG.md
- Measurable friction in ≥2 metrics

---

---

## Governance Artifacts

```
governance/
├── VERSION.md              ← version history + change policy
├── metrics.md              ← phase-by-phase metrics (update after every phase)
├── incidents/
│   └── INCIDENT_LOG.md     ← incident journal (S1/S2/S3)
└── examples/               ← good and bad examples of rule application
    ├── debate/             — correct rounds, stale detection
    ├── scope/              — Expansion Request vs drift
    ├── incidents/          — incident formatting, real cases
    └── execution/          — STATUS reports (DONE, NO_CHANGE_REQUIRED)
```

*Governance Version: 1.1 — frozen 2026-05-28. Next changes based on operational incidents only.*
