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
