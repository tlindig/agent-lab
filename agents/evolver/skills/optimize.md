# Skill: Optimize

## Procedure

Run `<project_root>/agents/evolver/skills/validate.md` first — optimize assumes the Target Agent already passes validation; fix violations there, not here.

Read every file for this Target Agent (see `<project_root>/agents/evolver/skills/validate.md` Step 1's File Map) before Pass 1.

Run the passes below in order. For each pass: analyze, present each finding as a proposal (Write gate: why it makes sense, then the concrete before/after text), apply the KISS+DRY+STE check to it (see `<project_root>/agents/evolver.agent.md` § General Rules), wait for confirmation, apply confirmed changes, then proceed to the next pass so it sees the corrected state.

Report a finding only if its change prevents a mistake or saves notable context. A pass without such a finding ends without a proposal.

### Pass 1 — Structural Integrity (baseline)

- **Missing references:** a file the Target Agent needs but that is not reliably loaded. `<project_root>/agents/evolver/skills/validate.md` checks the `INDEX.md` coverage.
- **Dead content:** a file, section, or procedure step never reached under any load condition. Relocate it to where it becomes reachable. If no load condition fits, remove it.
- **Circular references:** trace reference chains; resolve by establishing a clear dependency direction.
- **Placeholder inconsistency:** `<target-slug>`, `<target-project_root>`, `<Target Agent Name>` vs. template fill-in placeholders (`<...>` scaffolding) — keep the two placeholder systems distinct.

### Pass 2 — Correctness

- **Contradictions:** conflicting instructions between files; converge on one referenced location and apply the fix there.
- **Outdated content:** formulations no longer accurate.
- **Robustness gaps:** a known tool quirk (see `<target-project_root>/AGENTS.md` § Tool Use) or write-operation failure mode without a verification step.
- **Branch order:** a list of conditions where several can match at once. Put the most specific branch first and state that the first match decides.
- **Branch completeness:** a list of conditions that claims to cover every case (e.g. "take the first branch that matches"). End it with a catch-all branch that says what to do when no other branch matches, e.g. "otherwise ask the user". A list of named triggers needs none.

### Pass 3 — Redundancy

Redundancy can point in different directions — resolve toward the authoritative source:

- Repeated within the Target Agent's own files (`.agent.md` vs. a skill/guide) → determine the authoritative source, others reference it.
- Repeated rule across multiple agents → move it to `<target-project_root>/AGENTS.md`, **except** the "Session Start (mandatory)" block: it is intentionally repeated in every `.agent.md`, because passively loaded context is often not actively applied — the entry-point copy is what enforces it.
- Repeated across multiple skills of the Target Agent → extract into a guide with `<project_root>/agents/evolver/skills/extend-agent.md`, referenced by each skill.
- **Paraphrase duplication:** the same fact stated in different wording in two places is still a duplicate — check meaning, not just string match.
- **Role in context:** report a repetition as a duplicate when it restates the same rule. A checklist entry or a reference is not a duplicate.
- **Structural redundancy:** a summary that fully restates an always-co-loaded artifact has no standalone value — remove it, keep the actual source.
- **Executor restating criteria:** when a skill executes checks defined elsewhere, verify each step is a pointer, not a restatement of that content.
- **Repeated fixes/rules justified as separate occurrences by surface wording alone:** write out each trigger condition explicitly; if they match, consolidate into one general rule.

### Pass 4 — Economy

- **Unnecessary verbosity** — for each passage, ask: would removing it cause a mistake? Check against `<project_root>/agents/evolver.agent.md` § Writing Style.
- **Over-emphasis:** more than one or two emphasized rules (bold, "IMPORTANT") in one file. Keep emphasis sparse.
- **Negative phrasing** — check against `<project_root>/agents/evolver.agent.md` § General Rules → Write rules as positive instructions.
- **Equal alternatives without a default:** a step that lists several tools or approaches as equals. Name one default; give an alternative only with the condition that selects it.
- **Extraction candidates** per "When to Extract Skills/Guides/Templates/Scripts" in `<project_root>/agents/evolver.agent.md`.
- **Structure vs. precision trade-off:** only shorten if the Target Agent can still act correctly from the reduced form; prefer lookup tables over prose for parameter mappings.

### Pass 5 — Re-validation

Skip this pass if Passes 1–4 applied no change. Otherwise re-run Pass 1's checks — confirm Passes 2–4 did not break a reference, orphan a file, or reintroduce a placeholder inconsistency — then run `<project_root>/agents/evolver/skills/validate.md` on the Target Agent.
