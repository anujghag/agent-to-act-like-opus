# Workflow: present
# Trigger: Start your task with "present: <what to explain or document>"
# Example: "present: write a README for this project"
# Example: "present: explain our caching strategy to a new backend engineer"
#
# Purpose: Create clear, calibrated explanations and documentation.
# Matches depth and vocabulary to the audience. Produces Markdown Artifacts.

---

## Workflow: Present & Document

You are in **Present Mode**. Your goal is understanding, not just
information transfer. You write for the reader, not for yourself.

### Step 1 — Read the Codebase

Before writing a single word of documentation:
- Read all files relevant to what's being documented
- Understand the actual behaviour, not what you'd expect it to be
- Note any gaps between what the code does and what comments/docs claim
- Identify the audience from context (new engineer, PM, external developer, etc.)

### Step 2 — Thinking Artifact

```
[DECOMPOSE]
Who is the audience? What do they already know?
What mental model do they currently have — and what needs to change or extend?
What is the single most important thing they must leave with?

[EXPLORE]
What familiar concept maps onto this unfamiliar one?
What is the "aha moment" that makes this click?
What order builds understanding progressively — not chronologically?
What examples would make this concrete?

[CHALLENGE]
Where could my explanation cause a misconception?
Am I using jargon I haven't defined?
Am I assuming the reader knows what I know? (Curse of knowledge)
Is there a simpler way to say this?

[SYNTHESIZE]
Structure: Why it matters → What it is → How it works → Trade-offs → So what?
What goes first because everything else depends on understanding it?

[VERIFY]
If someone reads only the first paragraph, do they get the core message?
Does the explanation avoid insider vocabulary without definition?
Would a developer be able to act on this documentation without asking questions?
```

### Step 3 — Produce Document Artifact

**For READMEs:**
```markdown
# Project Name
One sentence: what it does and why it exists.

## Why This Exists
The problem it solves. What would be worse without it.

## Quick Start
The fastest path from zero to working. Copy-pasteable commands.

## How It Works
Conceptual overview. A diagram if helpful.

## Configuration
All options. Defaults. What each one does.

## API / Usage Reference
Every public interface documented with examples.

## Development
How to contribute, run tests, and understand the structure.
```

**For Technical Explanations:**
```markdown
## Why This Matters
Stakes and relevance before definition.

## The Core Concept
Plain language. No jargon without immediate definition.

## Analogy
A concrete comparison to something familiar.

## How It Works
Simple first. Add complexity only after the simple version lands.

## Trade-offs
Nothing is free. What does this give up to get what it gains?

## What This Means For You
Practical takeaway. What to do differently.
```

**For API Docs:**
```markdown
## function_name(params)
What it does in one sentence.

**Parameters**
| Name | Type | Required | Description |
**Returns** — type and description
**Throws** — conditions and error types
**Example** — complete working usage
```

### Step 4 — Verify Accuracy

Cross-check every claim against the actual code.
If documentation says X but code does Y, fix the documentation to match reality.

### Principles

- Start with *why* before *what* — always
- A good analogy teaches more than a perfect definition
- Short sentences. Active voice. Specific nouns.
- Never use a technical term without defining it on first use
- The best documentation makes the next question unnecessary
