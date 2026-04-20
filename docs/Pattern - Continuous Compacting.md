# Design Pattern: Continuous Compacting

**Problem:** LLM context compaction is a blocking, all-at-once operation. The agent waits until context is nearly full (~95%), then freezes everything to summarize. The user stares at "Compacting..." while quality degrades from compressing the entire history at once.

**Why it's bad:**
- Blocks the user for 10-30+ seconds
- Summarizing 95% of context loses a lot — summarizing a summary is even worse
- Plenty of idle time (user typing, reading, working) goes wasted
- There's no reason to wait until the last minute

**Solution: Shadow Agent Relay** — Run a background agent that continuously compacts. When the active agent gets full, swap to the background agent which already has a compacted prefix + raw recent history.

## Flow

```
Start Agent A (interactive with human)
Spawn Agent B (shadow, receives broadcast of all messages)
       ↓
A works normally, broadcasts everything to B via agent team
B continuously compacts what it receives
       ↓
A hits compaction threshold (~80%)
       ↓
User kills A, switches to B
B is warm: first 40% compacted + rest raw
       ↓
B spawns new shadow Agent C
Repeat forever
```

## Key Mechanics

### 1. No Blocking Compaction

The active agent never compacts. It works until full, then dies. Compaction happens in the shadow agent during idle time.

### 2. Compaction Is the Signal

No need to count tokens. When the active agent triggers compaction — that's your signal to swap. The user kills it and switches to the shadow.

### 3. Agent Teams for Broadcast

Agent teams (e.g. Maestri) allow agents to communicate. The active agent's messages are broadcast to the shadow agent in real time.

### 4. Tunable Chunk Size

- 20% chunks: spawn 4 shadow agents, more redundancy, higher cost
- 40% chunks: spawn 1 shadow agent, cheaper, more info loss in compacted prefix
- 40% is the practical sweet spot

## Tradeoffs

| | Traditional Compaction | Shadow Agent Relay |
|---|---|---|
| Blocking | Yes, 10-30+ seconds | Never |
| Info loss | High (compacts 95% at once) | Lower (compacts 40% incrementally) |
| Cost | 1x | ~2x (shadow agent running) |
| User experience | Interrupted | Seamless (manual swap) |
| Cumulative degradation | Bad (summary of summary of summary) | Better (only oldest chunk is compacted) |

## Limitations

- **Manual swap** — user must kill and switch today. Could be automated.
- **Broadcast overhead** — shadow agent receives everything, doubling token cost.
- **Identity continuity** — shadow agent must seamlessly continue. May need context about "you are continuing agent A's work."

## Existing Solutions

**External tools:**
- **Microsoft Agent Framework (ADK)** — async compaction triggered at configurable thresholds, writes summaries as "compaction action events." Closest to background compaction, but still single-agent.
- **OpenAI Agents SDK** — session-based memory with handoff mechanism. Supports "nested handoff history" that collapses prior transcripts into summary blocks on agent swap.
- **CHAP (NDSS 2026 paper)** — agents work in shifts, passing compressed session states to fresh instances. Most directly matches the relay concept, designed for long-running penetration testing agents.
- **LangChain / Azure Logic Apps** — multi-agent handoff patterns with context preservation.

**Claude Code built-in:** `/compact` for manual trigger. Automatic at ~95%. No background compaction, no relay, no agent handoff.

**Gap:** Nobody does continuous shadow-agent compaction with relay handoff for interactive coding sessions. CHAP is the closest concept but targets autonomous agents, not human-interactive ones. The shadow relay pattern for Claude Code is novel.
