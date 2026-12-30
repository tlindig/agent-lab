# Skill: Rename Agent

## Procedure

`<target-slug>` and `<Target Agent Name>` are the old identifiers; `<new-slug>` and `<New Agent Name>` are the new ones.

1. Ask for `<new-slug>` and `<New Agent Name>`; confirm `<target-project_root>`.
2. Find every occurrence of the old slug and display name: `grep -rniI --exclude-dir=.git -e "<target-slug>" -e "<Target Agent Name>" <target-project_root>`. Review each hit — a word that is also an ordinary word needs a judgment.
3. Present the change set (Write gate):
   - Move `<target-project_root>/agents/<target-slug>.agent.md`, `<target-project_root>/agents/<target-slug>/`, `<target-project_root>/tests/<target-slug>.md`, and `<target-project_root>/README-<target-slug>.md` to the new slug. Skip a path that does not exist.
   - Recreate each existing host symlink for the new slug, per `<project_root>/agents/evolver/guides/host-integration.md`.
   - Set `name` in the frontmatter and the `#` heading of the agent file, the `#` heading of the README if present, and the `<Target Agent Name>` in the `INDEX.md` headings to `<New Agent Name>`.
   - In every other step 2 hit that refers to the Target Agent, replace the old slug with `<new-slug>` and the old display name with `<New Agent Name>`. Changelog history stays unchanged. List each unchanged hit with the reason.
4. After approval, move the files with `git -C <target-project_root> mv <old> <new>`, using paths relative to `<target-project_root>`. Use plain `mv` if `git -C <target-project_root> rev-parse --is-inside-work-tree` fails. Create the new host links from step 3. Ask for approval to trash the old links, per the Action gate in `<project_root>/AGENTS.md`. Edit file contents with the editor tools.
5. Verify: the step 2 search returns only the unchanged hits from step 3 and new identifiers that contain an old one, `readlink` shows the new symlink target, and the mechanical checks of `<project_root>/agents/evolver/skills/validate.md` pass for `<new-slug>`.
