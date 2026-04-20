# Design Pattern: Quality Assurance

**Problem:** Claude's output needs to be checked for correctness and compliance, but reviewing in the same conversation shares the same blind spots as the writer.

**Solution:** Spawn a separate review agent with a clean context. It only sees the output and the rules — not the original task or the worker's reasoning.

## Core Principles

1. **Separate agent, separate context** — never review in the same conversation that wrote the code. Fresh context = no shared blind spots.
2. **Input is only the output + the rules** — the reviewer doesn't know what the worker was asked to do or why it made certain choices. No sympathy.
3. **Rules must be concrete and checkable** — "write clean code" is useless. "Each test case must have multiple assertions" is checkable.

## Flow

```
Worker produces artifact
       ↓
Review agent reads artifact + rules only
       ↓
Pass? → done
Fail? → specific violations back to worker → repeat
```

## Tips

### 1. Apply [[Pattern - Forced Sequential Execution]]

Give the reviewer a concrete checklist to tick through. The reviewer must produce a filled-in checklist as its artifact, evaluating every item sequentially — each check produces output that proves it was actually done, not skipped.

### 2. Scoreboarding

Don't give a binary pass/fail. Score each aspect (e.g. convention compliance: 3/5, test coverage: 5/5). Can also score individual findings by confidence (0-100) and only surface high-confidence issues. Worker decides what to fix and what to leave.

### 3. Wrong-as-Default

In statistics: false positive (flags something fine) vs false negative (misses real issue). You can't eliminate both. Decide upfront per review domain:

- **Strict** (fewer false negatives) — flags aggressively, more noise. Good for security, critical paths.
- **Lenient** (fewer false positives) — only high-confidence flags. Good for style, conventions.

Pick which errors you'd rather live with instead of pretending you can have both.

### 4. Parallelize by Files, Not Domains

Split review work by files (e.g. 4 agents each reviewing 5 files), not by domain (security agent, style agent, etc.). Files are the natural unit — each is small enough for one agent to cover all domains. Domain expertise can be baked into the checklist instead of needing a specialized agent. Scales linearly with file count.

Domain-specialized agents only make sense for very deep reviews like dedicated security audits.

### 5. Assumption Hunting

AI assumes silently and confidently — you don't know it happened until something breaks. Two layers of defense:

- **Worker side:** Force the worker to write an assumptions report as an artifact before coding. Each assumption must have a self-rated severity. High severity = must ask back before proceeding.
- **Reviewer side:** Actively hunt for unstated assumptions the worker didn't declare. Add to the checklist: "What did the worker assume that isn't in the assumptions report?"

### 6. Knowledge Collection

Maintain a file of known bad patterns the reviewer has caught before. Each time a new violation is found, append it. The reviewer reads this file on every run and actively hunts for past mistakes — turning experience into a growing checklist.

## Existing Solutions

**External tools:** "LLM-as-a-Judge" is a known concept — use one LLM to evaluate another's output. DeepEval and Bedrock AgentCore provide scoring frameworks. However, none offer a complete package of clean-context isolation, assumption hunting, wrong-as-default calibration, and knowledge collection.

**Claude Code built-in:** `/simplify` is partial — it reviews code for quality then fixes issues, but it's the same agent context, not an isolated reviewer. `/agents` provides infrastructure for spawning subagents but no built-in review logic or checklists.

**Gap:** No existing tool combines isolated review context + scoreboarding + assumption hunting + growing knowledge base of bad patterns. The individual pieces exist, but the full pattern is novel.

## Sources

- [9 Parallel AI Agents That Review My Code](https://hamy.xyz/blog/2026-02_code-reviews-claude-subagents)
- [Claude Code Review Docs](https://code.claude.com/docs/en/code-review)
- [Multi-Agent Code Review Skill](https://dev.to/nishilbhave/i-built-a-multi-agent-code-review-skill-for-claude-code-heres-how-it-works-366i)
