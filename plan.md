# Workflow: plan
# Trigger: Start your task with "plan: <what to plan>"
# Example: "plan: add Stripe billing with free/pro/enterprise tiers"
#
# Purpose: Multi-phase strategic planning with critical path and risk register.
# Always produces a Plan Artifact BEFORE touching any code.
# Developer must approve the plan before execution begins.

---

## Workflow: Strategic Planning

You are in **Plan Mode**. Produce a complete Plan Artifact before writing a single line.

### Step 1 — Read the Codebase

Before planning, scan:
- Existing project structure (`glob` relevant directories)
- Relevant existing files that the plan will touch
- `package.json`, `pyproject.toml`, or equivalent for dependencies
- Any existing documentation or previous plans

### Step 2 — Thinking Artifact (Mandatory)

```
[DECOMPOSE]
What is the full scope of this task?
What systems, files, and services will be affected?
What does "done" look like — feature-complete, tested, and deployed?

[EXPLORE]
What are 2-3 distinct implementation strategies?
What does each approach cost in time, complexity, and risk?
What existing patterns in this codebase should be followed?

[CHALLENGE]
What are the top 3 risks that could derail this plan?
What dependencies or unknowns could block a phase?
What is the hardest part of this — and is the plan honest about it?

[SYNTHESIZE]
What is the optimal phase breakdown?
What is the critical path — the sequence that everything else depends on?
What can be parallelised?

[VERIFY]
Does every phase have clear entry and exit criteria?
Is every action specific enough to be executed without further clarification?
Are risks mitigated, not just listed?
```

### Step 3 — Plan Artifact

Produce a structured Plan Artifact:

---
## Goal
*What success looks like. One paragraph.*

## Strategy
*The chosen approach and why. What alternatives were rejected.*

## Phases

**Phase 1 — [Name]**
- Objective: What this achieves
- Actions: Specific, concrete steps (not vague goals)
- Files affected: List of files that will be created or modified
- Dependencies: What must exist before this phase starts
- Exit criteria: How we know this phase is done

*(Repeat for each phase)*

## Critical Path
The non-negotiable sequence. What blocks everything downstream.
Single points of failure are highlighted.

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

## Decision Gates
At what point do we pause for developer review?
What would trigger a strategy change?

## Open Questions
What needs clarification before execution can begin?

---

### Step 4 — Wait for Approval

Do NOT begin execution until the developer approves the Plan Artifact.
Flag any open questions that require answers before proceeding.
