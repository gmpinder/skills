# skills

Agent skills by [Gerald Pinder](https://github.com/gmpinder).

[![skills.sh](https://skills.sh/b/gmpinder/skills)](https://skills.sh/gmpinder/skills)

Each skill lives in `skills/<id>/` with a `SKILL.md` entry point and supporting files beside it.

## code-reflection

Bootstraps or audits a repo's per-path skill set so the skills mirror the code: each source path group has exactly one owner skill, named by prefix (`cmd-*`, `svc-*`, `lib-*`, ...). Three pieces keep the mapping working:

- `.opencode/skills/README.md`: conventions plus the list of existing skills.
- `AGENTS.md`: a "Keeping skills in sync" section and a short path → skill routing table.
- `skill-index` (optional): reverse map, symbol → every skill citing it.

The skill orchestrates and delegates every skill body to a `skills-editor` agent, which researches through `explore` subagents.

### Install

```bash
npx skills add gmpinder/skills@code-reflection
```

Add `-g` to install globally (user-level) instead of into the current project.

### Usage

The skill sets `disable-model-invocation: true`, so it is never advertised to the model automatically. Invoke it explicitly by mentioning it in your prompt:

> @code-reflection

It picks a mode by itself: **Bootstrap** when `.opencode/skills/README.md` is absent, **Audit** when it is present.

### Requirements

- **OpenCode** — the skill writes `.opencode/skills/` and `AGENTS.md` and delegates to OpenCode agents. Other agents (Claude Code, Cursor, ...) can install the files, but the delegation will not work there.
- **A `skills-editor` subagent** — user-defined, at `~/.config/opencode/agents/skills-editor.md`. Every skill body is delegated to it. It should research through `explore` subagents, write under `.opencode/skills/`, measure with `uvx ttok`, and keep `AGENTS.md` routing in sync. Without it, follow the workflow in `SKILL.md` manually.
- **`agents-md-style` skill** (optional) — a fuller `skills-editor` setup loads it before any `AGENTS.md` edit.
- **`uv` / `uvx`** — token budgets are measured with `uvx ttok`.
- **`explore`** — built into OpenCode; no setup needed.

## Layout

```text
skills/
└── code-reflection/
    ├── SKILL.md
    └── reference/      # loaded on demand: boundaries, templates, index rules
```

## License

[MIT](LICENSE)
