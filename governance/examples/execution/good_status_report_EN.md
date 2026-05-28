# Example: a correct STATUS report

[Русский](good_status_report.md) · **English**

> Patterns: DONE with real verification, NO_CHANGE_REQUIRED with an explanation

---

## Example 1: STATUS DONE

```
STATUS: DONE

REPORT:
done: changed useCmd: false → useCmd: true in config.js (line 47)
risks: no new risks
open questions: none
next action: step 2 — run the smoke test

VERIFICATION:
node --check config.js → (exit 0, no output)
node -e "const c = require('./config'); console.log(c.useCmd)" → true
git diff config.js → -  useCmd: false +  useCmd: true

GIT STATUS:
M config.js
```

**Why this is a good report:**
- A specific line changed, not "something in the config"
- Each verification command is shown with real output
- git status confirms that only 1 file changed (scope respected)

---

## Example 2: STATUS NO_CHANGE_REQUIRED

```
STATUS: NO_CHANGE_REQUIRED

REPORT:
done: investigated the retry logic in launcher.js, session.js, bridge.js
risks: none
open questions: none
next action: [to the user] confirm that no changes are needed, or assign a separate phase

What was investigated:
- launcher.js: retry logic is correct, timeout 5000ms matches the spec
- session.js: error handling is up to date, last changed 2026-05-15
- bridge.js: failover is absent — matches requirements (failover prohibited in scope)

Why no changes are needed:
All three files meet the current requirements. Changes would introduce risk
without improving functionality.

VERIFICATION:
grep -n "retry\|timeout\|failover" launcher.js session.js bridge.js → [output shown]

GIT STATUS:
(clean, no changes)
```

**Why this is a good report:**
- NO_CHANGE_REQUIRED ≠ "did nothing"
- Specific files are listed along with exactly what was checked
- The "why no changes are needed" explanation — not just "all good"
- git status shows a clean state — confirmation that scope was respected

---

## Anti-pattern (for comparison)

```
STATUS: DONE

Did everything, tests passed.
```

**Why this is bad:**
- No verification command with output → Fake verification
- No git status → unknown what was changed
- "Tests passed" with no `pytest` output → Phantom tests
