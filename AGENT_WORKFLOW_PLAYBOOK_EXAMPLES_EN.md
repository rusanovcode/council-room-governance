# AGENT WORKFLOW PLAYBOOK — Appendix: Real Chat Examples

[Русский](AGENT_WORKFLOW_PLAYBOOK_EXAMPLES.md) · **English**

> Companion to AGENT_WORKFLOW_PLAYBOOK_EN.md (Governance v1.1).
> Extracted from Council Room sessions: ai-switcher project (2026-05-25) and game_agent (2026-05-22).
> Use as reference — copy the structure, substitute your data.

---

### 10.1 EXAMPLE: First Debate Round (Codex, R1)

**Topic:** Using 2 Claude + Codex accounts with auto-switching on limits.

**What Codex replied to the user's task:**

```
QUESTION: What exact plans do you have: ChatGPT Plus/Pro/Team or API,
Claude Pro/Max/Team or Anthropic API? Do you want to use both accounts personally
or distribute access between people? Do you need automatic CLI account switching,
or is a separate profile/terminal per account sufficient?

My preliminary position: building an "orchestrator" that is authorized on all personal
accounts and auto-switches after limits are exhausted is not a good idea. Per OpenAI's
official Terms of Use, sharing credentials, making an account available to others,
and bypassing rate limits are prohibited.

Acceptable architecture (if policies allow): separate explicitly named profiles /
working directories / OS users for each account, manual switch confirmation, no storing
passwords and no copying cookies/session tokens.

Prohibited in this phase: automating browser login, extracting tokens from local
storage, patching CLI auth, bypassing limits, mixing personal and others' accounts,
storing secrets in plaintext.

Shared management model: status.md with the current active profile, limits, account
owner, last check time, allowed commands, and the rule "profile switch only after
explicit user confirmation".

Claude's position cannot be compared yet: his response is absent — discussion is not
ready for implementation.

REPORT:
done: risk position stated, initial acceptance criteria given.
risks: ToS violation, account bans, session leaks.
open questions: subscription types, personal/team use, acceptability of manual switching.
recommended next task: Claude Code should check official Claude Code options and propose
a safe profile scheme without bypassing limits.
```

**What is good here:** Codex immediately asked clarifying questions. Explicitly named prohibitions. Said that without Claude, implementation cannot begin. Clear REPORT block.

---

### 10.2 EXAMPLE: Claude's Response Round (R3) — Agreement + Finding Weak Points

**Topic:** Claude responds to Codex's R2 position and finds technical weak points.

```
Position: with the user's clarifications (different phone numbers, transparency within
session, Windows), I agree with Codex R2 — this is a "soft failover", not magic.

Agreement with Codex R2:
- architecture (shell-switcher, isolated .ai-switcher/ directory)
- prohibition to touch other folders in C:/AI
- auto only for a pre-approved account pair in profiles.json

Contradiction resolved: user explicitly allowed auto without --confirm — sufficient safeguard.
Different phone numbers remove the ToS risk "one person bypasses limits."

Weak points that must be closed BEFORE implementation:

1. Exact env variables not confirmed locally. CLAUDE_CONFIG_DIR and CODEX_HOME are
   assumptions based on docs, not verified facts for current CLI versions.
   Need local reconnaissance: claude --version, claude --help | grep -i config

2. Limit error signature not confirmed. Need to artificially hit the limit once and
   record stderr/exit — otherwise the switcher will catch false positives from
   network/auth errors.

3. Context transfer: when CLAUDE_CONFIG_DIR changes, session history is lost. Need to
   decide: shared --add-dir or explicit re-prompt with brief summary from handoff.md.

Phase prohibitions (fixed):
- do not touch C:/AI/game_agent, C:/AI/adaptive_systems_lab
- do not patch CLIs, do not copy tokens between profiles
- do not run two processes on the same profile simultaneously (race on auth files)
- wrapper lives only in C:/AI/ai-switcher/

Shared management contract (between Codex and Claude):
- Commands: ai-claude, ai-codex, ai-status, ai-switch <service> <profile>
- Files: profiles.json, active.json, limits.ndjson, handoff.md
- Switch rule: ONLY on whitelisted limit-pattern match + non-zero exit

REPORT:
done: ToS risk reassessed downward (different numbers = two real users), agreement on
      architecture, auto vs manual contradiction resolved.
risks: env/exit codes not confirmed locally, loss of Claude Code history on config dir switch.
open questions: exact limit error signatures for current CLI versions.
next task: Codex confirms that phase 0 "local reconnaissance" is required before checklist.
           Do not start implementation.
```

