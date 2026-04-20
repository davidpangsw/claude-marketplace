# Design Pattern: Knowledge Architecture

**Problem:** A company has knowledge scattered across docs, runbooks, tribal knowledge, and decisions. AI needs to search, retrieve, and maintain this knowledge effectively. RAG solves search with embeddings, but markdown-based knowledge bases have no established approach — AI greps blindly, reads wrong docs, gets misled by stale content, and can't tell which doc is authoritative.

**Solution:** Structural conventions on top of markdown that make the knowledge base navigable by AI without embeddings.

## Techniques

### 1. Tiered INDEX Navigation

A tree of index files. AI traverses top-down — never greps the whole base.

```
knowledge/
  INDEX.md              ← root: lists all domains with one-line descriptions
  engineering/
    INDEX.md            ← domain: lists all topics in engineering
    deploy-process.md
    incident-response.md
  product/
    INDEX.md
    pricing-model.md
```

Root INDEX → domain INDEX → target doc. Max 2-3 hops. AI reads the root, picks the right domain, reads that INDEX, picks the right doc. No search needed for known topics.

### 2. Frontmatter Contract

Every doc has standardized YAML frontmatter. AI uses this for filtering, trust, and freshness — not just humans.

```yaml
---
owner: @jane
last_verified: 2026-03-15
status: active        # draft | active | deprecated
tags: [deploy, CI, production]
supersedes: old-deploy-process.md
---
```

- `owner` — who's responsible. AI knows who to flag for review.
- `last_verified` — when a human last confirmed this is still true. Not "last edited" — last verified.
- `status` — AI skips deprecated docs, treats drafts with low confidence.
- `supersedes` — explicit chain of authority. Resolves contradictions.

### 3. Single Source of Truth

Each topic has exactly one canonical doc. Other docs link to it — never duplicate content.

- If two docs contradict, the one with `supersedes` or more recent `last_verified` wins
- Duplication is the root cause of stale knowledge — eliminate it structurally
- Cross-references use links, not copy-paste

### 4. Freshness Enforcement

Docs have review deadlines. Staleness is surfaced, not hidden.

- `last_verified` older than N days → AI flags as potentially stale
- CI or a scheduled agent can scan for overdue docs and notify owners
- Deprecated docs stay in the base (for history) but are clearly marked — AI deprioritizes them

### 5. Scoped Search as Fallback

When INDEX navigation doesn't cover it (new topic, cross-cutting concern), search is scoped — not open-ended.

- AI greps within a specific domain directory, not the whole base
- Frontmatter tags narrow scope further: "search docs tagged `deploy` in `engineering/`"
- [[Pattern - Controlled Navigation]] applies directly here

## Key Challenge: Who Maintains It?

The knowledge base is only as good as its freshness. Humans won't maintain it. Three options:

1. **Human-triggered** — someone updates a doc, AI validates structure and links
2. **Event-triggered** — a deploy happens, AI checks if the deploy runbook still matches reality ([[Pattern - Branch-Driven Documentation]])
3. **Scheduled sweep** — AI periodically scans for staleness, drafts updates, human approves

All three can coexist. The pattern doesn't prescribe one — it provides the structure that makes any of them possible.

## Existing Solutions

**RAG-based tools:** LlamaIndex, LangChain, Pinecone — solve search via embeddings but lose document structure. GraphRAG (Microsoft Research) is a hybrid — builds a knowledge graph of entities and relationships on top of documents, then uses graph traversal for retrieval. Closest to combining structure with search.

**Enterprise knowledge management:** Guru has verification workflows, expiration dates, and single-source-of-truth enforcement — closest to the frontmatter contract and freshness enforcement described here, but it's a proprietary SaaS, not markdown-native. Tettra and Slite offer AI-powered team wikis with similar staleness features. Notion AI and Confluence + Atlassian Intelligence add semantic search over existing wikis but don't enforce structural conventions.

**Markdown-specific tools:** Obsidian + Smart Connections adds embeddings over local markdown vaults (hybrid approach). Dendron enforces hierarchical schemas on markdown notes — closest to the tiered INDEX structure. Backstage TechDocs (Spotify) provides a markdown-based developer portal with catalogue-style navigation. MkDocs and Docusaurus generate searchable sites from markdown but search is keyword-based.

**AI memory systems:** Letta (MemGPT) and mem0 provide memory layers for AI agents with structured storage. Claude Code's memory uses markdown files for persistence. These solve "AI remembering things" but not "company knowledge base that AI can navigate."

**Claude Code built-in:** None.

**Gap:** No existing tool combines markdown-native structural conventions (tiered INDEX, frontmatter contract, single source of truth, freshness enforcement) designed specifically for AI agent navigation. Guru comes closest on the process side (verification, expiry, authority) but isn't markdown-native. GraphRAG comes closest on the retrieval side but requires an embedding pipeline. The pure-markdown structural approach — navigable without any external infrastructure — is the gap.

## Composes With

- [[Pattern - Controlled Navigation]] — the INDEX hierarchy and scoped search are direct applications
- [[Pattern - Branch-Driven Documentation]] — event-triggered maintenance of knowledge docs
- [[Pattern - Quality Assurance]] — review agent validates doc accuracy, hunts for contradictions across docs
- [[Pattern - Forced Sequential Execution]] — enforce the INDEX → domain → doc navigation path as an artifact chain
