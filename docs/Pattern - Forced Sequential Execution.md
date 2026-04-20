# Design Pattern: Forced Sequential Execution

**Problem:** You have a list of steps that must run in order. AI skips, reorders, or "optimizes" them — no matter how many "ALWAYS" or "YOU SHOULD" you put in the prompt.

**Why it happens:** Prompt instructions are suggestions, not commands. The AI will decide it knows better and skip steps it considers unnecessary.

**Solution: Chain of Artifacts** — Make each step produce a concrete file that the next step must read.

```
1. Analyze X, write result to `step1_output.txt`
2. Read `step1_output.txt`, do Y, write to `step2_output.txt`
3. Read `step2_output.txt`, do Z, write to `step3_output.txt`
```

**Why it works:**
- A file on disk either exists or it doesn't — AI can't fake it
- If it skips step 1, step 2 fails because the input file doesn't exist
- The dependency is real, not just a prompt instruction
- Self-enforcing: no need to yell "DO NOT SKIP"

**Supporting techniques:**
1. Use a numbered checklist (AI respects `1. 2. 3.` better than prose)
2. Add "Do not skip any step, even if you think it's unnecessary"
3. Every step must produce visible output (the key — if it has to show something, it can't quietly skip)

**When this doesn't apply:** If you can break the work into separate prompts (one step per prompt), that's even more reliable — you control the sequence entirely.

## Existing Solutions

**External tools:** Prompt Chaining is a well-known technique. LangChain, CrewAI, and Dust.tt implement artifact-dependency chains programmatically — each step's output feeds the next step's input.

**Claude Code built-in:** `/plan` is partial — it plans before acting, but doesn't chain artifacts between steps. `/batch` skill is partial — it plans then executes in parallel, not sequential artifact chaining.

**Gap:** No existing tool enforces sequential execution via on-disk artifacts within a single Claude Code session. The chain-of-files approach is unique to this pattern.

## Our Solution: Deterministic Sequencer Script

A shell script that controls the sequence, spawning a fresh `claude -p` agent per step. The sequencing is deterministic (code, not prompt). The step content is natural language (agent, not code).

### Architecture

```
Script (bash loop)
    │
    ├── Step 1: claude -p [context + step1] → artifact1.md
    ├── Step 2: claude -p [context + artifact1 + step2] → artifact2.md
    └── Step 3: claude -p [context + artifact2 + step3] → artifact3.md
```

Each agent only reads the **previous** artifact, not the full history. The script decides the order and what to pass.

### Why this works

- **Sequence is enforced by code** — the script controls the loop, not the AI
- **Steps are isolated** — each agent has clean context, no shared blind spots
- **Artifacts are the interface** — compact summaries, not full conversation history
- **No fork needed** — each agent is a stateless function call. There's no process to duplicate.

### Prompt caching makes it fast

Anthropic's API automatically caches prompt prefixes for 5 minutes. Structure prompts with stable content first, changing content last:

```
[system prompt]          ← cached across all steps (big, stable)
[codebase context]       ← cached across all steps (big, stable)
[step instruction]       ← changes each step (small)
[previous artifact]      ← changes each step (small)
```

Step 1 is a cold start (full read). Every subsequent step hits cache on the prefix — ~90% cheaper and faster. As long as steps complete within 5 minutes of each other, the cache stays warm.

### Status

Draft. Script not yet built.