**What is good here:** Explicit "agree/disagree". Found 3 specific weak points with explanation of why they are dangerous. Fixed the Management Contract. Prohibitions in an explicit block.

---

### 10.3 EXAMPLE: Codex Detects Scope Drift (R36)

**Situation:** After 30+ rounds, Codex noticed that tasks had gotten mixed together.

```
Position: after the first 30 messages we lost sight of the fact that the current task
was not "fix Codex at any cost" but to separate the temporary launch of the second
set of accounts from the future local gateway/failover.

I agree with Claude R35 only on the narrow part: the runCodexCLI fix via cmd.exe is
needed because shell_snapshot for PowerShell has nothing to do with limits.

What we actually missed:
1. council2.bat is an A0 workaround, not a failover architecture.
2. Claude limit must be detected not from stderr but from JSONL isApiErrorMessage:true.
3. The Codex PowerShell error must be a deny event, not a reason to switch accounts.
4. All projects need projects.policy.json and runtime ai-policy commands.
5. Cannot build auto-switch without profiles.json, active.json, locks/, audit.ndjson.
6. codex.failoverEnabled=false until a confirmed Codex limit sample exists.

Prohibitions for this phase:
- do not touch auth files
- do not copy sessions
- do not enable failover
- do not modify council2.bat/council2.ps1
- do not switch on shell/auth/network/timeout

REPORT:
done: identified that the current cmd.exe fix only solves the launch, not gateway/failover.
risks: mixing these tasks could accidentally enable false auto-switch.
open questions: does a real Codex positive limit sample exist?
recommended next task: first fix Codex launch via cmd.exe; leave failover as a separate phase.
```

**What is good here:** Agent explicitly said "we missed this." Separated the tasks. Did not continue in the wrong direction. Recorded a numbered list of "what was missed."

---

### 10.4 EXAMPLE: A0 Checklist from Claude (R19) — Baseline Reconnaissance

**Situation:** Before implementation, real environment data must be collected.

```
QUESTION: Is A0 already done (fresh login of second accounts) — yes/no?

Short A0-checklist (no code):

Step 1 — Baseline of first profile (protection):
- claude --version → record output
- claude --help | findstr -i "config dir env" → record
- codex --version, codex --help | findstr -i "config home env"
- Copy to backup: C:/Users/<user>/.claude/ → .claude.bak.YYYYMMDD

Step 2 — Fresh login of second profile into isolated env:
- PowerShell: $env:CLAUDE_CONFIG_DIR="C:/AI/ai-switcher/auth/claude-acc2"; claude
  → log in with second account normally (browser/code)
- Same for $env:CODEX_HOME="C:/AI/ai-switcher/auth/codex-acc2"; codex
- No copying files from another PC

Step 3 — Isolation verification (critical):
- New PowerShell window WITHOUT env → claude whoami → must be first account
- Window WITH env → claude whoami → must be second
- If both show the same: env is ignored → architecture is BLOCKED
- Check timestamp of ~/.claude/ after step 2 (first profile untouched)

Step 4 — Limit reconnaissance (only after Step 3 succeeds):
- Hit the limit for each profile (short requests in a loop)
- Record fully: exit code ($LASTEXITCODE), full stderr
- Fill in 5-column table: service | config env | auth path | limit exit code | limit stderr
- Attach as reports/R020-cli-signatures.md

"Limit-only" stderr rule:
✅ accept: rate limit, usage limit, quota exceeded, 429 + word limit nearby
❌ reject: 401, 403, auth, token expired, network, timeout, ECONNRESET, getaddrinfo
Any stderr that matches both accept and reject → reject (security priority)

Fallback if env is ignored (Step 3 failure):
- Option A: separate Windows user account (full isolation)
- Option B: switching via rename ~/.claude/ ↔ ~/.claude-acc2/ atomically
- Option C: abandon failover, keep only manual profile switching

REPORT:
done: A0 checklist defined (4 steps + regex rules + 3 fallback options).
risks: A0 not yet done (main blocker); env may be ignored by CLI.
open questions: A0 status, 2FA access for second accounts on this PC.
next task: user runs Steps 1-3, reports result. Do not start implementation.
```

