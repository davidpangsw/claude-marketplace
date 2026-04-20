# Contributing

## Adding a New Plugin

1. Create a directory under `plugins/` with your plugin name.
2. Add `.claude-plugin/plugin.json` with the plugin manifest:
   ```json
   {
     "name": "my-plugin",
     "version": "1.0.0",
     "description": "What it does",
     "author": { "name": "davidpangsw" }
   }
   ```
3. Add `skills/`, `commands/`, `agents/`, or `hooks/` as needed at the plugin root (never inside `.claude-plugin/`).
4. Register the plugin in `.claude-plugin/marketplace.json`:
   ```json
   {
     "name": "my-plugin",
     "description": "What it does",
     "source": { "source": "local", "path": "./plugins/my-plugin" }
   }
   ```

## Configuration

If your plugin needs user-specific values (paths, keys, etc.), use `userConfig` in `plugin.json`:

```json
{
  "userConfig": {
    "my_setting": {
      "type": "directory",
      "title": "My Setting",
      "description": "What this setting is for"
    }
  }
}
```

Reference values in plugin markdown files as `${user_config.my_setting}`.

Never hardcode machine-specific paths in plugin files.

## Skills vs Commands vs Agents

- **Skills** (`skills/<name>/SKILL.md`): Have frontmatter with triggers and descriptions. Can auto-activate based on user intent.
- **Commands** (`commands/<name>.md`): User-invoked only. Simpler format, no frontmatter required.
- **Agents** (`agents/<name>.md`): Specialized subagents invokable via the `Agent` tool.

All get namespaced as `plugin-name:name` when the plugin is installed.

## Versioning

Use [semantic versioning](https://semver.org/) in each plugin's `plugin.json`. Do not duplicate the version in `marketplace.json` — the plugin manifest is the source of truth.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>
```

Types: `feat`, `fix`, `refactor`, `docs`, `chore`, `style`, `test`, `ci`.

Scope is typically the plugin name (e.g. `wiki`, `sdlc`, `toolbox`).

Examples:

```
feat(toolbox): add sql skill
fix(wiki): correct vault path resolution
docs: update marketplace README
```

## Pre-Commit Checklist

Before committing, verify:

- [ ] No secrets, credentials, API keys, or tokens in staged files.
- [ ] No personal data or machine-specific setup details (e.g. usernames, local tool versions).
- [ ] No hardcoded absolute paths like `/Users/username` or `/home/username` — use `~` or `$HOME`.
- [ ] No `.DS_Store` or other OS-generated files are staged.
- [ ] Each plugin's `plugin.json` is valid JSON and the plugin is registered in `.claude-plugin/marketplace.json` (if user-visible).

## Testing Locally

```bash
# In Claude Code
/plugin marketplace add /absolute/path/to/this/repo
/plugin install <plugin-name>@davidpangsw-claude-marketplace
```
