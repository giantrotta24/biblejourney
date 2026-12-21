---
name: gw-scan
description: Audit the whole codebase, or the part the person points at, through five passes (architecture, slop, security, performance, gaps), verify every finding at a pinned ref, and record the survivors in the brain ranked P0 to P3. Use when someone asks to audit, scan, or health-check this repo, or wants to know what to fix before a goal. Touches no code and files nothing; gw-audit chains it with gw-tickets.
---

# gw-scan

Find what is worth fixing, prove each finding at a pinned ref, and record it where the next session will read it. Read `.gatework/references/contracts.md` first. The finding record and the priority scale are in `.gatework/references/findings.md`; the pass and verifier briefs are in `.gatework/references/audit-briefs.md`.

This skill changes no code and posts nothing. Its only writes go to the brain, through the CLI. Run alone, it ends at the report.

## Gather, do not ask

- **The direction and the goal,** from the request: an area to look at ("the billing module") and a goal to measure findings against ("the MVP"). Neither is required. Take what the request gives, and record "none named" for what it does not; `gw-audit` asks for them when it runs this skill.
- **The standards:** the agent files (`AGENTS.md`, `CLAUDE.md`, nested ones), the docs in `gatework config get brain.sources`, `docs/gatework/context.md`, and `docs/gatework/traps.md`. Record which exist. "None found" is an answer.
- **Earlier audits:** `gatework task list`, then each `audit-*` task doc. Read its Ruled out section and its log from the bottom up (contracts → *The ruled-out block*). A finding an earlier audit dropped with proof is not raised again unless the code it cites has changed since, and a finding an earlier audit ticketed is marked with that ticket.
- **The pinned ref:** contracts → *Pin the ref, every time*.

## Scope

A direction the person names wins: scan that, and report what it leaves out.

Otherwise weight the git hot spots, over a year of history or all of it if there is less:

```bash
git log --since="12 months ago" --name-only --format= | grep -v '^$' | sort | uniq -c | sort -rn | head -50
```

Drop generated, vendored, and lock files from the list. When most of the churn sits in a few directories, those directories are the scope. When it is scattered with no cluster, widen to every top-level module. When one pass's scope is too large for one agent, split it by module, one agent per module with the same brief.

## Open the audit

`gatework task open audit-<YYYY-MM-DD> --title "Audit: <scope>"`, adding `-2`, `-3` when that id is taken. Then record, with `gatework task note <id> log "<...>"`: the pinned ref, the direction and the goal (or "none named"), the scope and why, and the standards inventory.

## Run the passes

Dispatch the five passes in `.gatework/references/audit-briefs.md` in one round trip, each a fresh-context subagent with the shared preamble filled in and its brief passed by path. They share no state. A pass that fails or returns nothing usable is a skip with its reason, never a silent one.

## Verify every finding

1. **Dedupe** across passes: findings → *The finding record*.
2. **Refute.** Hand each pass's findings to a verifier (audit briefs → *Verifier*), in a fresh context that did not produce them.
3. **Record what fell.** For each dropped finding: `gatework task note <id> ruled-out "<claim> at <file:line>: <the observation that refuted it>"`. The next audit reads these instead of paying for them twice.
4. **Record what stands.** Number the kept findings, rank them (findings → *Priority*), and write each as one record: `gatework task note <id> evidence -`, with the record on stdin.
5. **Log the tally:** `gatework task note <id> log "scan: <n> reported, <d> merged as duplicates, <k> kept, <x> dropped by verification; skipped: <passes and why, or none>"`.

## Report

Sorted per findings → *Priority*. One line per finding: id, priority, the claim, `file:line`, and the ticket when an earlier audit already filed it. Then the number dropped and the commonest reasons, the passes skipped, the scope and what it left out, and what was not verified (contracts → *The report contract*).

Leave the task open; `gw-tickets` records its tickets there. Run alone, end by naming the two ways on: `gw-tickets` on this task id to file some of the findings, or `gatework task complete <id> --no-change --summary "<k> findings, none filed"` to close it.

Fix nothing you found, however small. A finding fixed in passing has no brief, no failing test, and no review.
