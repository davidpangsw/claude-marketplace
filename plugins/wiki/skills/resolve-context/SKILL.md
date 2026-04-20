---
name: resolve-context
description: Use when the user's prompt involves topics that may have existing notes in the Obsidian vaults, such as algorithms, backend concepts, tools, project details, or any domain knowledge. Also triggers on "resolve context", "check vault", "search notes", or "find related notes".
---

# Resolve Context

- [ ] Read `${user_config.vault}/README.md`
Search the Obsidian vault for knowledge relevant to the current prompt. If the user specifies additional vault paths, search those too.

## Behavior

Spawn the `resolve-context` agent with the user's prompt or topic as input:

```
Find relevant context for: <prompt or topic>
```

## After Completion

Present the relevant context found, then continue with the user's original task informed by that context.