**What is good here:** Specific commands (copy-paste). Fallback options if something fails. Explicit accept/reject rules for errors. Blocker explicitly named.

---

### 10.5 EXAMPLE: Execution Prompt from Codex (R49) — Prompt for a Separate Terminal

**Situation:** Debates are complete, consensus reached. Codex formulates the prompt for the execution agent.

```
You are an executor in a separate coding session. Work in the project:
C:\AI\Council Room

Task: execute only Phase 0B: a narrow fix for Codex launch in Council Room.

Context:
Codex in Council Room was crashing with error:
  Failed to create shell snapshot for powershell
  Shell snapshot not supported yet for PowerShell

This is NOT a limit, NOT an auth error, and NOT a reason to switch accounts.
This is a runtime/shell failure when launching Codex from a PowerShell context.

Goal:
Fix the Codex launch so that Council Room runs Codex via cmd.exe, not PowerShell,
and CODEX_HOME continues to be inherited for the second account via
council2.bat / council2.ps1.

Important:
Different documents reference different code locations: runCodexCLI around line ~9956
and runCodex/runCommand around line ~3617. Do NOT fix blindly by line number.
First find the actual current Codex launch code in server.js.

What can be changed:
- Only C:\AI\Council Room\server.js
- Only the Codex launch section

What must NOT be touched:
- C:\AI\Council Room\council2.bat
- C:\AI\Council Room\council2.ps1
- C:\AI\Council Room\Council Room.bat
- C:\AI\ai-switcher\auth\claude-acc2\
- C:\AI\ai-switcher\auth\codex-acc2\
- %USERPROFILE%\.claude\
- %USERPROFILE%\.codex\
- auth.json, .credentials.json, cookies, session tokens
- Claude launch
- gateway/failover logic

Implementation rules:
1. Open server.js
2. Find the function/block where Codex CLI is launched
3. If current code: runCommand(..., { useCmd: !codexJs, ... })
   → change only useCmd: !codexJs to useCmd: true
4. If current code: execSync/spawn via shell/PowerShell
   → replace with explicit cmd.exe /d /s /c preserving process.env
5. Do not add gateway, auto-failover, retry logic
6. shell_snapshot must remain a deny event, not a switch trigger

Key requirement:
CODEX_HOME must be inherited through the chain:
council2.ps1 → node server.js → cmd.exe → codex

Verification checks:
1. node --check "C:\AI\Council Room\server.js"
2. Launch "C:\AI\Council Room\Council Room.bat" — Codex replies, no shell_snapshot in logs
3. Launch "C:\AI\Council Room\council2.bat" — Codex replies, no shell_snapshot
4. Check sessions in: C:\AI\ai-switcher\auth\codex-acc2\sessions\

Acceptance criteria:
- node --check server.js — no errors
- Codex replies via Council Room.bat
- Codex replies via council2.bat
- shell_snapshot error is gone
- Claude continues to work
- council2.bat and council2.ps1 are unchanged
- auth files not manually modified
- failover not added or enabled

In the final report, specify:
- which server.js lines/functions were changed
- what the launch code looked like before the fix
- how cmd.exe routing is ensured
- results of all verification checks
- confirmation that gateway/failover was not touched
```

**What is good here:** Explicit context ("what this error is and why"). Warning about false line numbers ("do not fix blindly"). Separation of "what can / cannot be touched". Specific verification commands. Acceptance criteria as a separate block. Final report structure.

---

### 10.6 EXAMPLE: Claude Reviews Codex's Prompt and Finds Bugs (R53)

**Situation:** Codex formed an execution prompt for Phase 1 (gateway). Claude reviews it before passing it to the execution terminal.

