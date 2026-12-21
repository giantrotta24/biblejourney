---
name: gw-review
description: Review a diff, branch, or PR through briefed lenses, adversarially verify every finding, apply only the mechanically unambiguous ones, and escalate the rest. Use after gw-verify under gw-build, or alone on any PR in this repo, including someone else's.
---

# gw-review

Verify a change against lenses this repo has already paid for. Apply only what is mechanically unambiguous; everything else goes back to the person. Read `.gatework/references/contracts.md` first.

## Entry modes

- **Gate mode,** under gw-build, after verification and before the PR exists. Findings are cheapest here: nothing has reached anyone else yet.
- **Pre-PR mode,** under gw-build in autopilot. Same place in the run, fewer lenses, and escalations go into the PR body instead of stopping it, except scope and product questions: `.gatework/references/autopilot.md` → *Before the PR*.
- **Standalone,** on an open PR or branch. Applying a finding means new commits on an open PR, so the staleness rule matters more. **On someone else's PR, apply nothing.** Report, and let the author decide.

## Diff check before any lens

In every entry mode, before any lens runs: `gatework diff check <base>...<head> --task <id>` on the pinned refs (no `--task` when there is no task doc). On a same-branch follow-up, run the diff check, conform and waive with no range (`.gatework/references/autopilot.md` → *Same-branch follow-ups*). It needs no model. Each `BLOCK` line is a protected path changed, a test file deleted, or a skip or other weakening pattern added. With `--task`, and only while `gatework task check <id>` passes, a hit is resolved when the approved brief names the protected path, when a brief line starting `Allowed:` names the deleted or weakened file, or by a waiver: `gatework task waive <id> <path> --quote "<the person's words>" --base <base>...<head>` (the same range as the diff check), run only with words a person said about that hit. The CLI logs a `gate:` line on the task for each kind of hit left unresolved; never write one yourself. A `RISK` line is not a hit: a changed path matched a high-risk glob, and the CLI raised the task to high risk (`.gatework/references/autopilot.md` → *High risk*).

- **Gate mode:** an unresolved hit stops the run. Ask the person about it as one question, alone, not bundled with other findings.
- **Pre-PR mode:** an unresolved hit is a blocker (`.gatework/references/autopilot.md` → *Stops*).
- **Standalone:** report the hits. On someone else's PR, report only.

Every hit goes in the PR body's Review section with its resolution (`gw-build` → *Hand-off* step 1), under the review table (`.gatework/references/evidence.md` → *The review table*).

## Scope the diff per lens

Six reviewers each handed the full diff is six copies of the diff. Pin the base and head refs, take `git diff <base>...<head>` (three dots, from the merge base; two dots shows everything that landed on the base since as a reversal), and give each lens only what it needs:

| Lens | Id | Gets | Tier |
|---|---|---|---|
| Scope and intent | `scope` | The whole diff, the brief, scope in and out | mid |
| Test validity | `test-validity` | Test files plus the source they cover | mid |
| Silent failure | `silent-failure` | Source on or near the primary user paths | mid |
| Evidence versus narrative | `evidence` | **No diff:** PR body draft, commit subjects, the task doc's Evidence, the diff stat, and gw-verify's verify document, its paths, SHA, `app check` output, and capture decision | mid |
| Traps and conventions | `traps` | The whole diff plus `docs/gatework/traps.md` | mid |
| Noise sweep | `noise` | The whole diff | cheapest |

The id is what `gatework task finding --lens` takes. The second-harness pass below is `second-harness`.

Briefs: `.gatework/references/reviewer-briefs.md`, handed over by path. When sourcing the stated scope from the task doc, read its whole log per contracts → *The ruled-out block*.

**Skips are stated, with the reason** ("no test files changed and none were required"). Silent skips are how coverage rots. If a lens must be dropped, drop the noise sweep first and never silent failure or test validity.

If another harness's CLI is installed, launch the second-harness pass from the same file alongside the lenses.

When `docs/gatework/traps.md` grows past about 40 KB, give it an index: one table row per hazard with a grep anchor into the file, so the traps lens reads the index and greps only the hazards in play. Anchors, not line numbers, because the file is appended to constantly.

