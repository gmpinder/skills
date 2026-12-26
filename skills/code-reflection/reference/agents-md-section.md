# AGENTS.md snippet

Append this section to the repo's `AGENTS.md`. Replace each `<...>` slot with the approved partition and add one table row per path.

````markdown
## Skills

Detail docs live in `.opencode/skills/`, with conventions in `.opencode/skills/README.md`. Each source path group has one owner skill. Load it before changing that code.

| Path | Skill |
|---|---|
| `<path>` | `<skill-id>` |

Irregular paths and symbol lookups: load `skill-index`.

### Keeping skills in sync

- Change code under a routed path: update its owner skill in the same change.
- Add or remove a skill: update this table and the README skills list.
- Size and shape rules live in `.opencode/skills/README.md`.
- Write or revise skills with a subagent run that researches the target source first and keeps the README list and routing table in sync.
````
