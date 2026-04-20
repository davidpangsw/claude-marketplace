# Design Pattern: Branch-Driven Documentation

**Problem:** Project documentation goes stale because nobody updates it. AI can do one-shot explanations, but projects evolve continuously through commits.

**Solution:** AI watches a branch and maintains a living document that updates with every commit.

## Flow

```
New commit arrives
       ↓
Orchestrator agent reads the diff, judges scope
       ↓
Small change? → update inline, no subagents needed
Big change? → decide which areas are affected
       ↓
Spawn worker agents per area (parallel)
       ↓
Each worker reads the diff + its section of the doc
       ↓
Updates its section
       ↓
Orchestrator merges
```

## Key Challenges

### 1. Stable Separation of Work

The project needs to be split into areas — by module, folder, or domain. This split must be:
- **Stable** — same split every time, not reinvented per commit
- **Decided by an agent** — a human shouldn't have to manually map every commit to an area
- The orchestrator agent owns this mapping and maintains it

### 2. Continuity

Each worker reads the existing document section, not start fresh. The document is the artifact that carries knowledge across commits. Without it, every update is a one-shot with no memory.

### 3. Scope Judgment

A typo fix doesn't need the full pipeline. The orchestrator must judge whether a commit warrants a doc update at all, and how much.

### 4. Per-Commit Explanation

Every meaningful commit gets an explanation: what changed, why it matters, what it affects. This feeds into the living document.

## Existing Solutions

**External tools:** GitHub Actions or CI/CD hooks can trigger documentation updates on commit, but they don't use AI to understand and explain changes. Tools like ReadMe.io and Mintlify auto-generate API docs from code, but don't maintain living narrative documentation. No tool orchestrates per-commit AI explanation with parallel workers maintaining sections of a living document.

**Claude Code built-in:** None.

**Gap:** The full pipeline — commit triggers → orchestrator judges scope → parallel workers update their sections → merged living document — has no existing solution. Individual pieces (CI hooks, AI doc generation) exist but aren't combined this way.

## Composes With

- [[Pattern - Forced Sequential Execution]] — the commit → orchestrate → workers → merge pipeline is artifact-chained
- [[Pattern - Quality Assurance]] — review the updated doc for accuracy after each cycle
- [[Pattern - Layered Explanation]] — the living document itself should be layered: overview → component map → details
