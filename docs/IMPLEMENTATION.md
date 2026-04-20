# Implementation Roadmap

Analysis of pattern dependencies and a prioritized build order for turning patterns into solutions.

## Pattern Groups

### Group A: AI Non-Compliance

These share the root problem: AI doesn't reliably do what you tell it.

| Pattern | Specific Problem | Technique |
|---|---|---|
| Forced Sequential Execution | AI skips/reorders steps | Chain of artifacts |
| Forced Compliance | AI ignores conventions | Templates + review agent |
| Quality Assurance | AI output is wrong | Separate reviewer with clean context |

Forced Compliance is a specialization of Quality Assurance — it's a review agent applied to conventions rather than correctness. These three could unify into a single enforcement solution: artifact chaining + templates + isolated review.

### Group B: AI Explanation

These share the root problem: AI-generated explanations are poor.

| Pattern | Specific Problem | Technique |
|---|---|---|
| Effective Explanation To Human | Explanations are walls of text | Analogy-first, gap-based, stepwise |
| Layered Explanation | Explanations are flat and linear | Big picture → map → zoomable deep dives |
| Interactive Teaching | One-shot docs don't teach | Socratic conversation, scaffolding |

Layered Explanation is a structural technique within Effective Explanation. Interactive Teaching is the same goal in a different medium (conversation vs. document). These could be one solution with modes.

### Group C: Agent Infrastructure

Distinct operational concerns with little overlap.

| Pattern | Problem | Technique |
|---|---|---|
| Continuous Compacting | Context fills up, blocks the user | Shadow agent relay |
| Controlled Navigation | AI reads irrelevant files | Module role manifests, OS-level invisibility |
| Branch-Driven Documentation | Docs go stale | Per-commit AI doc updates |

### Standalone

| Pattern | Problem | Status |
|---|---|---|
| Prompt Benchmarking | Can't measure prompt quality | Well-served by existing tools (promptfoo) |

## Dependency Graph

```
Forced Sequential Execution   ← BASE (referenced by almost everything)
    ↑
    ├── Quality Assurance (reviewer uses sequential checklist)
    │       ↑
    │       ├── Forced Compliance (QA applied to conventions)
    │       ├── Prompt Benchmarking (QA applied to prompts)
    │       └── Branch-Driven Documentation (review updated docs)
    │
    ├── Effective Explanation To Human (stepwise explanation)
    │       ↑
    │       ├── Layered Explanation (adds structure)
    │       │       ↑
    │       │       └── Interactive Teaching (adds conversation)
    │       │
    │       └── Controlled Navigation (INDEX files = layered nav)
    │
    └── Continuous Compacting (relay pipeline is artifact-chained)
```

## Build Order

### Phase 1: Foundations

1. **Forced Sequential Execution** — the base pattern. Almost everything depends on artifact chaining. Build this first and every subsequent pattern gets it for free.

2. **Quality Assurance** — the second base layer. Review is used by compliance, benchmarking, documentation, and navigation scoping. The clean-context reviewer with checklist + scoreboarding is the reusable primitive.

### Phase 2: High-Value Gaps

3. **Controlled Navigation** — largest gap in existing tooling. No existing tool provides role-based positive-list scoping per module. The orchestrator + Repomix + Docker combo is buildable today. Composes with both Phase 1 patterns.

### Phase 3: Compositions

4. **Forced Compliance** — falls out as QA + templates. Build a convention checker on top of the QA reviewer.

5. **Effective Explanation + Layered Explanation + Interactive Teaching** — unify into one solution with modes (document vs. conversation, flat vs. layered). Uses sequential execution for stepwise explanation and QA for review.

6. **Branch-Driven Documentation** — uses sequential execution for the pipeline, QA for reviewing updates, and layered explanation for the living document structure.

### Phase 4: Infrastructure

7. **Continuous Compacting** — novel but dependent on agent team support. Build when Claude Code agent teams mature.

### Deprioritized

8. **Prompt Benchmarking** — promptfoo and similar tools already cover this well. Low value to build ourselves. Document and point to existing tools.
