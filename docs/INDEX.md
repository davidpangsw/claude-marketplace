# Pattern Landscape

Comparison of our patterns against existing solutions — both external tools and Claude Code built-in features.

| Pattern | External Solutions | Claude Code Built-in |
|---|---|---|
| [[Pattern - Forced Sequential Execution]] | Prompt Chaining (well-known). LangChain, CrewAI, Dust.tt implement artifact-dependency chains. | `/plan` (partial — plan before act, but no artifact chaining). `/batch` skill (partial — plan then parallel execute). |
| [[Pattern - Forced Compliance]] | Guardrails AI, Instructor, Outlines, LMQL for template enforcement. CrewAI/AutoGen "critic" pattern for reviewer agents. | CLAUDE.md (attempted — but Claude ignores it). |
| [[Pattern - Quality Assurance]] | Partial. "LLM-as-a-Judge" concept. DeepEval, Bedrock AgentCore for scoring. No dedicated tool for clean-context reviewer with assumption hunting and bad-pattern knowledge. | `/simplify` skill (partial — reviews code quality, then fixes). `/agents` (infrastructure only — no review logic). |
| [[Pattern - Effective Explanation To Human]] | Partial. CO-STAR framework for structuring prompts. No dedicated analogy-first, gap-based system. | None. |
| [[Pattern - Layered Explanation]] | **None found.** No framework for navigable, non-linear, zoomable layered explanations. | None. |
| [[Pattern - Prompt Benchmarking]] | promptfoo (direct match). Also LangSmith, Maxim AI, Braintrust. Well-served. | None. |
| [[Pattern - Interactive Teaching]] | Khanmigo (Khan Academy's product). Socratic tutor role-prompting is widespread. | None. |
| [[Pattern - Branch-Driven Documentation]] | CI/CD hooks for doc triggers. ReadMe.io, Mintlify for auto-generated API docs. No AI-driven living narrative docs per commit. | None. |
| [[Pattern - Continuous Compacting]] | Microsoft ADK (async compaction). OpenAI Agents SDK (handoff with nested history). CHAP (shift-based relay for autonomous agents). | `/compact` (manual). Auto at ~95% (blocking). No background or relay compaction. |
