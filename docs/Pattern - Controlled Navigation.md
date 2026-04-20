# Design Pattern: Controlled Navigation

**Problem:** AI searches for files using grep or similar tools, gets too many results, reads irrelevant files thinking they're related, wastes context, and sometimes gets misled by false matches. In multi-module projects, an agent working on auth has no business reading billing code — but nothing stops it.

**Why it happens:** AI has no sense of what's relevant — it sees a keyword match and reads the file. More results = more temptation to read "just in case." This burns context and introduces noise that can derail reasoning. There's no concept of "you're working on module X, stay in your lane."

**Key insight: invisible, not forbidden.** Blocking access (sandbox rules, permission denies) doesn't work well — the AI knows the file exists, keeps trying to access it, wastes turns on errors, and sometimes finds workarounds. The AI should never know the file exists in the first place.

**Solution:** Control what the AI can see and where it looks. Assign roles per module with explicit file access declarations. Prefer making out-of-scope files invisible over blocking access to them.

## Core Idea: Module Role Manifests

In a project with many modules, define a **role** for each module that declares:

- **Read/Write** — files the agent owns and can modify (e.g. `src/auth/**`)
- **Read-Only** — files the agent needs for context but shouldn't touch (e.g. `src/shared/**`, `docs/api-spec.md`)
- **Invisible** — everything else, the agent doesn't know it exists

```yaml
# Example: auth module role
role: auth
read_write:
  - src/auth/**
  - tests/auth/**
read_only:
  - src/shared/**
  - docs/api-spec.md
# everything else: invisible
```

This is RBAC for AI file access. Each module's agent gets a scoped view of the codebase — not a global search with "please ignore irrelevant files."

**Why this matters:**
- Agent can't waste context on irrelevant files — they don't exist in its world
- No accidental cross-module edits
- Shared files (utils, types, API specs) are readable but protected
- Scales with team boundaries — each team's agent sees what that team sees

## Supporting Techniques (soft to hard)

### 1. Naming Conventions (soft)

Use predictable, consistent names so the AI doesn't need to search at all.

- `SKILL.md`, `plugin.json`, `INDEX.md`, `CONTRIBUTING.md` — the AI knows what to look for by name
- If every module has the same structure, the AI navigates by convention, not by searching

### 2. INDEX / Catalogue Files (soft)

A single navigation file that maps what exists and where. The AI reads one file instead of grepping the whole project.

- Lists all components with short descriptions
- Links to the right files directly
- The AI reads the map, not the territory

### 3. Scoped Search Boundaries (soft)

Tell the AI which directories or files are relevant to the task. Constrain the search space.

- "Only look in `src/auth/`" instead of "find the auth code"
- Project-level config (e.g. CLAUDE.md) can declare which folders matter for which concerns
- Hierarchical AGENTS.md / CLAUDE.md per module directory — agent picks up module-specific context automatically
- Smaller search space = fewer false matches = less wasted context

### 4. Orchestrator-Decides Scoping (medium)

An orchestrator agent determines which files a worker agent can see, then spawns the worker with only those files.

**Approaches that exist today:**

| Approach | How It Works | Enforcement |
|---|---|---|
| Prompt injection | Orchestrator reads files, embeds contents in worker's prompt, removes filesystem tools (`disallowedTools: [Read, Bash, Edit, Write]`) | Hard — worker has no filesystem access |
| Repomix selective packing | `repomix --include "src/auth/**"` or `--stdin < filelist.txt` packs only relevant files. MCP server mode for dynamic packing | Hard — unpacked files are invisible |
| Tool restriction | Claude Code subagent `tools: [Read, Grep]` in YAML frontmatter — controls which tools, not which paths | Partial — can read any path |
| Worktree isolation | `isolation: worktree` gives each subagent its own git checkout | Hard for writes, but gets full repo |
| Dependency graph pre-indexing | Pre-index project deps, traverse 2-3 hops from the task to find minimal file set (3-5 files). 58-74% token savings | Soft — orchestrator decides |

**Best practical pattern today:** orchestrator identifies relevant files → Repomix packs only those → worker spawned with pack as context + filesystem tools removed. Hard enforcement, dynamic per-task scoping.

**Orchestrator advantage:** dynamic scoping per task, not just per module. "This bug touches auth + billing" → orchestrator gives the agent both.

**Real-world orchestration projects:**
- **Conductor** (conductor.build) — parallel Claude Code agents in separate worktrees
- **Gas Town** (Steve Yegge) — "Mayor" coordinator + "Polecats" workers + merge queue
- **Maestro** (RunMaestro) — agent orchestration with per-agent worktrees

### 5. OS-Level Invisibility (hard)

Use filesystem-level mechanisms to make irrelevant files truly invisible. Not blocked — nonexistent in the agent's world.

