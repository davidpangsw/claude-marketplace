# Design Pattern: Effective Explanation To Human

**Problem:** AI explanations are often walls of text, oversimplified, full of jargon, or explaining what you already know instead of what you actually asked.

**Solution:** Domain-specific techniques that force Claude to produce explanations a human can actually use.

**For complex systems**, see [[Pattern - Layered Explanation]].

## Techniques

### 1. Template/Example ([[Pattern - Forced Compliance]])

Show Claude what a good explanation looks like. "Explain like this example: [good explanation]." Claude imitates structure better than it follows abstract rules about clarity.

### 2. Stepwise Explanation ([[Pattern - Forced Sequential Execution]])

Force a sequence:
1. Write what the reader already knows → `context.md`
2. Read `context.md`, identify the knowledge gap → `gap.md`
3. Read `gap.md`, explain only the gap → `explanation.md`

Prevents Claude from dumping everything it knows.

### 3. Review ([[Pattern - Quality Assurance]])

A second agent checks: "Would a human actually understand this? What's still unclear? What was explained that didn't need to be?"

### 4. Force an Analogy

"Explain using a real-world analogy first, then the technical detail." Analogies are harder to bullshit than abstract explanations — they either click or they obviously don't.

## Existing Solutions

**External tools:** CO-STAR framework structures prompts for better output (Context, Objective, Style, Tone, Audience, Response). It's partial — it addresses prompt structure generally, not explanation-specific techniques like analogy-first or gap-based explanation.

**Claude Code built-in:** None.

**Gap:** No dedicated framework for producing good explanations specifically — analogy-first, gap-based, prerequisite identification. CO-STAR is the closest but it's a general prompt structuring tool, not explanation-focused.
