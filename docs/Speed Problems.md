# Speed Problems

My actual working speed with Claude Code is too slow. Before building more patterns, we need to face why. Below are the five places time is actually going.

## 1. Rebuilding skills instead of adopting community ones

I keep writing my own skills from scratch. Community skills exist but feel "not good enough" or "not fit for me."

**Possible read:** A real taste/fit problem — my workflows are specific and public skills are generic.

**Possible read:** Not-invented-here bias — I am avoiding the cost of reading and trusting other people's code, and paying a much larger cost rebuilding it.

**Question for discussion:** How do I tell the difference? What's the test for "this community skill is close enough, adopt and fork later" vs. "this really needs a custom skill"?

## 2. Claude ignores CLAUDE.md

I put rules in `CLAUDE.md` so I don't have to repeat them. Claude ignores them anyway. I end up restating instructions in every prompt — which is exactly what `CLAUDE.md` was supposed to prevent.

This is already named in our patterns as **Forced Compliance**. The pattern is acknowledged, but no solution is live yet. The cost is paid every single session.

**Question for discussion:** Is the fix (a) ship the Forced Compliance solution now — templates + review agent, (b) stop relying on `CLAUDE.md` and move rules into skills/hooks that actually execute, or (c) both?

## 3. Walls of text I can't parse — and that turn out to be wrong

Claude's outputs are long, flat, and hard to scan. Worse: after I slog through them, the answer is often wrong. So I pay the reading cost *and* the rework cost.

Two separate defects stacked:
- **Presentation:** no structure, no summary-first, no visible uncertainty.
- **Correctness:** confident tone on unverified claims.

We already have patterns aimed at both — **Effective Explanation To Human**, **Layered Explanation**, **Quality Assurance**. None are deployed to my day-to-day loop.

**Question for discussion:** What's the minimum viable version I can turn on this week? A default "summary-first + confidence tags" output contract would already cut reading time hard.

## 4. More skills = slower Claude

Each skill I add bloats the system prompt and the decision surface. Claude spends more time choosing which skill applies, and the context budget shrinks. My own toolbox is becoming a tax on every task.

**Possible fixes to discuss:**
- Prune aggressively — delete skills I haven't invoked in N weeks.
- Lazy-load skills by project, not globally.
- Merge overlapping skills into fewer, broader ones.
- Measure: which skills am I actually triggering? Which are dead weight?

**Question for discussion:** Do we have any data on which skills I actually use? If not, the first step is instrumenting that.

## 5. Outsourcing thinking backfires

When I'm lazy, I hand the thinking to Claude. Claude doesn't think — it picks the most plausible-looking pattern from training data and presents it confidently. I then spend longer debugging its plausible-but-wrong answer than I would have spent thinking myself.

This is the most expensive failure mode, because it's invisible until late.

**The uncomfortable conclusion:** Claude Code is a *typing* accelerator and a *search* accelerator. It is not a *thinking* accelerator. Treating it as one is the bug.

**Question for discussion:** What's the boundary rule? E.g. "I must write the one-line problem statement and the acceptance criteria myself before Claude touches it." What's the minimum thinking I must not outsource?

## What I want out of this discussion

A short list of concrete changes — not more patterns, not more docs — that I can turn on this week and measure next week. Ordered by expected time-saved-per-effort-to-ship.
