---
name: agents-md-style
description: Use before creating or editing any AGENTS.md file, including skill routing entries, so rules match the shared house style for voice, consistency, and token budget.
---

Write and edit `AGENTS.md` rules in the house style shared by all prompt editors.

## Consistency

- **MUST** scan drafted rules for conflicts within and across sections.
- Treat two rules as conflicting when following both is impossible.
- Raise each contradiction to the user and let them choose the reconciliation.

## Rule writing

- Write every rule as an imperative beginning with a verb.
- Match sentence structure across rules in the same section.
- Mark critical rules with high-value words like **MUST** or **NEVER**.
- Propose deleting each existing rule that duplicates another layer or rule.

## Token budget

- Measure each rule with its own `uvx ttok` call before accepting it.
- Target each rule at 7 to 19 tokens to keep always-loaded context cheap.
- Trim, split, or merge any rule outside the target range.
- Allow the opening mission statement up to 40 tokens.

### ttok

- Start every call with `uvx ttok` so the allow rule matches.
- Pass rule text as one single-quoted argument.
- Measure a whole file with `-i FILE`.
- **NEVER** pipe into `uvx ttok`; use `-i FILE`.
- Reword rule text containing apostrophes or angle brackets before measuring.
- Retry a denied call in argument or `-i` form before asking the user.

```sh
uvx ttok 'Write every rule as an imperative.'
uvx ttok -i AGENTS.md
```
