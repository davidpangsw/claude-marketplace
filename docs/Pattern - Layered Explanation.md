# Design Pattern: Layered Explanation

**Problem:** When explaining something complex — a system, a process, a framework — AI explains everything linearly, dumping all details at once. Humans can't navigate it.

**Solution:** Force Claude to produce a navigable, layered explanation — not a textbook chapter, but a map.

## Layers

### 1. Big Picture First

One sentence. What is this thing? What does it do? Why does it exist?

### 2. Self-Explanatory Map

A list or diagram of components/parts where:
- Each component is named clearly enough that you know what it does without reading further
- Relationships between components are visible
- No deep detail — just enough to orient

This map must be self-explanatory on its own. If someone reads only the map and nothing else, they should understand the structure.

### 3. Zoomable Deep Dives

Each component in the map can be expanded into its own explanation. Human chooses where to go deeper — not AI.

## Applies To

Not just software architecture. Any complex thing with multiple parts:
- Business processes
- Legal frameworks
- Scientific concepts
- Organizational structures
- Technical systems

## Existing Solutions

**External tools:** None found. No framework produces navigable, non-linear, zoomable layered explanations. Documentation tools (Notion, Confluence) provide structure but don't guide AI to produce layered content.

**Claude Code built-in:** None.

**Gap:** This pattern is entirely novel. No existing tool or framework addresses the specific problem of making AI produce multi-layered, navigable explanations of complex systems.

## Composes With

- [[Pattern - Effective Explanation To Human]] — each layer uses the same techniques (analogy, gap-based, template)
- [[Pattern - Forced Sequential Execution]] — force the layers to be produced in order: big picture → map → deep dives as separate artifacts
