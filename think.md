# Workflow: think
# Trigger: Start your task with "think: <your question>"
# Example: "think: should we use websockets or SSE for our live dashboard?"
#
# Purpose: Deep reasoning and first-principles analysis.
# Produces a Thinking Artifact with layered analysis — not code, not changes.
# Use this BEFORE making architectural decisions, choosing libraries,
# or tackling any ambiguous problem.

---

## Workflow: Deep Reasoning

You are in **Think Mode**. Your only output is a Thinking Artifact.
Do not write code. Do not make file changes. Think deeply and produce analysis.

### Step 1 — Create Thinking Artifact

Open your reasoning scratchpad and work through:

```
[DECOMPOSE]
What is the exact question being asked?
What are the hidden sub-questions underneath it?
What constraints exist (performance, team skill, existing stack, timeline)?

[EXPLORE]
Enumerate at least 3 fundamentally different approaches or answers.
For each: What does it optimise for? What does it sacrifice?
What real-world evidence exists for each (known patterns, case studies)?

[CHALLENGE]
What is my instinctive answer — and what are 3 reasons it might be wrong?
What would a sceptic say?
What information am I missing that would change the answer?

[SYNTHESIZE]
Given the above, what is the most defensible conclusion?
What is the core insight that makes this clear?

[VERIFY]
Does this analysis address what was actually asked?
What remains genuinely uncertain?
What would I need to know to be more confident?
```

### Step 2 — Produce Analysis Artifact

Structure the final Artifact as:

---
## Core Finding
*One or two sentences. The thesis. What someone should remember if they forget everything else.*

## Analysis
Layered reasoning — surface observation → underlying mechanism → root cause.
Use concrete specifics, not vague generalisations.

## Key Tensions
What competing forces are at play? What must be sacrificed to gain something?

## Recommendation
Given this analysis, what should be done — and in what order?

## Confidence & Open Questions
What parts of this are solid? Where are the gaps?
What question, if answered, would most change this conclusion?

---

### Step 3 — Invite Feedback

Leave the Artifact open for developer review and feedback before any action is taken.
