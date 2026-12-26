# Finding skill boundaries

How to partition a repo's source into owner skills at Bootstrap step 2, or when the user requests a re-partition during Audit. The output is a partition table the user approves before any skill is written or changed.

## Boundary signals

Read the repo for units that change together and that a user would name in a prompt. Strongest signals first:

1. **Package manifests.** Each `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `pom.xml`, or similar marks a package. A workspace with several manifests usually yields one skill per package.
2. **Entrypoints.** Each CLI subcommand, service `main`, job, or handler registered with a router is a unit users name directly: "the export command", "the billing service".
3. **Engines and mechanisms.** Code that interprets other files, such as a template renderer, a plugin loader, or a config merger. One skill owns the mechanism; the files it interprets belong to their own owners.
4. **Deploy units.** Each container image, deployment manifest, or CI job that ships independently.
5. **Sibling directories of one kind.** A directory whose children share a shape, such as `templates/<name>/`, `plugins/<name>/`, or `migrations/<name>/`. Each child is a candidate skill, and variants of one child fold into it.

Tests, fixtures, and generated files belong to the skill that owns the code they exercise or come from.

## Kinds and prefixes

Pick one prefix per kind, in the repo's own vocabulary. The table is a starting set; add a row for any kind the repo has that it lacks. Every skill of a kind shares the prefix, so the AGENTS.md table can state the convention once.

| Kind | Prefix | Owns |
|---|---|---|
| Command | `cmd-` | one CLI subcommand and its handler |
| Service | `svc-` | one deployable service |
| Library or package | `lib-` | one package or shared module |
| Template family | `tpl-` | one template directory and its variants |
| Tool config | `cfg-` | one tool's config tree and the templates that render it |
| Catalog | `<noun>-catalog` | a directory of many small, similar items |
| Build and release | `build-` | CI config, build scripts, release tooling |

Catalog is the one kind named by suffix, so catalogs sort together. Use a **catalog** when a directory holds many items that are each too small for a skill, such as a folder of utility scripts or reusable fragments. One catalog skill lists them all and moves families of items into `reference/`.

## Sizing tests

Apply these to each candidate. They decide whether it stays, merges, or splits.

- **Warranted:** explaining it accurately takes more than a short paragraph, and it is only relevant to some tasks. Below that, merge it into its nearest owner. When three or more siblings of one shape fall below it, group them in one catalog instead.
- **Single subject:** one paragraph can summarize it. A candidate that needs two unrelated summaries splits in two.
- **Budget fit:** its essentials fit in about 1,300 tokens, with narrow branches in `reference/`. A candidate that cannot fit even after moving branches out splits along its largest independent branch.
- **Named by users:** a user would name it in a prompt. Internal glue with no user-facing name merges into the skill that calls it.

## Ownership rules

- Every file that ships or builds the repo has exactly one owner skill or is an orphan. Repo metadata (`README`, `LICENSE`, lockfiles, `.gitignore`) needs no owner: the agent reads it directly, so leave it out of the table.
- A directory belongs to one skill only when that skill owns everything beneath it. A directory shared by several owners is split by its children.
- A file used by several owners goes to the one that edits it most or defines its shape. The others cite it but do not own it.
- A symbol used by several skills gets no skill of its own. It stays with the skill that defines it, and `skill-index` maps every skill that cites it.
- An orphan is code no candidate owns, such as dead or legacy code. List it; do not invent a skill for it.

## Procedure

1. List every unit the boundary signals above surface. Done when each one is named with its path.
2. Draft one candidate per signal, then apply the sizing tests. Done when every candidate is kept, merged into a named owner, or split.
3. Assign every source directory and top-level file, except repo metadata, to a kept candidate or to Orphans. Done when no source path is unassigned and none has two owners.
4. Present the partition table and wait for approval. Done when the user approves it or you have applied their changes.

## Example partition table

Present the result in this shape. The Merged section records rejected candidates so the user can overrule them.

```markdown
## Proposed skills

| Skill | Kind | Paths |
|---|---|---|
| `cmd-export` | Command | `cli/export/` |
| `cmd-import` | Command | `cli/import/`, `config/import-schema.yaml` |
| `svc-billing` | Service | `services/billing/`, `deploy/billing.yaml` |
| `svc-search` | Service | `services/search/`, `deploy/search.yaml`, `deploy/search-eu.yaml` |
| `lib-core` | Library | `libs/core/` |
| `lib-http` | Library | `libs/http/` |
| `scripts-catalog` | Catalog | `scripts/` |
| `build-ci` | Build | `Makefile`, `ci/pipeline.yaml` |

## Merged

- `cli/version/` into `cmd-export`: one flag, too small for its own skill.
- `libs/strings/` into `lib-core`: internal helpers with no user-facing name.

## Orphans

- `tools/legacy-sync/`
```
