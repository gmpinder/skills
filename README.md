# skills

Agent skills by [Gerald Pinder](https://github.com/gmpinder).

[![skills.sh](https://skills.sh/b/gmpinder/skills)](https://skills.sh/gmpinder/skills)

Each skill lives in `skills/<id>/` with a `SKILL.md` entry point and supporting files beside it.

## code-reflection

Bootstraps or audits a repo's per-path skill set so the skills mirror the code: each source path group has exactly one owner skill, named by prefix (`cmd-*`, `svc-*`, `lib-*`, ...). Three pieces keep the mapping working:

- `.opencode/skills/README.md`: conventions plus the list of existing skills.
- `AGENTS.md`: a "Keeping skills in sync" section and a short path → skill routing table.
- `skill-index` (optional): reverse map, symbol → every skill citing it.

The skill orchestrates: every skill body is written by delegated subagent runs that research the target code first.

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

- **OpenCode** — the skill writes `.opencode/skills/` and `AGENTS.md`, and its Bootstrap/Audit workflow fans out parallel subagent runs that write and verify skill bodies. Each run researches the source code first, writes under `.opencode/skills/`, measures with `uvx ttok`, and keeps `AGENTS.md` routing in sync. Other agents (Claude Code, Cursor, ...) can install the files, but the workflow will not work there.
- **`agents-md-style` skill** — load it before any `AGENTS.md` edit; bundled in this repo, see below.
- **`uv` / `uvx`** — token budgets are measured with `uvx ttok`.

## agents-md-style

House style for writing and editing `AGENTS.md` rules: conflict scanning, imperative rule writing, and token budgets measured with `uvx ttok`. The skill advertises itself automatically — load it before creating or editing any `AGENTS.md`, including skill routing entries.

### Install

```bash
npx skills add gmpinder/skills@agents-md-style
```

Add `-g` to install globally (user-level) instead of into the current project.

### Requirements

- **`uv` / `uvx`** — each rule is measured with `uvx ttok` before it is accepted.

## Layout

```text
skills/
├── agents-md-style/
│   └── SKILL.md
└── code-reflection/
    ├── SKILL.md
    └── reference/      # loaded on demand: boundaries, templates, index rules
```

## License

[MIT](LICENSE)