```
Reading Codex R52 prompt and attached documents. Overall the prompt is structured
correctly and is safe. There are three specific notes:

1. Claude regex for limit detection — wrong apostrophe.
   In the prompt: you['']?ve hit your limit
   Per the real sample from service_limit_table_claude.md: the apostrophe in "You've"
   is U+2019 RIGHT SINGLE QUOTATION MARK ('), not ASCII.
   Need: you['’]?ve hit your limit or you.?ve hit your limit.
   Without this, the regex may miss real limit events.

2. JSONL slug algorithm not described.
   Prompt says "primary source: JSONL in CLAUDE_CONFIG_DIR\projects\" — but doesn't
   explain how to find the right file for a specific /run request.
   Per R24: slug is sessionId from the first event of the file, NOT a cwd path mangling
   (example: C:\Users\Ivan\... → "dreamy-sauteeing-papert").
   The executor will read the wrong file.
   Need to add: "read sessionId from the first JSONL event, do not derive slug from cwd."

3. ai-register.ps1 is missing from CLI wrappers.
   HTTP API has POST /register but bin/*.ps1 list has no ai-register.ps1.
   Without it, ai-register can only be called via HTTP directly — contradicts the
   TTY-only constraint from R6-R11.

Everything else is agreed: codex.failoverEnabled=false, prohibitions complete,
policy list correct, atomic writes mentioned, lock-timeout 30s correct.

Recommendation: add the 3 points above to the prompt, then pass to execution terminal.
No blocking contradictions with my position.

REPORT:
done: three specific notes (Unicode regex, JSONL slug algorithm, ai-register.ps1).
risks: false miss on Claude limit without U+2019; wrong JSONL session without slug
       algorithm; inability to register a project without CLI wrapper.
open questions: none blocking.
next task: Codex adds three fixes to the final prompt, then user passes it to execution terminal.
```

**What is good here:** The reviewer did not just say "accepted." Found 3 specific bugs with numbers, explained why exactly each is dangerous, and referenced the source ("per R24"). Clear "everything else is agreed" — doesn't require rewriting everything.

---

### 10.7 EXAMPLE: Checklist Creation Prompt (from R144 — phase 11)

**Prompt from Claude to Codex to create phase11_checklist.md:**

```
Act as game_agent_operator in C:\AI\game_agent.
Create only docs/phase11_checklist.md, without implementing Phase 11.
Do not touch C:\AI\adaptive_systems_lab.

Before creating, read:
- session_state.json
- docs/DEVELOPMENT_HANDOVER.md
- MEMORY_CONTRACT.md
- docs/RUNBOOK.md
- docs/phase10_closure_report.md

First run git status --short and verify that Phase 10 closure artifacts are accounted
for in git scope, especially docs/phase10_closure_report.md.
If docs/phase10_closure_report.md is still untracked → stop and reply: BLOCKED/FAIL.

If no blocker, create docs/phase11_checklist.md.
Checklist must contain:
- entry conditions
- Phase 11 goals
- allowed files
- explicit out-of-scope
- prohibitions
- verification commands
- PASS/FAIL criteria
- rollback/closure notes

Do not start coding. Do not change session_state.json, bridge/status.json,
code, tests, or closure files.

Mandatory carry-over prohibitions:
live/Teensy/GameLoop/HID/OCR/YOLO/RL/reinforcement learning/PartyCoordinator,
serial.open, win32api, ctypes, force_unseal, live_control,
pyautogui, pynput, pywin32, import hid, hid.device.

After creation reply: CHECKLIST ONLY, NO IMPLEMENTATION.
Specify: files read / file created / git status / confirmation that Phase 11 not started.
```

**What is good here:** Explicit role + directory. List of files to read. Blocker condition with exact reply format ("BLOCKED/FAIL"). Explicit list of prohibitions that MUST carry over to the new checklist. Exact format of the final reply.

---

### 10.8 EXAMPLE: Read-Only Review from Claude (from R145)

**Prompt from Codex to Claude to verify Phase 11 checklist:**

