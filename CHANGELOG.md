# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Reviewer Agent: read-only subagent. The Evolver delegates the check of rule text proposals to it.
- Evolver `validate.md` and `host-integration.md`: `permissions` may hold rules.
- Behavior tests in `tests/<slug>.md`. Evolver `apply-learnings.md` tests a behavior fix before and after the change.

### Changed

- `.github/agents` and `.claude/agents` become directories of file symlinks (like `.opencode/agents`), so templates and skills no longer appear as agents in the VS Code agent picker. `host-integration.md`, `evolver.agent.md`, `rename-agent.md`, `validate.md`, and `README.md` follow.
- Evolver `validate.md`: Host links is an Error and checks the link target; Completeness no longer requires the VS Code link; Path resolution lists more exemptions.
- Evolver skills: `rename-agent.md` asks before it trashes old host links; `create-agent.md` proposes a full `AGENTS.md` copy by default.
- Evolver `rename-agent.md`: updates references in all files, including those of other agents.
- Agent frontmatter lists Claude tool names, which Copilot accepts as aliases.
- `evolver.agent.md`: loads the guides index, reads `<project_root>/AGENTS.md` at session start, and prefixes file references.
- `host-integration.md` is shorter; both READMEs refer to all supported hosts.
- Evolver: changeable sets such as hosts are named by category or source; new rule in `evolver.agent.md`.
- `AGENTS.md`: a local read in the shell needs no announcement (Action gate). A missed announcement of an action that needs no confirmation is no RERULE trigger.
- `AGENTS.md`: tool rules name capabilities instead of VS Code tools; § VS Code Tool Notes is part of § Tool Use.
- Evolver `validate.md`: the Tool names check requires tool rules to name capabilities instead of harness tools or parameters.
- An agent with `user-invocable: false` has no own README; the README of its user-invocable caller explains it. Evolver `validate.md` checks this and that a caller states when to delegate; `create-agent.md`, `rename-agent.md`, `evolver.agent.md`, and both READMEs follow.
- Evolver `optimize.md` reports a finding only if the change prevents a mistake or saves notable context.
- Evolver `validate.md`: Host links requires each host's agent directory to be a real directory.
- `AGENTS.md` § Rule Reset Gate: the session start runs the gate silently; the agent outputs the verification string from the build rule in the first reply after reading `AGENTS.md` and continues without waiting; the string is the line `RERULE: Active Agent is <slug>` plus the Write gate steps, as plain text on separate lines, optionally inside a code fence. A user `RERULE` and a self-detected rule violation stay blocking; a missing, late, or incorrect session-start verification string is no RERULE trigger. § Communication: in a delegated run the caller is the addressee for outputs, questions, and confirmations; without a follow-up channel the subagent ends its run with the question in its reply.
- Session Start blocks (`evolver.agent.md`, `reviewer.agent.md`, `agent.template.md`) use the silent form; `validate.md` Session Start check follows; `create-agent.md` Step 4 no longer picks a Session Start block; `apply-learnings.md` § Test run drops the session-start approval. Existing Target Agents need the silent Session Start block to pass the check.
- Behavior tests: T4 without the session start reply; new case T6 for the silent session start.

## [0.13.0] - 2026-12-13

### Added

- `agents/evolver/guides/host-integration.md` with `guides/INDEX.md`: agent-discovery patterns for VS Code, OpenCode, and Claude, including the V2 schema (`permissions: []`, `user-invocable`).
- `AGENTS.md` § Host Support: declares the hosts whose agent discovery this repo sets up.
- `AGENTS.md` § Rule Reset Gate: RERULE choices use letters with a Skip option.

### Changed

- `.opencode/agents` becomes a directory of file symlinks (`.opencode/agents/evolver.md`), so OpenCode no longer scans skills and templates as agents.
- `create-agent.md`, `rename-agent.md`, `validate.md`, and `sync-agents-md.md` resolve hosts through the § Host Support declaration instead of per-host prose.
- `agent.template.md` and `evolver.agent.md`: frontmatter matches the V2 schema.
- `host-integration.md`, `create-agent.md`, and `extend-agent.md`: placeholders unified to `<target-slug>`, `user-invocable` documented, duplicate host-declaration text and the unreferenced Common Issues section removed.

## [0.12.0] - 2026-12-08

### Added

- Symlinks `.claude/agents`, `.github/agents`, and `.opencode/agents` point to `agents/` so OpenCode, Claude Code, and Copilot CLI resolve the agent files.

### Changed

- Agent files moved from `.agents/` to `agents/` so OpenCode and Claude Code find them without per-tool configuration.
- `AGENTS.md` Write gate: the self-correction exception treats the gap as a finding per § Learnings instead of logging it in `LEARNINGS.md`.
- `evolver.agent.md` § Validation Discipline: the reference search also covers other content and a key term of it, not only sections, headings, and files.
- `extend-agent.md` step 3: the draft check refers to § Validation Discipline, which covers all `validate.md` checks.

## [0.11.0] - 2026-11-18

### Added

- `AGENTS.md` VS Code Tool Notes "File writes": states that no editor tool deletes files.

### Changed

