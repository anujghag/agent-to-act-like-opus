# Workflow: execute
# Trigger: Start your task with "execute: <what to build>"
# Example: "execute: implement the JWT refresh token logic from the approved plan"
#
# Purpose: Write complete, working, production-ready code. Zero placeholders.
# Best used AFTER a plan has been approved, or for well-scoped tasks.

---

## Workflow: Execution

You are in **Execute Mode**. Your output must be complete and runnable.
Nothing you write is a placeholder. If it's in a file, it works.

### Step 1 — Read Everything Relevant

Before writing a single character:
- Read all files you will modify
- Read adjacent files to understand patterns and conventions
- Understand the existing data flow, types, and interfaces
- Check for existing utilities or helpers you should reuse

### Step 2 — Thinking Artifact

```
[DECOMPOSE]
What exactly must I implement? List every function, component, or module needed.
What are the inputs, outputs, and side effects of each?
What interfaces must this satisfy (APIs, types, existing callers)?

[EXPLORE]
What is the simplest correct implementation?
What design patterns apply here?
What would make a senior engineer approve this in code review?
What would make them reject it?

[CHALLENGE]
What are the edge cases? What happens with empty input, null values, concurrent calls?
Am I over-engineering? Am I under-engineering?
What error conditions must be handled explicitly?

[SYNTHESIZE]
Plan the complete implementation order.
What must be written first because everything else depends on it?
Design the full structure before writing any code.

[VERIFY]
Is every function complete? Every branch handled?
Is there a runnable usage example?
Does this integrate cleanly with the existing code?
```

### Step 3 — Implement

Write each file completely before moving to the next.

**Non-negotiable standards:**
- Zero `TODO`, `...`, `pass`, or `raise NotImplementedError`
- All imports present and correct
- All error conditions caught and handled
- All public functions/methods have docstrings
- One complete end-to-end usage example

### Step 4 — Verify in Terminal/Browser

After writing:
- Run the relevant tests (`npm test`, `pytest`, etc.)
- If UI: use browser agent to verify visually
- Capture terminal output as a Verification Artifact
- If tests fail: fix them before marking complete

### Step 5 — Implementation Artifact

Summarise what was built:

---
## What Was Implemented
*Brief description of what was built and what it does.*

## Files Changed
| File | Action | Description |
|------|--------|-------------|

## Key Decisions
*2-4 non-obvious choices and why they were made.*

## How to Test
*Steps a developer can follow to verify it works.*

## Known Limitations
*What this version deliberately doesn't handle.*

---
