# Host Integration Guide

Integration patterns for agent discovery across development tools.

## Host Declaration

`<target-project_root>/AGENTS.md` § Host Support lists the hosts for this project. Create and check discovery links only for declared hosts. Do not search the system for host installations. If a host's directory exists but the host is not declared, ask the user before adding it.

## VS Code Copilot

Symlink path: `<target-project_root>/.github/agents` → `../agents`

- A directory symlink points to the project's `agents/` folder.
- Symlink target: `../agents` (relative from `.github/agents`).
- VS Code scans `.github/agents/*.agent.md` for discovery.

## Claude

Use the same directory-symlink pattern as VS Code: `<target-project_root>/.claude/agents` → `../agents`. Claude is not installed in this environment, so its discovery is not verified here.

## OpenCode

Symlink path: `<target-project_root>/.opencode/agents/` (directory with file-level symlinks)

- Create individual symlinks inside `.opencode/agents/`:
  ```bash
  mkdir -p <target-project_root>/.opencode/agents
  ln -s ../../agents/<target-slug>.agent.md <target-project_root>/.opencode/agents/<target-slug>.md
  ```
- Symlink target: `../../agents/<slug>.agent.md` (relative from `.opencode/agents/`).
- **Filename is conventional.** Any `*.md` file in the directory is discovered; the tested OpenCode (v2.5.1) does not compare the filename with the agent slug. Use `<slug>.md` to keep link and agent readable together.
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
- `permissions: []` — **only to enable V2 schema**. OpenCode treats a file with `tools` but without `permissions` as V1 schema and rejects the agent ("Expected an object"). The empty array activates V2 mode, making the agent compatible with OpenCode. The array itself is not used for permission filtering.
- `tools: [...]` — array of allowed tools
- Optional: `agents: [...]` if the agent delegates to other named agents

## Tool-Neutral Naming

Use neutral tool names that exist in both VS Code and OpenCode:
- `read` (not `read_file`)
- `search` (not `code_search`)
- `edit` (not `replace_string_in_file`)

Reference tool-specific sections (e.g. "VS Code Tool Notes") only in tool-specific files.

## Verification

After creating symlinks:

```bash
ls -la <target-project_root>/.github/agents
ls -la <target-project_root>/.opencode/agents/
```

Both must show symlinks pointing to existing files. Use `readlink` to check the target:

```bash
readlink <target-project_root>/.opencode/agents/<slug>.md
# Expected: ../../agents/<slug>.agent.md
```

OpenCode agent discovery (may take a few seconds to update after creating symlinks):

```bash
opencode debug agents | jq -r '.[] | .id'
```

Expected: agent IDs from all `.agent.md` files appear, along with the built-in agents (`build`, `compaction`, `explore`, `general`, `plan`, `summary`, `title`).

## Common Issues

**Symlinks broken:** Check both the `.github/agents` directory symlink and the `.opencode/agents/` file symlinks. Run `ls -la` and verify each symlink resolves to an existing file.

**Agents not discovered:** Wait 2–3 seconds after creating symlinks. Re-run `opencode debug agents`.

**Wrong agent ID:** The ID comes from `frontmatter.name`, not the filename. If the ID is wrong, correct the `name` field in the agent file.

**V1 schema error:** If agents are skipped with "Expected an object", add `permissions: []` to enable V2 schema.