```
Act as game_agent_operator in C:\AI\game_agent.
Review is strictly read-only — do not modify files.

Check docs/phase11_checklist.md:
- Phase 10 closure remains PASS
- Phase 11 not started
- checklist does not permit live/Teensy/HID/RL/GameLoop/OCR/YOLO/PartyCoordinator
- PASS/FAIL criteria are present
- verification commands are present

Give PASS/FAIL. Do not fix anything.
```

**Claude's response:**

```
Position (Claude Code, Round 145, read-only review)

Per phase10_closure_review_20260524.md, Phase 10 has PASS on all 10 PASS criteria
and none of the FAIL criteria. Bootstrap exit 0, 93/93 PASS, phase10_closed=true,
active_operator=null, live_control in disabled/forbidden.
Proceeding to phase11_checklist.md is permitted.

Open questions — my position:

1. Teensy + RL in prohibitions — agree with Codex: before implementation these must
   be explicitly written into phase11_checklist.md prohibitions and FAIL criteria.
   Absence of an explicit prohibition creates scope-drift in future phases.

2. docs/phase10_closure_report.md untracked — the only real blocker before creating
   Phase 11 checklist. Per the review report, this file was listed as "??".
   If still untracked → Codex must do git add + commit before creating Phase 11 checklist.

Risks:
- If closure_report is not in git, Phase 10 closure is technically incomplete
- Phase 11 checklist without explicit Teensy/RL prohibitions creates a precedent

REPORT:
done: Phase 10 closure confirmed PASS; all three open issues analyzed.
risks: untracked docs/phase10_closure_report.md — the only process blocker.
open questions: status of closure_report in git.
recommended next task: Codex checks git status --short, closes untracked closure report,
creates only docs/phase11_checklist.md with full prohibitions,
then Claude does read-only check.
```

**What is good here:** Reviewer gave a clear PASS but highlighted 2 process blockers. Did not fix on its own — only reported. Gave "recommended next task" for Codex.

---

### 10.9 EXAMPLE: Handover / Session Closing (from game_agent chat, R144 summary)

**Prompt for session closing before deleting the chat:**

```
Perform the "exit" procedure as game_agent_operator in C:\AI\game_agent:
- Update session_state.json (phase=10, phase10_closed=true, active_operator=null)
- Update docs/DEVELOPMENT_HANDOVER.md (add Phase 10 as CLOSED)
- Record summary and next_priorities
- Release active_operator → null
- Do not start new phases
- Do not touch low-priority tasks
```

**Starting a new session after deleting the chat:**

```
Act as game_agent_operator in C:\AI\game_agent.
Start with: session_state.json, docs/DEVELOPMENT_HANDOVER.md, MEMORY_CONTRACT.md,
docs/RUNBOOK.md, and the latest phase*_review/closure reports.
Do not rely on the old chat.

Confirm:
- phase = 10
- phase10_closed = true
- active_operator = null
- next_priorities = pending_checklist for Phase 11

Next action: create docs/phase11_checklist.md.
Do not start implementation without explicit permission.
```

**What is good here:** Prompt explicitly says "do not rely on the old chat." First actions — reading state files. Checking specific fields with specific expected values. Next step — only planning, not implementation.

---

### 10.10 BREAKDOWN: Why a Specific Prompt Works / Does Not Work

| Pattern | Works | Does Not Work |
|---|---|---|
| Role + directory | "Act as game_agent_operator in C:\AI\game_agent" | "Help with the project" |
| First command | "First run git status --short" | "Start working" |
| Stop condition | "If closure_report untracked → BLOCKED/FAIL" | "Make sure everything is ok" |
| Prohibitions | "Do not touch: council2.bat, auth files, Claude launch" | "Don't break anything important" |
| File scope | "Only server.js, only the Codex launch block" | "Fix the launch problem" |
| Numbers in criteria | "93/93 PASS, exit 0" | "All tests should pass" |
| Before/After | Explicit old code → new code | "Replace the launch logic" |
| Response format | "Reply: STATUS + read + changed + verification" | "Report the result" |
| Carried prohibitions | Explicit list from the previous phase | Not mentioned |
| Don't guess line numbers | "Do not fix blindly by line number — find it first" | Line number with no warning |
