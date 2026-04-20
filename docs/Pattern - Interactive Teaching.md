# Design Pattern: Interactive Teaching

**Problem:** Same as [[Pattern - Effective Explanation To Human]] — AI is bad at making humans understand things. But instead of producing a better document, this pattern uses conversation.

**Solution:** AI acts as a teacher, not a writer. It guides the human through understanding using proven education strategies.

## Techniques

### 1. Socratic Method

Ask provoking questions instead of giving answers. Force the human to think, not just read.

### 2. Scaffolding

Start from what the human already knows. Build up one concept at a time. Don't jump to the conclusion.

### 3. Check Understanding

"Can you explain it back to me?" — if the human can't, back up and try a different angle.

### 4. Adjust Based on Response

If the human is lost, simplify. If they get it, move on. The path isn't fixed — it adapts to the learner.

## Key Difference from Explanation Patterns

| | Explanation | Interactive Teaching |
|---|---|---|
| Output | Document/artifact | Conversation |
| Who leads | Human asks, AI answers | AI asks, human answers |
| Feedback loop | None (one-shot) | Continuous (back and forth) |
| Goal | Produce a good explanation | Produce understanding |

## Existing Solutions

**External tools:** Khanmigo (Khan Academy) is a product built on this exact idea — AI as Socratic tutor. Socratic tutor role-prompting is widespread in prompt engineering communities. The techniques are well-known in education.

**Claude Code built-in:** None.

**Gap:** Small for the concept itself. The value is in combining it with our other patterns — using Layered Explanation to decide zoom level, and Effective Explanation techniques within the conversation.

## Composes With

- [[Pattern - Layered Explanation]] — teacher can use layered structure to decide what zoom level to teach at
- [[Pattern - Effective Explanation To Human]] — when a concept needs a direct explanation within the conversation, use those techniques (analogy, gap-based)
