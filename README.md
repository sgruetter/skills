# skills

Agent skills for Product Engineering.

## Skills

- [top-down](skills/top-down/SKILL.md) — walks a change down from language to product to mechanism, locks each level, writes only that slice, and keeps CONTEXT.md and ADRs in sync as decisions lock.
- [diff-triage](skills/diff-triage/SKILL.md) — orders uncommitted changes per git repo for human review, highest-stakes first, and flags which low-risk changes can probably ship without human review.
- [clarify](skills/clarify/SKILL.md) — edits local code so a reader who wasn't here can follow it, without changing what it does.
- [code-quality-standard](skills/code-quality-standard/SKILL.md) — audits and hardens a codebase to a strict, mechanically enforced engineering bar covering explicit return contracts, strict static analysis, boundary validation, branch collapsing, performance, and dependency boundaries.

## Attribution

The documentation formats used by top-down — [ADR-FORMAT.md](skills/top-down/ADR-FORMAT.md) and [CONTEXT-FORMAT.md](skills/top-down/CONTEXT-FORMAT.md) — are integrated from [mattpocock/skills](https://github.com/mattpocock/skills) (the `domain-modeling` skill used by `grill-with-docs`), MIT licensed, Copyright (c) 2026 Matt Pocock.

## License

[MIT](LICENSE)