## Verify every finding

Dedupe first: the same issue from three lenses is one finding with three witnesses. On a conflict between test validity and scope (a test added purely as a negative control), test validity wins. A second-harness finding that matches a lens finding is a witness and keeps the lens's severity; agreement between models does not raise severity or make anything auto-appliable.

Then challenge each survivor: try to refute it, and default to refuted if uncertain. One challenge per finding; three independent challenges only for findings that would auto-apply, since those are the ones where being wrong costs something.

**Attack the conclusion, not the most checkable premise.** A finding usually has a premise that is cheap to confirm and a conclusion that is not. Checking the cheap half feels like verification and proves nothing. State the conclusion as a falsifiable prediction and name the observation that would disprove it. If that observation was never made, the finding is unconfirmed however solid its premises.

A finding that survives with no concrete evidence is downgraded to a suggestion or dropped.

## Adjudicate

**Auto-apply only when all five hold:**

1. Exactly one obviously correct edit.
2. It does not change rendered behavior or request output, so the verify evidence stays valid.
3. It is not a scope or product-intent question.
4. It stays local and reversible: no rebase, amend, force-push, or other rewrite of pushed history, and no change to the PR or the tracker.
5. It is the requester's own branch.

**Auto-appliable checks are a closed set:** deleting a comment that restates the code where the repo's rules discourage such comments; switching a new test's selector to a stable test id the target already carries. Everything else escalates, including findings whose detection is mechanical but whose fix needs the author's intent. A readiness check narrowed from a namespace to a method escalates too: it changes when code runs, so it can leave the verify evidence stale. Nothing from the second-harness pass auto-applies on its own authority.

| Severity | Example | Default |
|---|---|---|
| Blocker | Test passes without the change, scope beyond the task, missing failure boundary on a primary path, caption with no screenshot, edit to a collision-list file | Surface; auto-apply only the closed set |
| Correctness | A real defect | Escalate unless it is in the closed set |
| Convention | A stated rule broken, no behavior change | Auto-apply only the closed set |
| Suggestion | No defect | Report only |

Present escalations as a ranked list, each with the evidence and a recommendation. Do not bundle unrelated decisions into one yes or no. An escalation is a finding record with outcome `open` until it is decided, and the PR body lists it while it stays open (`.gatework/references/autopilot.md` → *The PR*).

## Re-verify what was applied

Any applied change re-runs focused checks on what it touched and its neighbors, with real output, naming each check as focused; the full suite runs once on the final head. If an applied change touched rendered behavior despite the guard, the evidence is stale: in gate mode, re-run gw-verify; standalone, say so and do not call the review done.

## Report

The review table (`.gatework/references/evidence.md` → *The review table*): one row per lens that ran, ✅ or the finding with its severity and whether it was applied, fixed, or escalated. Under it, which lenses were skipped and why, the pinned refs, and the re-verification output. If the second-harness pass ran, its `AGENTS_MD_READ` answer, how many of its findings survived, and how many no lens had found. That last number is the only evidence the pass earns its slot.

Under gw-build, record it. First one line per confirmed finding: `gatework task finding <id> --stage review --lens <lens> [--lens <lens>]... --severity <Blocker|Correctness|Convention|Suggestion> --outcome <applied|fixed|wont-fix|false-positive|open> "<title>"`, with a `--lens` for each lens that raised it. A finding refuted at challenge is not confirmed and gets no line; a later change of a recorded finding's outcome is `--stage review --update "<title>" --outcome <outcome>`, not a second line. Then `gatework task stage <id> review --lenses <list>`, which takes no note, counts those lines by their latest outcome, and records the lenses that ran: name each by its record name (`scope`, `test-validity`, `silent-failure`, `evidence`, `traps`, `noise`, and `second-harness` when that pass ran), comma separated, and leave out a skipped lens. **A clean pass is information;** say that review found nothing rather than padding. Gate mode hands back to gw-build. Do not open the PR yourself, and never merge.

## Blockers

If the diff cannot be obtained, the branch does not exist, or the base cannot be fetched, that is a blocker, not something to approximate. A failed second-harness pass is not a blocker; state the skip and carry on.