| Approach | True Invisibility | Platform | Notes |
|---|---|---|---|
| Docker / scoped volume mounts | Yes | Any | Most common. Mount only relevant dirs. Out-of-scope files don't exist in the container. |
| E2B / Daytona | Yes | Cloud | Ephemeral VMs per session. Only uploaded files exist. |
| bubblewrap (`bwrap`) | Yes | Linux | Lightweight. Allowlist-based mount filtering — anything not bound in is invisible. |
| mount namespaces (`unshare`) | Yes | Linux | What containers use under the hood. Process gets its own mount table. |
| OverlayFS / bind mounts | Yes | Linux | Selectively expose directories. Used in CI pipelines. |
| firejail | Yes | Linux | Similar to bwrap, common for sandboxing. |
| chroot | Yes | Linux | Coarse. Needs binary copies in the chroot. Rarely used alone. |
| macOS Seatbelt (`sandbox-exec`) | **No** | macOS | Files still appear in listings, just can't be read. What Claude Code uses on macOS. Weaker — AI sees and fights the block. |

**Docker with scoped mounts is the practical winner.** On Linux, `bwrap` is the lightweight alternative. On macOS, true invisibility is harder — Seatbelt only blocks access, doesn't hide existence.

**Strongest combo:** orchestrator decides scope → Docker mounts only the relevant dirs → agent spawned inside the container.

## Existing Solutions

**External tools:**
- **Instruction files** — every major AI coding tool reads a project-level config (CLAUDE.md, `.cursorrules`, `AGENTS.md`, `.github/copilot-instructions.md`, `.windsurfrules`, `.clinerules/`, `GEMINI.md`). Soft navigation guidance, not enforced.
- **Ignore files** — `.claudeignore`, `.cursorignore`, `.clineignore`, `.aiignore`, `.codeiumignore`, `.geminiignore`. All advisory, not OS-enforced. A proposed `.agentignore` standard exists but has no vendor adoption.
- **Structured codebase maps** — Aider's repo-map (tree-sitter-based function/class index), Windsurf Codemaps (AI-annotated hierarchical maps), Augment Code (real-time semantic index for 100M+ LOC repos). Improve navigation but don't restrict it.
- **MCP servers** — tree-sitter MCP servers, codebase-memory-mcp (knowledge graph), jCodemunch (symbol index with byte offsets). Structured code access instead of raw file search.
- **Meta's Context File System** — 50+ specialized AI agents pre-compute ~59 concise context files (~1000 tokens each) as navigation "compasses." Reduced tool calls by 40%.
- **Repomix** — packs codebases into AI-friendly bundles with `--include` glob filtering and `--stdin` for arbitrary file lists. MCP server mode for dynamic packing.
- **Container isolation** — Docker/DevContainers mount only relevant directories. E2B/Daytona for ephemeral cloud VMs.

**Claude Code built-in:**
- `CLAUDE.md` hierarchy (managed, project, user, local) for soft navigation guidance
- `.claude/rules/` with path-scoped glob patterns for conditional context injection
- Subagent `tools`/`disallowedTools` in YAML frontmatter for tool-level restriction
- `isolation: worktree` for per-subagent git checkout isolation
- OS-level sandbox (macOS Seatbelt / Linux bubblewrap) for bash commands
- Permission system (allow/deny) for Read/Edit/Write tools

**Multi-agent frameworks (CrewAI, AutoGen, LangGraph, OpenAI Agents SDK, Claude Agent SDK):** None have per-agent file visibility as a first-class feature. Teams approximate it via tool restriction, prompt injection, or container isolation.

**Gap:** No tool provides **role-based positive-list scoping per module** — "this agent role sees ONLY these files, can write ONLY these files." The cleanest approximation (orchestrator + Repomix + tool removal) works but requires manual assembly. As Addy Osmani notes: "None of the major coding agents expose the lifecycle hooks to make this architecture easy to build — you can approximate it with sub-agents and scoped context, but there's no clean solution yet."

## Composes With

- [[Pattern - Layered Explanation]] — INDEX files are layered: overview → component map → deep dives. The AI navigates layers instead of searching.
- [[Pattern - Forced Sequential Execution]] — force the AI to read the INDEX first, then navigate to specific files as chained artifacts
- [[Pattern - Quality Assurance]] — reviewer checks whether the AI stayed within scope and didn't read irrelevant files
- [[Pattern - Forced Compliance]] — role manifests are the rules, enforcement techniques ensure compliance

## Sources

- [Addy Osmani — The Code Agent Orchestra](https://addyosmani.com/blog/code-agent-orchestra/)
- [Addy Osmani — Stop Using /init for AGENTS.md](https://addyosmani.com/blog/agents-md/)
- [vexp.dev — Your AI Coding Agent Reads Too Many Files](https://vexp.dev/blog/ai-coding-agent-reads-too-many-files)
- [Repomix — Pack Your Codebase](https://repomix.com/)
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Claude Code Subagents Docs](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Agent Teams Docs](https://code.claude.com/docs/en/agent-teams)