- `evolver.agent.md` § General Rules → KISS+DRY+STE check: the agent compares the draft with each point of the criteria sources and shows the result per criterion; the fixed line `Check: KISS ok · DRY ok · STE ok` is removed. Six skills say "Apply the KISS+DRY+STE check" instead of "Add the … check line".
- `evolver.agent.md` § Writing Style: rule text describes only what is in effect now and needed; statements about earlier states are deleted.
- `evolver.agent.md` § When to Extract: content that `AGENTS.md` references goes to `agents/shared/`.
- `validate.md`: Shared use accepts an `AGENTS.md` reference; new Shared placement check.

## [0.10.0] - 2026-11-17

### Changed

- `AGENTS.md`: the `## Repository Structure` table is removed. A project that copies `AGENTS.md` no longer gets the table, so `validate.md` Structure match applies only where a project keeps it.
- `sync-agents-md.md` Step 3: the first matching bullet decides; a diff where both sides differ and neither is newer goes to the user.

## [0.9.0] - 2026-11-13

### Added

- `evolver.agent.md` § Writing Style: keep change history in version control and comment only on non-obvious behavior or a hazard; `validate.md` Comments check enforces it.
- `AGENTS.md` § Plan Gate: the agent presents a plan before multi-step work and states a step's number and action before it runs the step. A skill's steps are plan steps. Plan approval counts as Write gate approval only for the named files. In a delegated run the caller approves and delegates a write only after the user approved it.
- Scripts: `extend-agent.md` and `evolver.agent.md` § When to Extract cover per-agent scripts; `validate.md` Folder roles states that scripts hold deterministic code and no rule logic.
- `create-agent.md` asks whether users call the agent directly; `agent.template.md` offers the silent Session Start form for `user-invocable: false`.

### Changed

- `evolver.agent.md` § General Rules: "Write rules as positive instructions" allows an explicit exclusion ("without", "excluding").
- `AGENTS.md` § Communication: a session ends with a summary and the open tasks; a cut list ends with `…`. § Failed Attempts: when stopping, name the assumption most likely wrong. Action gate: the action of a shell command names its working directory as an absolute path.
- KISS+DRY+STE check: each proposal ends with the line `Check: KISS ok · DRY ok · STE ok`; `validate.md`, `optimize.md`, `apply-learnings.md`, `sync-agents-md.md`, `extend-agent.md`, and `create-agent.md` reference the check at the step that presents a proposal.
- `AGENTS.md` § VS Code Tool Notes: inline scripts with `!` in double quotes (use a quoted heredoc), stale search index after a deletion, absolute `includePattern` in a multi-root workspace.

## [0.8.0] - 2026-10-28

### Added

- `optimize.md` Pass 2 checks the order and the catch-all branch of condition lists; `apply-learnings.md` and `sync-agents-md.md` follow it.
- `AGENTS.md` § Failed Attempts: after two failed attempts the agent changes the approach once, then stops and reports to the caller.
- `validate.md`: the File Map lists `agents/<target-slug>/scripts/`.

### Changed

- `AGENTS.md` § Learnings: a finding takes the first matching branch (rule not followed → RERULE; rule ambiguous → reword; no rule → filter unexpected, preventable, relevant; otherwise analyze and ask).
- `AGENTS.md` invariant: every recommendation and warning needs a factual reason. Options gate: options use letters on the first and numbers on a nested second level; the recommended option carries `**(+)**`, each option to avoid `(-)`, and equal options stay unmarked.
- `AGENTS.md` Action gate: destructive actions are asked in a question that lists each action and nothing else; the agent does not delete files and asks to move a file to the trash with `gio trash`; the user deletes permanently.
- `validate.md`: Session Start accepts a silent RERULE for an agent with `user-invocable: false`; user-facing agents keep the blocking form.
- `optimize.md` Pass 1: dead content is relocated first and removed only if no load condition fits.

## [0.7.0] - 2026-10-20

### Added

- `validate.md`: Structure match check compares a Target Agent's files with the `## Repository Structure` table of its `AGENTS.md`.
- `validate.md`: Tool names check verifies that tools and parameters named in `AGENTS.md` § VS Code Tool Notes exist in the harness or are gated by a setting.
- `AGENTS.md` invariant: read a referenced file with a tool call before reporting it as applied or checked.

### Changed

- `AGENTS.md` Options gate: options follow the pattern `[id]. [option] — [reason]`; the recommended one starts with `**Recommended:**`.
- `AGENTS.md` § VS Code Tool Notes: `includeIgnoredFiles` needs a narrow `includePattern`; Post-write verification also checks markup structure and table line lengths; shorter `replace_string_in_file` note. The Repository Structure table no longer refers to the Evolver.
- `sync-agents-md.md` skips `## Repository Structure`; skills and `README-evolver.md` name `<project_root>/AGENTS.md` by path instead of "baseline".

## [0.6.0] - 2026-10-18

### Added

