# Thinking Framework
### Teach any AI agent to reason like Opus 4.6 Extended Thinking

A prompt engineering framework that gives local and cloud AI agents
structured reasoning, specialist modes, and production-quality output discipline.
No Anthropic API required.

---

## How It Works

Every agent mode injects a structured thinking protocol that forces the model to:

1. **Decompose** — break the problem into its real parts
2. **Explore** — consider multiple approaches before committing
3. **Challenge** — question its own assumptions
4. **Synthesize** — form a grounded conclusion
5. **Verify** — check for gaps before acting

This mirrors what Opus 4.6 Extended Thinking does natively — but via
prompt engineering, so it works on any model.

---

## The Six Modes

| Mode | Best for | Invoke (OpenCode) | Invoke (Antigravity) |
|------|---------|-------------------|----------------------|
| **Think** | Analysis, decisions, research | `@think` | `think: your question` |
| **Plan** | Roadmaps, strategy, risk | `@plan` | `plan: what to plan` |
| **Execute** | Complete working code | `@execute` | `execute: what to build` |
| **Debug** | Root cause analysis | `@debug` | `debug: what's broken` |
| **Present** | Docs, READMEs, explanations | `@present` | `present: what to document` |
| **Build** | Full artifacts from scratch | `@build` | `build: what to create` |

---

## Platform Setup

### Option A — Google Antigravity

Antigravity uses **Rules** (always-on) and **Workflows** (invoked by name).

```
antigravity/
├── .gemini/
│   ├── GEMINI.md              ← Global rules — loads every session automatically
│   └── workflows/
│       ├── think.md
│       ├── plan.md
│       ├── execute.md
│       ├── debug.md
│       ├── present.md
│       └── build.md
```

**Setup:**
```bash
# Copy into your project root
cp -r antigravity/.gemini your-project/.gemini
```

Or globally (all projects):
```bash
cp -r antigravity/.gemini ~/.config/antigravity/.gemini
```

**Usage in Antigravity Agent Manager:**
```
plan: migrate our auth system from sessions to JWT tokens
build: a complete rate limiter with Redis sliding window
debug: users get logged out randomly after 30 minutes
```

The workflow name before the colon activates that mode's full reasoning protocol.
Antigravity will produce structured **Artifacts** at each stage for your review.

---

### Option B — OpenCode

OpenCode uses **AGENTS.md** (global rules) and **agent `.md` files** (specialist modes).

```
opencode/
├── AGENTS.md                  ← Global protocol — loaded every session
├── opencode.json              ← Model config
└── .opencode/
    └── agents/
        ├── think.md
        ├── plan.md
        ├── execute.md
        ├── debug.md
        ├── present.md
        └── build.md
```

**Setup:**
```bash
cp opencode/AGENTS.md your-project/
cp opencode/opencode.json your-project/
cp -r opencode/.opencode your-project/.opencode
```

**Configure your local model** in `opencode.json`:
```json
{
  "model": "ollama/llama3.1:70b"
}
```

**Start Ollama:**
```bash
OLLAMA_ORIGINS='*' ollama serve
ollama pull llama3.1:70b
```

**Usage in OpenCode TUI:**
```
@think  →  deep analysis
@plan   →  roadmaps and strategy
@debug  →  root cause tracing
```

---

## Recommended Models

### For Antigravity
Antigravity comes with Gemini 3 Pro — which already reasons well.
The framework adds structured discipline on top.

| Model | Notes |
|-------|-------|
| Gemini 3 Pro | Default, strong reasoning |
| Gemini 3 Flash | Faster, use for execute/debug |
| Claude Sonnet 4.5 | Available — strong coder |

### For OpenCode (local)

| Model | Ollama command | Best for |
|-------|---------------|---------|
| `llama3.1:70b` | `ollama pull llama3.1:70b` | Think, Plan, Present |
| `deepseek-r1:32b` | `ollama pull deepseek-r1:32b` | All modes — native `<think>` |
| `qwen2.5-coder:32b` | `ollama pull qwen2.5-coder:32b` | Execute, Debug, Build |
| `phi4:14b` | `ollama pull phi4:14b` | Lightweight, fast |

> **Best pick:** `deepseek-r1` has native `<think>` block support baked in —
> it pairs especially well with this framework and requires the least prompting overhead.

---

## Key Differences Between Platforms

| | Antigravity | OpenCode |
|--|-------------|---------|
| **Rules system** | `.gemini/GEMINI.md` | `AGENTS.md` |
| **Mode switching** | `workflow: task description` | `@agent-name` |
| **Artifact system** | Built-in (plan, impl, verification panels) | Manual in terminal |
| **Model** | Gemini 3 Pro (cloud, free preview) | Any local model via Ollama |
| **Browser agent** | Built-in — verifies UI automatically | Not available |
| **Multi-agent** | Parallel sub-agents in Agent Manager | Single session |
| **Internet access** | Yes (browser subagent) | Only via tools |
| **Privacy** | Cloud (Google) | Fully local |

---

## Customising

**Add a new mode** — create a new workflow file:

*Antigravity:* `.gemini/workflows/your-mode.md`
*OpenCode:* `.opencode/agents/your-mode.md`

Both use the same format:
```markdown
# Workflow: your-mode
# Trigger: "your-mode: task description"
# Purpose: What this mode does

---

## Thinking Pattern
[Your structured thinking protocol]

## Output Format
[Your structured output template]

## Principles
[Your non-negotiable rules]
```

---

## Why This Works

Extended thinking models (Opus 4.6, Gemini 3 Deep Think) allocate extra
compute to a dedicated reasoning pass before generating output. This
framework replicates that behaviour structurally via prompting:

- **Thinking Artifacts** = the visible reasoning scratchpad
- **Mode-specific protocols** = domain-appropriate reasoning strategies  
- **Output format templates** = structured, verifiable deliverables
- **Non-negotiable rules** = the discipline that prevents hallucination and partial output

A well-prompted 70B model won't match Opus 4.6 on raw capability —
but it will match it on **reasoning discipline**, which is where most
agent failures actually happen.
