# Design Pattern: Forced Compliance

**Problem:** Claude ignores explicit instructions and conventions — especially style rules, coding standards, and test conventions. Writing "ALWAYS", "YOU SHOULD", or detailed rule lists in CLAUDE.md doesn't work. Claude has strong habits from training data and will fall back on them over your instructions.

**Why it happens:** Written rules compete against deeply ingrained patterns from training. Claude "understands" the rules but reverts to its own style when actually writing code.

**Solutions:**

## 1. Templates and Examples

Don't describe what you want — show it. Claude imitates patterns much better than it follows written rules.

- Provide a concrete example file that follows your conventions
- "Write tests following the same pattern as `auth.test.ts`"
- A single good example beats 10 lines of instructions

## 2. Review Agent

A second pass that checks compliance and sends Claude back to fix violations.

- Spawn a review agent that knows the conventions
- It checks the output against the rules and rejects non-compliant code
- Claude won't follow rules proactively, but it will fix violations when called out specifically

**Best used together:** Template gets you 80% there, review agent catches the rest.

## Existing Solutions

**External tools:** Guardrails AI, Instructor, Outlines, and LMQL enforce output structure and schema compliance programmatically. CrewAI and AutoGen support a "critic" agent pattern where one agent reviews another's output.

**Claude Code built-in:** CLAUDE.md is the intended mechanism — write your conventions in the project's CLAUDE.md file and Claude should follow them. In practice, Claude frequently ignores CLAUDE.md rules, especially style and convention rules.

**Gap:** No existing tool combines template-based imitation with a dedicated review agent that checks compliance and rejects violations. The external tools focus on schema/structure, not coding conventions or style rules within a coding agent context.
