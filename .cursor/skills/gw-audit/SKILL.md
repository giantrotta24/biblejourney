---
name: gw-audit
description: Audit this codebase and, only on the person's yes, file the findings as tickets. Chains gw-scan (verified findings into the brain) and gw-tickets (tickets in the tracker), and holds the only points where the run waits for a person. Use when someone says "run an audit", "audit the repo", or wants the codebase's problems found, ranked, and ticketed.
---

# gw-audit

Scope → gw-scan → findings shown → **file tickets for which?** → batch drafted → **file this batch?** → tickets recorded → audit complete.

**Done means the verified findings are in the brain, and tickets exist for exactly the findings the person chose, or for none.** Nothing reaches the tracker without a yes. Read `.gatework/references/contracts.md` before the first step.

## The wait points, and only this skill holds them

| Wait | After | What the person decides | Recorded with |
|---|---|---|---|
| **Scope** | the request, only when it names neither a direction nor a goal | where to look, and the goal findings are measured against | gw-scan's opening log entry |
| **File tickets for which?** | gw-scan's report | which findings become tickets: all, some by id or by priority, or none | `gatework task note <id> log "chose tickets: <ids or none> (\"<their words>\")"` |
| **File this batch?** | gw-tickets has drafted | the exact batch: tickets, priorities, labels, blocking edges, labels to create | gw-tickets records it on the task |

No is the default at each one. Ask one at a time, each with your recommendation and the reason. Between them, run without stopping.

The step skills also run alone. Alone, gw-scan waits for nothing, and gw-tickets still asks its batch question, because a write to a shared surface always needs a yes.

## The steps

Write each step's result to the task doc before starting the next; the doc is the state, not this conversation.

1. **Scope.** Take a direction or goal the request names. When it names neither, ask once. Recommend the git hot spots with no goal, and say what a goal adds: findings ranked by whether they block it (`.gatework/references/findings.md` → *Priority*).
2. **gw-scan.** It opens `audit-<YYYY-MM-DD>`, verifies every finding, and records the survivors.
3. **Show the findings,** as gw-scan's report orders them, with the dropped count and the skipped passes. Then ask **file tickets for which?** Recommend a cut, such as every P0 and P1, and why. Record the answer. A choice of none goes to step 5.
4. **gw-tickets** on the audit task, with the chosen ids. It dedupes against open tickets and drafts the batch. Ask **file this batch?** with the batch exactly as it showed it. On a yes it writes and records each ticket; on a no it writes nothing.
5. **Complete the audit.** An audit changes no code, so it completes as a no-change task: `gatework task complete <id> --no-change --summary "<k> findings, <t> tickets filed"`. In committed or shared-brain mode (`gatework config get mode`), say that the task doc under `docs/gatework/` is uncommitted: it lands in a commit of its own, through a PR like any other change, never straight on the default branch.

Then stop. Fix nothing the audit found; each ticket goes through `gw-build` on its own.

## Resuming

Read `docs/gatework/tasks/<id>.md` and take the **last** log entry as the current step. Findings recorded with no `chose tickets` entry resume at step 3. When the log records some tickets but not the whole batch, confirm each logged ticket in the tracker before going on, and never file again one the log already records.

## Blockers

`.gatework/references/contracts.md` → *Blockers*.
