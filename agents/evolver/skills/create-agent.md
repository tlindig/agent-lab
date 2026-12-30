# Skill: Create Agent

## Procedure

1. Ask for slug, display name, purpose, domain and workflow, tools, whether users call the agent directly or only other agents delegate to it (then also which agent calls it, and when), `<target-project_root>`, hosts that should discover the agent, and external systems the agent needs (Jira, Git, APIs, web search) with their MCP tools or workspace setup. Clarify open questions before confirming; confirm before writing.
2. If `<target-project_root>/AGENTS.md` does not exist: propose a full copy of `<project_root>/AGENTS.md`. Create a trimmed version only if the user asks for it. Create the file after confirmation.
3. If `<target-project_root>/LEARNINGS.md` does not exist: create it from `<project_root>/LEARNINGS.md`. Copy only the title and the entry-format comment (through `-->`).
4. Create the canonical file from `<project_root>/agents/evolver/templates/agent.template.md`: `<target-project_root>/agents/<target-slug>.agent.md`. If only other agents delegate to the agent, set `user-invocable: false` in the frontmatter and keep the matching Session Start block. Apply the KISS+DRY+STE check to the filled draft (see `<project_root>/agents/evolver.agent.md` § General Rules). Present the draft with the result before you create the file.
5. If `<target-project_root>/AGENTS.md` lacks a `## Host Support` section, ask which hosts to declare and add the section. If a host directory exists for an undeclared host, ask before you declare it. Create the discovery links for each declared host per `<project_root>/agents/evolver/guides/host-integration.md`. Verify with `readlink` and `opencode debug agents` where the host provides such a command.
6. For a user-invocable agent, create `<target-project_root>/README-<target-slug>.md` from `<project_root>/agents/evolver/templates/README.template.md`. For an agent with `user-invocable: false`, change its caller and the README so that the **Caller** check of `<project_root>/agents/evolver/skills/validate.md` Step 2 passes.
7. Add skills, guides, templates, and scripts with `<project_root>/agents/evolver/skills/extend-agent.md` once needed
8. If `<target-project_root>/README.md` lists agents, add the new agent to its agent table and project structure.
