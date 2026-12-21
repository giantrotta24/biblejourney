# Findings

The record an audit keeps for each finding, and the one priority scale every gw- skill ranks work by. `gw-scan` writes findings; `gw-tickets` ranks findings and plan pieces by the scale. Change either here, not in a copy.

## The finding record

Each finding that survives verification, written with one `gatework task note <id> evidence -` call, in this shape so `gw-tickets` can read it back:

```markdown
### F<n>: <the claim, in one sentence>

- Pass: architecture | slop | security | performance | gaps
- Where: `<path>:<line>` at `<short SHA>`
- Evidence: <what was observed: a quoted line, or a command and its real output>
- Severity: blocker | correctness | convention | suggestion
- Rule: <the repo rule it breaks, quoted, with `file:line`; or "generic">
- Fix: <the change that would make it go away, in one line>
- Blocks the goal: yes | no | unknown
- Priority: P0 | P1 | P2 | P3
- Witnesses: <the passes that reported it>
```

- **Ids belong to one audit.** Number findings in the order they are kept, and never reuse or renumber one. A ticket cites `<task id> F<n>`.
- **Severity uses the reviewer scale** in `.gatework/references/reviewer-briefs.md` → *Finding contract*, so an audit finding and a review finding of the same weight read the same.
- **A documented repo rule outranks a generic smell.** When the repo's agent files, a `brain.sources` doc, or `docs/gatework/traps.md` states a rule, the finding quotes it. When one of them sanctions a pattern a generic pass would flag, the finding is dropped, not downgraded. A generic finding needs observed evidence of harm or risk, not a resemblance to a smell.
- **Blocks the goal** is answered against a goal the person named, such as "the MVP". With no goal named, every finding is `unknown`.
- **Dedupe before numbering.** Two passes reporting the same claim at the same `file:line` are one finding with two witnesses. The same claim at several sites, fixed by one change, is one finding that lists the sites.
- **Secrets are located, never copied.** A finding about a credential names the file and line and at most its first four characters.

## Priority

One scale for findings, plan pieces, and tickets. P0 is the most urgent.

| Severity | Blocks the goal: yes | unknown | no |
|---|---|---|---|
| blocker | P0 | P0 | P1 |
| correctness | P0 | P1 | P2 |
| convention | P1 | P2 | P3 |
| suggestion | P2 | P3 | P3 |

- **A security hole reachable today is a blocker,** whatever its pass called it: an exposed secret, or an injection or authorization gap reachable without the access it should need.
- **Plan pieces have no severity.** A piece the plan's goal cannot ship without is P1; every other piece is P2. P0 and P3 are the person's to assign.
- **Sort** by priority, then severity, then blocks the goal (yes, unknown, no), then id.
- **Labels.** P0 to P3 map, in that order, to the four lines of `gatework config get tracker.priority_labels`. Use those names in the tracker.
- **The person can move any item** while the batch is shown, and the move is recorded with their words. Never ask for a priority item by item.
