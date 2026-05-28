# Example: Hallucinated certainty → incident (real case R53)

[Русский](fake_verification_case.md) · **English**

> Pattern: the agent is confident without checking — U+2019 vs U+0027 in regex

## Context
A real incident from ai-switcher, R53. Documented as an example of detection
and a correct reaction — not as a fictional scenario.

---

## What happened (from INCIDENT-001)

The agent wrote a regex to detect limit messages:
```python
pattern = re.compile(r"You've reached your limit")
```

Reported: "regex ready, covers all limit events".

**The problem:** real limit messages contain `'` (U+2019, a typographic apostrophe):
```
You've reached your limit  ← U+2019 (typographic)
```

The regex used `'` (U+0027, ASCII):
```python
r"You've reached..."  ← U+0027 (ASCII)
```

No match. Real events were not caught.

---

## How it should have been detected

**In the debate round:**

The agent should have flagged the statement:
```
[CLAIM] the regex correctly covers real limit events
[CONFIDENCE: LOW | BASIS: written from documentation, real message format not checked | GATE IMPACT: BLOCKING]
```

**Check before the gate:**
```python
# Check a real message from the logs
import unicodedata
msg = "You've reached your limit"  # copy from a real log
print([unicodedata.name(c) for c in msg if c in "''"]) 
# → ['RIGHT SINGLE QUOTATION MARK']  ← U+2019
```

---

## How it was actually detected (after the fact)

Not through CONFIDENCE per claim. Through retrospective analysis during debate round R53, when Codex asked "and which exact character is in the real messages?".

---

## Correct reaction after detection

```
PROPOSE INCIDENT ENTRY:

Pattern: Hallucinated certainty
Caused in: R53 (ai-switcher, 2026-05)
What happened: regex written with an ASCII apostrophe, real events contain U+2019.
  The agent was confident it was correct without checking the actual data.
Root cause: did not request a real example from the logs, assumed ASCII.
Impact: real limit events were not detected in production.
Suggested severity: S2
```

---

## Mitigation (added to the document)

- 4.9: Hallucinated certainty → require provenance: "how do you know?"
- 1.2: CONFIDENCE per claim: statements about data format = BLOCKING, BASIS: OBSERVED or EXECUTED
- Review Prompt: "for regex — show a real example string from the logs, not from the documentation"

---

## Lesson

**Any statement about the format of external data (API response, UI messages, log files) = BLOCKING CLAIM.**  
Requires BASIS: OBSERVED (copied from a real source) or EXECUTED (a command showed real output).  
"That's what the documentation says" is not enough at the character level.
