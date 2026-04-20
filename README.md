# Claude Marketplace

A personal [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) with plugins for prompt engineering, development workflow, and knowledge management.

## Plugins

| Plugin | Namespace | Description |
|--------|-----------|-------------|
| wiki | `wiki:` | Obsidian vault integration (resolve-context, register-project) |
| sdlc | `sdlc:` | Software development lifecycle workflow (develop, recursive) |
| toolbox | `toolbox:` | Reusable prompt engineering patterns (sql, teach, write-checklist) |

## Usage

Add this marketplace in Claude Code:

```bash
# From a local clone
/plugin marketplace add <path-to-this-repo>

# Or from GitHub (once published)
/plugin marketplace add davidpangsw/claude-marketplace
```

Install a plugin:

```bash
/plugin install wiki@davidpangsw-claude-marketplace
/plugin install sdlc@davidpangsw-claude-marketplace
/plugin install toolbox@davidpangsw-claude-marketplace
```

## Plugin Configuration

Some plugins require user-specific configuration. When installing a plugin that declares `userConfig` in its `plugin.json`, Claude Code will prompt for the values.

For example, the `wiki` plugin requires a default Obsidian vault path (`vault`).

## Repository Layout

```
.
├── .claude-plugin/
│   └── marketplace.json     # Marketplace manifest
├── plugins/
│   ├── sdlc/                # Each plugin has its own .claude-plugin/plugin.json
│   ├── toolbox/
│   └── wiki/
├── docs/                    # Prompt engineering patterns and notes
├── CONTRIBUTING.md
└── README.md
```

## Docs

The `docs/` folder contains prompt engineering patterns and notes that inform the plugins. See [`docs/INDEX.md`](docs/INDEX.md) for a table of contents.
