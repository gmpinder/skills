---
name: code-reflection
description: Bootstrap or audit a repo's per-path skill set so the skills mirror the code.
disable-model-invocation: true
---

# Code reflection

Make the skills in a repo mirror its code: each source path group has exactly one owner skill, named by prefix (`cmd-*`, `svc-*`, `lib-*`, ...). Three pieces keep the mapping working:

- `.opencode/skills/README.md`: conventions plus the list of existing skills.
- `AGENTS.md`: a "Keeping skills in sync" section and a short path → skill routing table.
- `skill-index` (optional): reverse map, symbol → every skill citing it.

This skill orchestrates. Delegate every skill body to a subagent writing run, which researches the target source first and writes against confirmed facts.

## Pick a mode

- `.opencode/skills/README.md` absent: **Bootstrap**.
- Present: **Audit**.

## Bootstrap

1. Survey: read `AGENTS.md`, list the top-level layout, and glob existing `.opencode/skills/**` (pass `hidden: true`). Done when every source directory is named and every existing skill is mapped to a path group.
2. Partition: group source paths into owned units and pick a name prefix per kind, following `reference/boundaries.md`. Present the partition table and wait. Done when the user approves it.
3. Write `.opencode/skills/README.md` from `reference/readme-template.md`. Done when its skills list names every planned skill.
4. Add the sync section and routing table to `AGENTS.md` from `reference/agents-md-section.md`. Done when the table covers every approved group.
5. Fan out one writing run per skill, in parallel. Each gets the skill ID, its path group, and the README path. Done when every planned `SKILL.md` exists.
6. Build `skill-index` per `reference/skill-index.md`. Done when every symbol cited by two or more skills is listed, or you have recorded that none qualify.
7. Measure each `SKILL.md` with `uvx ttok -i <path>` and each `description` with `uvx ttok "<description>"`. Done when each `SKILL.md` is under about 1,300 tokens (or its largest narrow section has moved to `reference/`) and each description is at most 40 tokens.

## Audit

1. Map every source path to its owner skill through the AGENTS.md routing table. Done when each path has an owner or is listed as an orphan.
2. Fan out one research run per skill: check every file, flag, symbol, and `path:line` the skill cites against the current code, and return literal mismatches. Done when every skill has a verdict, current or stale with the stale items named.
3. Hand each stale skill to a writing run, one run per skill. Done when each is rewritten against its research findings.
4. Refresh `skill-index` when it exists: re-run the harvest from `reference/skill-index.md` and update `path-to-owner.md` and the symbol files. Done when every symbol cited by two or more skills is listed, and every entry with one citing skill is deleted.
5. Re-measure each `SKILL.md` with `uvx ttok -i <path>` and each `description` with `uvx ttok "<description>"`, then sync the README list and routing table. Done when both lists match the skills on disk and every description is at most 40 tokens.
6. Report orphan paths, skills with no matching code, and over-budget skills, then let the user decide which to create or delete. Re-partition only on the user's request: start from the AGENTS.md routing table, apply `reference/boundaries.md` to the affected skills, present only the changed rows, and wait for approval. Done when the report is delivered, or the approved changes are applied.

## References

- `reference/boundaries.md`: load at Bootstrap step 2, or when the user asks for a re-partition during Audit.
- `reference/readme-template.md`: load at Bootstrap step 3.
- `reference/agents-md-section.md`: load at Bootstrap step 4, or when the routing table needs repair.
- `reference/skill-index.md`: load at Bootstrap step 6, or at Audit step 4, or when a symbol lookup misses.
