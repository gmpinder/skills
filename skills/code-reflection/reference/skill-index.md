# skill-index

The routing hub for a repo's skills. It answers two questions:

- **Forward**, path → skill: "I edited `<path>`, which skill owns it?" The short rule lives in the AGENTS.md table; the exhaustive table lives here.
- **Reverse**, symbol → skills: "`<symbol>` is cited across skills; where?" A many-to-many map for things no single skill owns.

Build it only after every owner skill exists, since the reverse map is harvested from their text.

## Layout

```
.opencode/skills/skill-index/
├── SKILL.md
└── reference/
    ├── path-to-owner.md      # forward table, always present
    └── <symbol-family>.md    # one per family of cross-cutting symbols
```

Choose families by what the user would name in a prompt without naming a skill, in the repo's own vocabulary. Examples: `functions.md`, `scripts.md`, `env-vars.md`, `config-keys.md`, `source-paths.md`. A family needs at least a few entries; fold smaller ones into a neighbor.

## Build procedure

1. Forward table: list every source path and its owner skill from the approved partition. Done when every source file is covered by exactly one literal entry, or is listed under Orphans.
2. Harvest symbols: grep every `SKILL.md` and `reference/*.md` for backticked identifiers, paths, env vars, and config keys. Done when you hold a symbol → set-of-addresses map.
3. Filter: keep a symbol only if two or more addresses cite it. Done when every remaining entry has at least two addresses.
4. Group the survivors into families and write one reference file per family. Done when each kept symbol sits in exactly one file.
5. Write `SKILL.md` with a **References** entry per file. Done when each reference file is listed with a trigger that names its symbols.

## Address grammar

An address names a skill file:

- `skill-id` → `.opencode/skills/<skill-id>/SKILL.md`
- `skill-id/reference-name` → `.opencode/skills/<skill-id>/reference/<reference-name>.md`

## Entry format

One line per entry, no annotations, no prose. The target address owns the detail.

```
- **`symbol-or-path`** — `addr-a`, `addr-b/reference-x`, `addr-c`
```

Sort entries alphabetically within a file. Backtick symbols as they appear in source and paths relative to the repo root. Delete any entry with a single address.

## Example: SKILL.md

```markdown
---
name: Skill index
description: Skill-routing hub: load to find which skill owns a path, or which skills cite a function, script, config key, or env var the user names without naming a skill.
---

Two directions:

- **Forward**: "I edited `services/billing/`, which skill owns it?" → `reference/path-to-owner.md`.
- **Reverse**: "`retry_request` is cited across skills; where?" → the other `reference/*.md` files.

## How to use

1. Pick the reference file matching what you are looking up.
2. Grep it for the exact symbol or path.
3. Open the listed addresses.
4. If an entry is missing and two or more skills discuss the symbol, add it to the right file.

## References

- `reference/path-to-owner.md`: forward routing. Load when the edited file is irregular or you want certainty before spawning `skills-editor`.
- `reference/functions.md`: load when the user names a shared function: `parse_config`, `retry_request`, `get_secret`.
- `reference/env-vars.md`: load when the user names an environment variable: `DATABASE_URL`, `LOG_LEVEL`.
```

Keep the `description` at most 40 tokens. Each reference line names concrete symbols. That list is how the loading model decides to open the file, so a bare "load for functions" is too weak.

## Example: reference/path-to-owner.md

Group by kind, matching the skill name prefixes. One line per owner skill: its paths, then `→` and the skill ID. The table is exact: every entry is a literal file or directory, with no globs and no exclusions. A directory entry covers everything beneath it, so list a directory only when one skill owns all of it. A directory shared by several owners gets no entry; list its children instead. Irregular names such as `deploy/authProd.yaml` and variants such as `deploy/search-eu.yaml` sit on their owner's line like any other path. Paths with no owner go under Orphans.

```markdown
# Path → owner skill

Spawn `skills-editor` against the skill listed for the path you edited. Most routes follow the convention in `AGENTS.md`; this file is the exhaustive table.

## Commands

- `cli/export/` → `cmd-export`
- `cli/import/`, `config/import-schema.yaml` → `cmd-import`

## Services

- `services/billing/`, `deploy/billing.yaml` → `svc-billing`
- `services/auth/`, `deploy/authProd.yaml` → `svc-auth`
- `services/search/`, `deploy/search.yaml`, `deploy/search-eu.yaml` → `svc-search`

## Shared libraries

- `libs/core/` → `lib-core`
- `libs/http/` → `lib-http`

## Build and release

- `Makefile`, `ci/pipeline.yaml` → `build-ci`

## Orphans

- `tools/legacy-sync/`
```

`libs/` itself has no entry because `lib-core` and `lib-http` each own a child.

## Example: reference/functions.md

Open with one line saying where the symbols are defined and where they are used, then entries.

```markdown
# Shared functions

Exported by `libs/core/` and called from every service and command.

- **`get_secret`** — `cmd-import`, `lib-core`, `svc-auth`
- **`parse_config`** — `lib-core`, `lib-core/config-keys`, `svc-billing`, `svc-search`
- **`retry_request`** — `lib-http`, `svc-billing`, `svc-billing/error-handling`, `svc-search`
```

## Maintenance

- Adding or moving a path updates `path-to-owner.md` and the AGENTS.md table in the same change.
- A new symbol cited by a second skill moves into the matching family file, alphabetized.
- A symbol dropping to one citing skill gets deleted.
- Re-run the harvest, build step 2, during an Audit to catch missing entries.
