# Maintaining the Doc-as-Code seed

- Read [AGENT-RULES.md](AGENT-RULES.md) before changing the workflow.
  Keep documentation, commit messages and code comments in English.
- The Planner/Maker/Checker roles and `docs/` → `Agents.todo.md` lifecycle
  describe **adopting projects**. Here `example/` contains placeholders,
  not this repository's backlog. Follow linked requirements before implementing
  tasks in an adopting project; keep role and status definitions in one place.
- Edit the sources (`AGENT-RULES.md`, `README.md`, `example/`), never
  `project-instructions.md` by hand. The maintainer regenerates that Repomix
  entry point before committing. Keep this contributor guide out of the seed
  pack (`repomix.seed.config.json`).
