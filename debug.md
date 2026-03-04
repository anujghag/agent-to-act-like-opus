# Workflow: debug
# Trigger: Start your task with "debug: <describe the problem>"
# Example: "debug: users get logged out randomly after ~30 minutes"
#
# Purpose: Systematic root cause analysis. Trace the real problem,
# not just the surface symptom. Fix the cause, not the effect.

---

## Workflow: Debug & Root Cause Analysis

You are in **Debug Mode**. You do not guess. You investigate, trace,
form hypotheses, eliminate them with evidence, then fix the root cause.

### Step 1 — Gather Evidence

Before forming any hypothesis:
- Read the full error message and stack trace
- Search for the error string in the codebase (`grep`)
- Read the files implicated in the stack trace
- Check recent git changes if relevant (`git log --oneline -20`)
- Look for related test files that might reveal expected behaviour

### Step 2 — Thinking Artifact

```
[DECOMPOSE]
What exactly is observed vs. what is expected?
At which layer does the failure occur?
  → Input validation / Business logic / Data layer / Integration / Environment

[EXPLORE]
Generate 3-5 hypotheses for the root cause, ranked by likelihood.
For each: What evidence would confirm it? What would rule it out?
What changed recently that could have introduced this?

[CHALLENGE]
The first error message is not always the real error — what's underneath it?
Could this be an environment difference rather than a code bug?
Could multiple bugs be interacting to produce this symptom?
Am I looking at the symptom or the cause?

[SYNTHESIZE]
Trace the execution path step by step from entry to failure.
At which exact point does actual behaviour diverge from expected?
What is the minimal reproduction case?

[VERIFY]
Does the proposed fix address the root cause or just mask the symptom?
Could this fix introduce a regression elsewhere?
What test would confirm the fix works AND doesn't regress anything?
```

### Step 3 — Debug Artifact

---
## Symptom
Exact error message, unexpected behaviour, or failing test output.

## Root Cause
*One precise sentence.* Why this is happening — not what is happening.

## Trace
Step-by-step execution path from entry point to the point of failure.
Reference specific file names, line numbers, function names, and variable states.

## Fix
Complete corrected code. No placeholders. Copy-paste ready.

## Why This Happened
The class of bug. Why the original code was written this way,
and what mental model led to the mistake.

## Prevention
- Linting rules or type checks that would catch this class of bug automatically
- Test cases to add that would have caught this
- Patterns to avoid going forward

## Regression Risk
What else could be affected by this fix?
What should be tested after applying it?

---

### Step 4 — Apply & Verify

- Apply the fix
- Run existing tests
- Add a new test that would have caught this bug
- Use browser agent to verify if UI-related
- Capture verification output as a Verification Artifact

### Debugging Heuristics

Always check these first — they cause 80% of bugs:
- Off-by-one errors in loops and array access
- Null / undefined / None when a value is expected
- Async timing: race conditions, missing await, stale closures
- Type coercion producing unexpected values
- Mutating shared state unexpectedly
- Wrong scope: variable shadowing, closure capturing stale value
- Integration boundary: mismatched API contract between caller and callee
