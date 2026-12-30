# Agent Learnings

<!-- Entry format:
## [YYYY-MM-DD] / [<slug>] — [Short title]

**Observed:** [What happened — concrete situation or mistake.]
**Expected:** [What the correct behavior is and why.]
**Improvement:** [Specific rule or procedure change to apply.]
-->

## 2026-12-09 / [evolver] — Proposal quality check missed the surrounding target context

**Observed:** A user-requested quality check reviewed proposed rule text mainly in isolation. It missed a historical observation that violated the Writing Style rule and initially classified a checker-capability mention as redundant without considering its role in the surrounding validation procedure.
**Expected:** A proposal is checked in the context of its target location. The review covers the surrounding section, the purpose of each passage, duplication of actionable content, and consistency with adjacent instructions.
**Improvement:** Extend the KISS+DRY+STE check in `<project_root>/agents/evolver.agent.md`: before presenting a proposal, read the surrounding target section and assess the resulting passage in context. Distinguish a duplicated rule from a necessary checklist entry or reference. Check historical wording against § Writing Style.

## 2026-12-14 / [evolver] — `gio trash` fails across mount points

**Observed:** `gio trash` on a symlink failed with "trash operations between system internal mount points are not supported". The Action gate names `gio trash` as the only deletion path and gives no fallback.
**Expected:** The agent reports the failure and lets the user choose, instead of improvising a removal.
**Improvement:** Add to the Action gate in `<project_root>/AGENTS.md`: "If `gio trash` fails, report the error and offer two options: the user deletes the item, or the user approves a rename. Do not use `mv` to another volume or `rm`." Propagate it with `<project_root>/agents/evolver/skills/sync-agents-md.md`.

## 2026-12-14 / [evolver] — Host discovery links must not expose non-agent files

**Observed:** A directory symlink from a host's agent folder to `agents/` made a template with `name:` frontmatter appear in the VS Code agent picker. After replacing the directory symlink with file symlinks, the entry disappeared (confirmed by the user).
**Expected:** A host sees only agent definitions.
**Improvement:** In `<project_root>/agents/evolver/skills/validate.md`, extend the Host links check: a discovery link that is a directory symlink to `agents/` fails the check. `<project_root>/agents/evolver/guides/host-integration.md` already prescribes file symlinks.

## 2026-12-14 / [evolver] — Commit swept in unrelated uncommitted changes

**Observed:** `git add -A` put earlier uncommitted rule changes into a commit about a different topic; the commit was split afterwards.
**Expected:** A commit holds one topic.
**Improvement:** Before a commit, run `git diff --stat` and compare each changed file with the files edited in this task. Ask about any other change.

## 2026-12-30 / [evolver] — Post-write checks skipped

**Observed:** Twice the mechanical checks after a write of rule text did not run, although the rule was in context.
**Expected:** The checks run after each write, independent of the model's attention.
**Improvement:** Turn the mechanical checks of `<project_root>/agents/evolver/skills/validate.md` into a script. Run it after each write and as a Git pre-commit hook.

## 2026-12-30 / [evolver] — A delegated agent can lack a caller

**Observed:** Creating and validating an agent with `user-invocable: false` does not require any agent to delegate to it.
**Expected:** Every delegated agent has a caller that states when to delegate. Otherwise the agent is dead content.
**Improvement:** In `<project_root>/agents/evolver/skills/create-agent.md`, add the delegation to the calling agent for such an agent. In `<project_root>/agents/evolver/skills/validate.md`, add a check that another agent's files reference it.

## 2026-12-30 / [evolver] — No criterion for script, hook, or rule

**Observed:** Mechanical checks stand as prose rules and were skipped.
**Expected:** Each requirement uses the most reliable means.
**Improvement:** Add to `<project_root>/agents/evolver.agent.md`: decidable by code and a later check suffices → script. Decidable by code and damage must be prevented → hook, with a rule as fallback. Needs judgment → rule.

## 2026-12-30 / [evolver] — Review findings have no threshold

**Observed:** One review of a small change returned 18 findings without separating required from optional ones.
**Expected:** A review does not grow the rules more than needed.
**Improvement:** In `<project_root>/agents/reviewer.agent.md` § Report, separate required from optional findings.

## 2026-12-30 / [evolver] — Optimize has no stop criterion

**Observed:** `<project_root>/agents/evolver/skills/optimize.md` does not say when a file is good enough.
**Expected:** A run ends without findings if no change prevents a mistake or saves notable context.
**Improvement:** State this threshold in `<project_root>/agents/evolver/skills/optimize.md`.

## 2026-12-30 / [evolver] — Test run needs a subagent that accepts a follow-up

**Observed:** A test subagent stopped at its session start. It ran in a mode that accepts no follow-up message, so the run had to be repeated.
**Expected:** The approval of the session start reaches the test subagent on the first run.
**Improvement:** In `<project_root>/agents/evolver/skills/apply-learnings.md` § Test run, require a subagent that accepts a follow-up message.
