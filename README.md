# skillai

A small library of agent skills: self-contained, tool-neutral instruction packs that teach an AI coding agent how to do one kind of task well. Each skill lives in `skills/<name>/` and is plain markdown (`SKILL.md` plus optional `references/`), so it works with any agent that can read files.

## Skills

| Skill | What it does |
|---|---|
| [`modular-monolith`](skills/modular-monolith/SKILL.md) | Helps an agent structure a codebase as a modular monolith of vertical slices with strict typed boundaries between modules, when designing, adding to, refactoring or reviewing code in any language, with a built-in guard against over-modularizing. |

## Anatomy of a skill

```
skills/<name>/
├── SKILL.md          # frontmatter (name, description) + the instructions the agent follows
├── references/       # deeper material, read only when needed
└── evals/            # test prompts and assertions used while developing the skill
```

Only `name` and `description` are used in the frontmatter, and the text avoids tool-specific commands, so the same files work across agents.

## Using a skill

Pick the route that matches your agent. Check your tool's own documentation for the exact folder it scans, as these locations change between tools and versions.

1. **Tools with native skill support (the `SKILL.md` folder convention).** Copy or symlink `skills/<name>/` into the folder your tool scans for skills (for Claude Code: `~/.claude/skills/` for all projects, or `<project>/.claude/skills/` for one project).
2. **Tools that read an instructions file (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`, and similar).** Keep this repo (or a copy of the skill folder) somewhere reachable and add a short pointer:
   ```
   When structuring, adding to, refactoring or reviewing the architecture of
   a codebase, first read <path>/skills/modular-monolith/SKILL.md and follow
   it. Open its references/ files only when the instructions say to.
   ```
3. **Anything else (chat UIs, custom GPTs, API calls).** Paste the contents of `SKILL.md` as the system prompt or custom instructions. If the model can't open files, also paste the part of `references/` that you need (for example the section of `language-idioms.md` for your language).

## Developing skills here

- Test each skill by running the same prompts with and without it and comparing results (the prompts and assertions live in each skill's `evals/`).
- Run output lands in `<skill>-workspace/` folders, which are git-ignored.
- Keep `SKILL.md` short and move detail into `references/` so the agent only loads what it needs.
