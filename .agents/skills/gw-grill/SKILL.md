---
name: gw-grill
description: Interview the person about a larger feature, one question at a time with a recommended answer, checking each answer against the repo's own rules and docs and recording decisions in the brain as they settle. Ends with an approved plan cut into pieces, each run later by gw-build, and offers to file the pieces as tickets with gw-tickets. Use before building anything bigger than one small PR.
---

# gw-grill

Start a larger feature here, not in `gw-build`. Interview the person until the plan has no open branches, then hand each piece to `gw-build`. This skill writes no code and edits no repo docs. Read `.gatework/references/contracts.md` first.

## Gather silently

Never ask what the repo already answers; quote it with `file:line` instead.

- **The brain:** `docs/gatework/context.md`, `docs/gatework/traps.md`, and any open task in `docs/gatework/tasks/` that touches the feature.
- **The repo's own rules:** the agent files (`AGENTS.md`, `CLAUDE.md`, nested ones), the docs in `gatework config get brain.sources`, and any guide those files point to for an area the feature touches. Note what they say about behavior, UI, risk, and how work lands; those are the rules every answer is checked against.
- **What already landed.** `git fetch`, then grep `git log origin/<default branch>` for the feature's terms, and read the guides as they stand on the default branch (`git show origin/<default branch>:<path>`), not in a local checkout that may lag. Settle what has shipped before asking anything.
- **The code and docs** for the feature's terms: where it lives today, what is built, what is deferred.

## Grill

- **One question at a time,** each with your recommended answer and the reason for it. Wait for the reply before the next.
- **Walk the decision tree branch by branch,** settling a branch's dependencies before moving on. Stop when the person says stop or every branch is resolved.
- **Hold the repo's vocabulary.** When the person uses a term the docs define differently, or one the docs never use, name both meanings and ask which is meant.
- **Flag risk the repo names.** When a branch touches an area the repo's rules mark as high risk, quote the rule and say how it changes review and the cut of the pieces. Where the rules name none, flag schema or data migrations, credentials, money, and anything irreversible.
- **Where a decision would contradict a current guide,** quote the guide and ask. A stale guide is recorded, never fixed here.

## Record as decisions land

Write only through the gatework CLI. Never edit brain files or repo docs by hand. That rule is for agents: a person may fix the sections of `context.md` other than Log by hand: in a normal PR in committed or shared-brain mode, or in place in local mode.

- Open the feature once the first decision lands: `gatework task open <id> --title "<title>" --size full`, with the tracker key as the id when the feature has one.
- A project-wide decision: `gatework log "<decision and reason>"`.
- The feature's agreed shape: `gatework task note <id> brief "<text>"`.
- An option or cause eliminated: `gatework task note <id> ruled-out "<what was checked, what it showed, why it is out>"`.
- Anything else worth keeping: `gatework task note <id> log "<text>"`.
- A lesson with evidence: `gatework trap add "<lesson>" --failure "<what went wrong>" --anchor "<file:line, PR, or output>"`.
- A guide found wrong or stale: a `task note <id> log` entry naming the guide and the line, and a piece of the plan that fixes it.

## End with a plan

1. **Cut the feature into independent pieces,** each small enough for one small PR, with a title, a one-line acceptance check, and a risk tier: high where the repo's rules mark it so, ordinary otherwise. Order them and mark which pieces block which.
2. **Show the plan and ask for approval in the person's own words.** When the pieces stack, the plan includes the roll-up's brief exactly as step 5 writes it, so the plan's yes covers that brief as written. Record it: `gatework task note <id> brief "<plan>"`, then `gatework task note <id> log "Plan approved: <their words>"`.
3. **Offer tickets; no is the default.** Ask whether to turn the pieces into tickets with `gw-tickets`, recommending no unless the pieces will be picked up by people other than whoever runs `gw-build` next. Record the answer: `gatework task note <id> log "chose tickets: yes|no (\"<their words>\")"`. On a yes, run `gw-tickets` on this task; its batch question is still asked, and nothing is filed without a yes to that batch.
4. **Close the grill task** after step 3, and after `gw-tickets` when it ran, since it records its tickets here: `gatework task complete <id> --no-change --summary "plan approved, <n> pieces"`. Each piece becomes its own task.
5. **Hand each piece to `gw-build`,** one task each, with the ticket key as the task id where one was filed. How pieces land (stacked into a feature branch, or each into the default branch) follows the repo's own rules: quote them, and ask when they say nothing. Agents never merge. When the pieces stack, first open the roll-up: `gatework task open <rollup id> --title "<title>" --rollup <feature branch>`. Write the brief the plan showed with `gatework task note <rollup id> brief "<text>"`: the feature branch, the whole-feature stage, and its caps (the `review.feature_rounds` and `review.max_rounds` that `gatework mode` prints), with no unit list. Approve it with the plan's yes: `gatework task approve <rollup id> --quote "<their words>"`. `gw-build` → *Stacked features: the roll-up* runs it.

Finish with a short report: the decisions recorded, the approved plan, the tickets filed or "none", open questions (there should be none), and what you did not verify.
