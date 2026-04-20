---
name: register-project
description: Use when the user wants to "register a project", "add a project", "save a project", or track a new/existing project in the Obsidian vault.
---

# Register Project

Register a project by adding an entry to `${user_config.vault}/README.md` and guiding sandbox path setup. If the user specifies a different vault, use that instead.

## Usage

The user provides a project name and path, and optionally a description. Examples:

- `/wiki:register-project poker ~/projects/poker`
- "register my career project at ~/career"

## Behavior

Spawn the `register-project` agent with the following prompt:

```
Register the following project:
- Name: <name>
- Path: <path>
- Description: <description if provided>
```

If the user provides multiple projects, spawn one agent per project in parallel.

## After Completion

Confirm to the user which projects were registered and the sandbox guidance provided.
