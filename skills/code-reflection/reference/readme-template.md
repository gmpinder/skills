# Skills README template

Write this to `.opencode/skills/README.md`. Replace each `<...>` slot with the repo's own value and delete the example bullets.

````markdown
# Skills

In-repo detail docs loaded on demand by OpenCode's `skill` tool. Keep AGENTS.md short and move multi-section deep dives here.

## When to add one

Create a skill under `.opencode/skills/<kebab-id>/SKILL.md` when a topic:

- owns a distinct source path group: a command, package, service, module, or template directory,
- takes more than a short paragraph to explain accurately,
- and would otherwise bloat AGENTS.md for every unrelated session.

Each source path group has exactly one owner skill, named `<prefix>-<name>`. Examples: `cmd-export`, `svc-billing`, `lib-core`.

## File shape

Frontmatter holds `name` and `description`. The `description` is the only field the model matches against. Write one sentence of at most 40 tokens that names the symptoms, filenames, or commands the user is looking at, and when the skill applies. Measure it with `uvx ttok "<description>"`. The directory name is the skill ID. Supporting files live beside `SKILL.md`.

## Keeping SKILL.md small with `reference/`

The whole `SKILL.md` is injected when the skill loads. Keep each one under roughly 1,300 tokens as a soft target. Measure with `uvx ttok -i <path>/SKILL.md`.

When over, move the largest narrow-trigger section into `reference/<kebab-topic>.md`. Reference files are plain Markdown with no frontmatter; the model opens them with `read` on demand.

`SKILL.md` keeps:

- a one-paragraph summary and the file inventory,
- the broad trigger → cause table,
- a **References** list naming each `reference/*.md` with a one-line trigger.

Cite `path:line` ranges in `reference/*.md` only.

## Existing skills

### <group-name>

- `<skill-id>`: <what it covers, one line>. `reference/<kebab-topic>.md`.
````
