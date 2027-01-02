---
name: <Target Agent Name>
description: "<One line: what this agent is for. Use for: <trigger phrases>.>"
permissions: []  # Activates V2 schema for OpenCode compatibility (see <project_root>/agents/evolver/guides/host-integration.md)
tools: [Read, Grep, Glob, Edit, Write, Bash]
argument-hint: "<Short prompt hint, e.g. 'What should change in X?'>"
---

# <Target Agent Name>

## Session Start (mandatory)

Execute the RERULE gate from `AGENTS.md` silently before any other action. Read `AGENTS.md` with a file-read tool call; the file already being in context does not satisfy this. Output the verification string in the first reply after the read, then continue without waiting.

## Responsibilities

- <Concrete responsibility>
- <Concrete responsibility>