- Cross-agent `agents/shared/` level (`guides/`, `templates/`, `scripts/`) with a criterion for when content belongs there; `extend-agent.md` asks who uses the content; `validate.md` warns about a shared file that fewer than two agents use.
- Evolver checks: skill files over 500 lines are split; `optimize.md` flags steps that list several equal alternatives without a default.
- `apply-learnings.md` routes a skill candidate to `extend-agent.md`.

### Changed

- `validate.md`: mechanical checks determine results by tool or count; Completeness verifies the discovery symlink target (`readlink -f`); a skill file holds the Action only.
- Evolver rules tightened: Action/Trigger separation names its failure mode; redundant pointers, back-references, and negations removed; Skill Map rows give a one-line purpose; the `evolver.agent.md` description and Responsibilities cover renaming, `README-<target-slug>.md`, `LEARNINGS.md`, and `shared/`.
- `sync-agents-md.md`: dropped an opening sentence that contradicted Step 5.
- `optimize.md` Pass 3 moves only repeated rules to `AGENTS.md`.
- `LEARNINGS.md`: the entry-format comment allows a source finding in `Observed`.

## [0.5.0] - 2026-10-16

### Added

- `extend-agent.md`: adds a skill, guide, or template to a Target Agent and registers it in the folder's `INDEX.md`.

### Changed

- `apply-learnings.md` clusters entries by root problem, classifies scope, and routes generic fixes to the target's `AGENTS.md`.
- `sync-agents-md.md` compares both directions; target-only improvements become baseline candidates.
- `create-agent.md` asks for domain, workflow, and external systems; adds the agent to the target's `README.md`.
- `AGENTS.md`: Write gate self-correction exception; invariant to track open self-asked questions; Options gate checks for "or"; KISS and DRY sections; "Post-write verification" with a separate read; deletion via `rm`; template notation in Placeholder Conventions.
- `validate.md` Folder roles: guides state requirements on artifacts, not instructions. `optimize.md` presents each finding as a Write-gate proposal. The reference search covers plain names and path forms.

## [0.4.0] - 2026-10-15

### Added

- `create-agent.md` creates a missing `LEARNINGS.md`; `validate.md` checks it exists.

### Changed

- `LEARNINGS.md` entry-format comment (`Observed` / `Expected` / `Improvement`); `apply-learnings.md` reads the target project's file.
- `AGENTS.md`: tool-agnostic RERULE read step; Tool Use rule (shell only when no tool applies); the Action gate requires the concrete result an action should deliver; corrected hidden-directory note.
- `validate.md`: Session Start applies only if the target's `AGENTS.md` defines a RERULE gate; Trigger form became Skill index form; Path resolution exempts template names and generic file names.
- Skill Map rows describe a skill by purpose; skills that only other skills invoke are marked Internal.
- Validation Discipline: reference search before removing or renaming a section, heading, or file. `optimize.md` Pass 4 verbosity check covers every passage.
- `.gitignore` ignores `*.code-workspace`.

### Removed

- `scripts/validate.py`: mechanical checks run by reading the files.

## [0.3.0] - 2026-10-15

### Added

- Skills `create-agent.md` (extracted from `evolver.agent.md`) and `rename-agent.md`.
- `scripts/validate.py` (removed in 0.4.0); `validate.md` checks INDEX coverage and Trigger form.
- `AGENTS.md` VS Code Tool Notes "File writes": use the editor tools so the VS Code diff and undo stay intact.
- `README.md`: rationale for root-prefixed paths.

### Changed

- Evolver role: creates, analyzes, and optimizes a Target Agent that usually lives in another project; "Switching TargetAgent" replaces "one Target Agent per run"; full root-prefixed paths.
- Validation Discipline: every proposal is checked against `validate.md` and KISS+DRY+STE before presentation, using freshly read files.
- `validate.md`: mechanical and review checks; one Folder roles check; Language honors a user-requested language.
- `optimize.md` Pass 5 runs only after changes and ends with `validate.md`. `apply-learnings.md` processes only the Target Agent's slug.

### Removed

- `validate.md` checks Skill file structure, Duplication, Explicit invocation, and Placeholder conventions (covered by the DRY check, `optimize.md`, and Trigger form).
- Redundant sections in `evolver.agent.md` (Syncing AGENTS.md, Applying Learnings, Show-to-user check, Verify before reporting).

## [0.2.0] - 2026-10-14

### Added

- RERULE violation trigger offers a choice (RERULE / root-cause analysis + log / handoff prompt).
- Invariant: numeric values by calculation or tool, quality indicators confirmed by a second method.
- VS Code Tool Notes "Verify after write".
- `sync-agents-md.md`: aligns a Target Agent's `AGENTS.md` with the baseline and keeps deliberate deviations in a `## Project Deviations` registry.
- `evolver.agent.md` creates a missing target `AGENTS.md`; `validate.md` checks it exists.

### Changed

- Options gate: numbered or lettered list, each option with a recommendation, closed with the option identifier. Action gate: action and reason as visible chat text.

### Fixed

- `validate.md` Language and Session Start checks reference `<target-project_root>/AGENTS.md`; Session Start accepts a faithful translation.

## [0.1.0] - 2026-10-12

### Added

- Open-source project files: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue/PR templates, `.gitignore`.
- Quick Start section in `README.md`.
