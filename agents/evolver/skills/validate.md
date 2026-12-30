# Skill: Validate

## Procedure

### Step 1 — Build the File Map

Table `File | Load condition | Present`:

- `<target-project_root>/AGENTS.md` — always
- `<target-project_root>/agents/<target-slug>.agent.md` — always
- Host discovery links (symlinks) — per `<target-project_root>/AGENTS.md` § Host Support
- `<target-project_root>/README-<target-slug>.md` — only for a user-invocable agent (no `user-invocable: false` in its frontmatter)
- `<target-project_root>/LEARNINGS.md` — always
- `<target-project_root>/agents/<target-slug>/skills/INDEX.md`, `skills/<skill>.md` — if present
- `<target-project_root>/agents/<target-slug>/guides/INDEX.md`, `guides/<guide>.md` — if present
- `<target-project_root>/agents/<target-slug>/templates/INDEX.md`, `templates/<template>.md` — if present
- `<target-project_root>/agents/<target-slug>/scripts/<script>` — if present
- `<target-project_root>/agents/shared/guides/`, `templates/`, `scripts/` (`INDEX.md` in guides and templates) — if present

### Step 2 — Check Rules

Each check is a pass/fail against an existing rule; severity marks how serious a failure is. Improvements to things that already pass → `<project_root>/agents/evolver/skills/optimize.md`.

**Mechanical checks** — the result follows from the file contents alone. Determine each result by tool or count, then compare:

- **Completeness** (Error): `<target-project_root>/agents/<target-slug>.agent.md`, `<target-project_root>/AGENTS.md`, and `<target-project_root>/LEARNINGS.md` exist. `<target-project_root>/README-<target-slug>.md` exists for a user-invocable agent and is absent for an agent with `user-invocable: false`.
- **Host links** (Error): for every host listed in `<target-project_root>/AGENTS.md` § Host Support, the discovery links exist and resolve to `<target-project_root>/agents/<target-slug>.agent.md` (`readlink -f`), per `<project_root>/agents/evolver/guides/host-integration.md`; for a host that is not listed, no discovery links exist in `<target-project_root>`. If § Host Support is absent, check only hosts whose agent directories exist. For each listed host, the agent directory is a real directory: `test -d` passes and `test -L` fails.
- **V2 schema** (Warning, if § Host Support lists OpenCode): `<target-project_root>/agents/<target-slug>.agent.md` has a `permissions` list in its frontmatter, per `<project_root>/agents/evolver/guides/host-integration.md`
- **Session Start** (Error, only if `<target-project_root>/AGENTS.md` defines a RERULE gate): the Target Agent's `.agent.md` contains a "Session Start (mandatory)" section. Its first step executes that RERULE gate. For a user-invocable agent, the step blocks until the user confirms. For an agent with `user-invocable: false`, the step runs the gate silently as a scope change and does not wait. The wording is free.
- **INDEX coverage** (Error, if the folder exists): every file in `<target-project_root>/agents/<target-slug>/skills/`, `guides/`, and `templates/`, and in `<target-project_root>/agents/shared/guides/` and `templates/`, is listed in that folder's `INDEX.md`, and every `INDEX.md` row names an existing file
- **Shared use** (Warning, if `<target-project_root>/agents/shared/` exists): every file below it is referenced by two or more agents. Count the agents whose `<target-project_root>/agents/<slug>.agent.md` or files below `<target-project_root>/agents/<slug>/` contain the file name (`grep`). A reference in `<target-project_root>/AGENTS.md` satisfies this check.
- **Shared placement** (Warning): every guide, template, or script that `<target-project_root>/AGENTS.md` names lies below `<target-project_root>/agents/shared/` (see `<project_root>/agents/evolver.agent.md` § When to Extract). Check each file below `<target-project_root>/agents/<slug>/guides/`, `templates/`, and `scripts/` except `INDEX.md` with `grep` for its file name.
- **Skill index form** (Warning): every skill in `<target-project_root>/agents/<target-slug>/skills/INDEX.md` follows `<project_root>/agents/evolver.agent.md` § Skills. A skill file holds the Action only (see `<project_root>/agents/evolver.agent.md` § General Rules → Action/Trigger separation).
- **Path resolution** (Error): every file path in backticks uses the literal `<target-project_root>/` or `<project_root>/` prefix where it points into a project root; flag a bare reference (e.g. a bare AGENTS.md) without its prefix (see `<project_root>/agents/evolver.agent.md` § General Rules → Full path references). Exempt: the "Session Start (mandatory)" block; `<target-project_root>/README-<target-slug>.md` and its template (user-facing); `<target-project_root>/AGENTS.md` (copied between projects); a skill, guide, or template file name in a Skill Map, Guide Map, or Template Map; a path that continues a prefixed path in the same sentence; a generic file name that points to no specific file

**Review checks** — the result needs the agent's judgment:

- **Language** (Warning): `<target-project_root>/agents/<target-slug>.agent.md`, `<target-project_root>/README-<target-slug>.md` if present, and every file below `<target-project_root>/agents/<target-slug>/` are English, per `<target-project_root>/AGENTS.md` § Communication, unless the user requested another language for that file
- **README scope** (Warning): `<target-project_root>/README-<target-slug>.md` if present stays user-facing — purpose and usage only; no internal rules, decision logic, or process steps
- **Caller** (Error, only for an agent with `user-invocable: false`): another agent's `<target-project_root>/agents/<slug>.agent.md`, or one of its skills, states when to delegate to the Target Agent. If that caller lists `tools`, they include `Agent`. Its `permissions` and `agents` allow the delegation. The `<target-project_root>/README-<slug>.md` of a user-invocable agent whose delegation chain reaches the Target Agent explains the Target Agent.
- **Folder roles** (Warning, per existing folder, also below `<target-project_root>/agents/shared/`): `INDEX.md` has a routing table and no rule logic; skills hold executable steps, not reference material; guides hold reference material — they may state requirements on artifacts (what an output must contain) but hold no instructions to the agent (when to act, whom to ask, which step follows); templates follow the placeholder notation of `<target-project_root>/AGENTS.md` § Placeholder Conventions and hold no rule logic; scripts hold deterministic code and no rule logic
- **Structure match** (Warning, only if `<target-project_root>/AGENTS.md` has a `## Repository Structure` table): every file and folder from the File Map that is present matches a row path, reading `<slug>` as `<target-slug>` and `<project_root>` as `<target-project_root>`
- **Tool names** (Warning): a rule in `<target-project_root>/AGENTS.md` describes a tool by its capability, not by a harness tool or parameter name.
- **Comments** (Warning): every comment in a file below `<target-project_root>/agents/` follows `<project_root>/agents/evolver.agent.md` § Writing Style

### Step 3 — Report

```
### Errors (must fix)
| # | Check | File | Issue |
|---|-------|------|-------|

### Warnings (should fix)
| # | Check | File | Issue |
|---|-------|------|-------|
```

If none: state "All checks passed." Propose a concrete fix per violation. Apply the KISS+DRY+STE check to each proposal (see `<project_root>/agents/evolver.agent.md` § General Rules). Apply changes only after approval (Write gate).
