---
name: gw-tickets
description: Turn an audit's findings or an approved plan into tickets in this repo's tracker (GitHub issues, Jira, Linear, or a markdown list when there is none), deduplicated against open tickets, ranked P0 to P3, with blocking edges. Shows the whole batch and creates nothing without an explicit yes. Use after gw-scan or gw-grill, or when someone asks to file tickets from a findings list or a plan.
---

# gw-tickets

A ticket is a shared surface: other people read it the moment it exists. Read `.gatework/references/contracts.md` first, *Shared surfaces* above all: nothing is written before a yes to the batch exactly as shown. Priority comes from `.gatework/references/findings.md` → *Priority*.

## Input

One of these, named by task id or present in the conversation:

- **An audit task** from `gw-scan`: the findings in its Evidence section, each `F<n>`. Take the ids the person chose; with no choice made, draft from all of them and let the batch question do the cutting.
- **A `gw-grill` task:** the plan last written to its Brief section, approved by a `Plan approved` entry in its log. Read the log from the bottom up. No approval entry means no approved plan: stop and say so.
- **A plan or list in the conversation.** Open a task to hold the record: `gatework task open tickets-<YYYY-MM-DD> --title "Tickets: <subject>"`.

The CLI refuses notes on a complete task. When the source task is complete, open `tickets-<YYYY-MM-DD> --follows <id> --reason new` and record there; a record-keeping follow-up is not a miss.

## The tracker

Read `gatework config get tracker.kind`.

- **`github`:** the `gh` CLI: `gh issue list` and `gh label list` to read, `gh label create` and `gh issue create` to write.
- **Any other kind** (`jira`, `linear`, and so on): through this harness, with the skill or tool `gatework config get tracker.write_skill` names, for reading as well as writing. gatework has no client for these trackers and reads no tokens. With `write_skill` empty there is no write path: say so, and offer the markdown list below instead.
- **`none`:** no tracker. The batch is written as one markdown list into the task doc (`gatework task note <id> evidence -`), and the report says plainly that nothing was filed.

When `write_skill` is set, follow it for every tracker write, GitHub included.

## Draft the batch

1. **Cut.** Findings that one change fixes become one ticket listing every `F<n>`. A plan becomes vertical slices: each ticket is a thin path through every layer it needs, verifiable on its own, rather than one layer across many features. Each should fit a single `gw-build` run; prefer more thin tickets to fewer thick ones.
2. **Blocking edges.** For each ticket, name which tickets in this batch must land first. Only real dependencies: a ticket that could start today is blocked by nothing. Findings seldom block each other; plan pieces often do.
3. **Priority:** findings → *Priority*, written with the tracker's own label for it. Other labels only where the tracker already uses one for this kind of work; never invent a taxonomy.
4. **Dedupe against open tickets.** Search open tickets for each draft's title and two or three of its key terms (an identifier, a file name, an error string). On GitHub: `gh issue list --state open --search "<terms>" --json number,title,url --limit 20`. A ticket that already covers the problem is not filed again: mark the draft `exists: <ticket>`. A partial match goes next to the draft so the person decides. An empty search proves nothing on its own (contracts → *Claims about absence*); say what you searched.
5. **Missing labels.** Check every label the batch uses against the tracker (`gh label list`). Each one to create is part of the batch.
6. **Visibility.** A security finding of P0 or P1 on a public repository (`gh repo view --json visibility`) is not drafted as a public issue. Mark it and ask how the repo wants it reported, such as a private security advisory.

## The ticket body

Written for someone who saw neither the audit nor the grill, and short enough to read whole:

```markdown
## What
<the problem, or the slice of the plan, in the requester's terms>

## Why
<the impact; for a finding, its evidence and the repo rule it breaks, quoted>

## Done when
- [ ] <a falsifiable check>

## Where
`<file:line>` at `<short SHA>`

## Blocked by
<tickets, or "None">

Source: <task id> <finding ids or plan piece>
```

Plan slices leave out *Where*; paths in a plan go stale before the work starts. A finding about a secret gives its location only (findings → *The finding record*).

## Show the batch, then ask

Show every ticket in one view: title, priority label, other labels, blocked by, source ids, and the body's first line. Under it, the labels to create and the drafts marked `exists`. Then ask one question: **file this batch?** Under `gw-audit` or `gw-grill` that skill asks it as its own wait point; run alone, this skill asks it. Either way:

- **A yes covers the batch shown and nothing else.** Any change to it (a ticket added, split, dropped, or moved to another priority) is shown again before anything is written.
- **Record the answer** with the person's words: `gatework task note <id> log "tickets: yes (\"<their words>\")"`, or `no`.
- **A no writes nothing.** Offer to keep the drafts as a markdown list in the task doc.

## Write

1. Create the missing labels first.
2. Create the tickets in dependency order, blockers first, so each *Blocked by* names a real ticket. On GitHub, `gh issue create --title "<title>" --body-file <file> --label "<label>"`, with the body file in a scratch folder outside the repo. Where the tracker has a native blocking link, add it too.
3. After each one, record it on the source task: `gatework task note <id> log "ticket <key or URL>: <title> (<finding ids or plan piece>)"`.
4. **A failed write stops the batch** (contracts → *Blockers*). Report what was created, record each of those, and do not retry or route around the failure without a new yes.

## Report

Each ticket created, with its link and priority; each draft skipped as `exists`, with the ticket it matched; the labels created; any write that failed; and what was not verified.
