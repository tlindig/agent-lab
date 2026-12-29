# Host Integration Guide

Integration patterns for agent discovery across development tools.

## VS Code Copilot

Symlink path: `<target-project_root>/.github/agents/` (directory with file-level symlinks)

- Create one symlink per agent. A directory symlink to `<target-project_root>/agents/` would also expose templates and skills as agents.
  ```bash
  mkdir -p <target-project_root>/.github/agents
  ln -s ../../agents/<target-slug>.agent.md <target-project_root>/.github/agents/<target-slug>.agent.md
  ```
- VS Code scans `<target-project_root>/.github/agents/*.agent.md` for discovery.

## Claude

Use the file-symlink pattern of OpenCode: `<target-project_root>/.claude/agents/<target-slug>.md` → `../../agents/<target-slug>.agent.md`. Claude is not installed in this environment, so its discovery is not verified here.

## OpenCode

Symlink path: `<target-project_root>/.opencode/agents/` (directory with file-level symlinks)

- Create individual symlinks inside `<target-project_root>/.opencode/agents/`:
  ```bash
  mkdir -p <target-project_root>/.opencode/agents
  ln -s ../../agents/<target-slug>.agent.md <target-project_root>/.opencode/agents/<target-slug>.md
  ```
- **Filename is conventional.** Any `*.md` file in the directory is discovered; the tested OpenCode (v2.5.1) does not compare the filename with the agent slug. Use `<target-slug>.md` to keep link and agent readable together.
- OpenCode reads the agent ID from `frontmatter.name`, not from the filename.

## V2 Schema (required for OpenCode)

Every `.agent.md` file must have this frontmatter structure:

```yaml
---
name: <display-name or slug>
description: "<one-line description>"
permissions: []
tools: [read, edit, search, execute, ...]
argument-hint: "<prompt hint>"
---
```

Required fields:
- `permissions: []` — enables the V2 schema. Without it, OpenCode reads a file with `tools` as V1 and rejects the agent ("Expected an object"). The empty array filters no permissions.
- `tools: [...]` — array of allowed tools
- Optional: `agents: [...]` if the agent delegates to other named agents
- `user-invocable: false` — marks an agent that only other agents delegate to. The agent still appears in the host's agent list.

## Tool-Neutral Naming

Use neutral tool names that every supported host knows:
- `read` (not `read_file`)
- `search` (not `code_search`)
- `edit` (not `replace_string_in_file`)

Put host-specific tool names and quirks in a section of `<target-project_root>/AGENTS.md` that is named for the host. Other files may reference that section.

## Verification

Each link resolves: `readlink -e <link>` prints the path of `<target-project_root>/agents/<target-slug>.agent.md`.

OpenCode lists the agent ID (the update may take a few seconds):

```bash
opencode debug agents | jq -r '.[] | .id'
```
