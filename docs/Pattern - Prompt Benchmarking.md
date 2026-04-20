# Design Pattern: Prompt Benchmarking

**Problem:** No way to measure whether a prompt is good or bad. It's all vibes — "this feels better." You can't improve what you can't measure.

**Solution:** A test harness for prompts. An orchestrator feeds prompts and inputs to clean subagents, then scores the output.

## Flow

```
Orchestrator
  ├── defines test cases (input + expected criteria)
  ├── spawns clean subagent with the prompt being tested
  ├── subagent produces output (no extra hints from orchestrator)
  ├── scores output against criteria
  └── repeats N times for consistency
```

## Core Rules

1. **Clean subagent** — subagent gets only the prompt + input. No leaking of expected answers, no hints, no additional context from the orchestrator.
2. **Predefined criteria** — scoring is against concrete, written-down success criteria. Not "does this look good."
3. **Multiple runs** — one success means nothing. Run N times, measure consistency. A fragile prompt that works 3/5 times is a bad prompt.
4. **Compare variants** — run prompt A vs prompt B on the same inputs and criteria. This is how you A/B test prompts.

## Existing Solutions

**External tools:** promptfoo is a direct match — it runs prompts against test cases and scores outputs. LangSmith, Maxim AI, and Braintrust also provide prompt evaluation and comparison pipelines. This space is well-served.

**Claude Code built-in:** None.

**Gap:** Small. promptfoo and similar tools cover this well. The value of our pattern is describing the concept for people who don't know these tools exist, and the emphasis on clean subagents (no context leakage).

## Composes With

- [[Pattern - Quality Assurance]] — use the QA reviewer as the scoring mechanism
- [[Pattern - Forced Sequential Execution]] — orchestrator follows a strict test → score → report pipeline
