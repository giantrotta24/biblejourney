---
name: gw-verify
description: Prove a change works, independently of whoever implemented it, with checks named and before and after evidence. Use after gw-implement, or when the user asks to verify, test, or demo a branch.
---

# gw-verify

An implementer grading its own work is how a green suite ends up proving nothing. This step reproduces the claim from the outside. Read `.gatework/references/contracts.md` first.

## Decide what "before" means

Before dispatching, write down the before state exactly. It is one of two things, and confusing them produces two identical captures that prove nothing:

- **A bug reproduced** on the PR's base, `origin/<base branch>` (`.gatework/references/agent-briefs.md` → *Verifying agent* defines it): before is broken, after is fixed.
- **A feature absent:** before is the world without the feature, meaning the flag off or the entry point missing.

## Is a live run required?

Run `gatework app check`, with `--base origin/<parent branch>` for a stacked unit. It compares the branch with that base against `gatework config get app.ui_paths`:

The `live run:` and `diagram:` lines decide the visuals, captures and diagram alike: `.gatework/references/evidence.md` → *Visuals* gives the capture decision for each value. Pass that decision to the verifying agent, and record it for the evidence lens.

The `app:` line says how the app runs, not whether to capture. `not configured` when the decision is to capture: in gated mode, report it and capture the way the brief allows. In autopilot, `.gatework/references/autopilot.md` → *Before the PR* decides.

## Dispatch

Fill `.gatework/references/agent-briefs.md` → *Verifying agent* with the branch, the SHA that was pushed, the before state, the flow, the visible difference, the brief's Done-when lines, the `gatework app check` result, and the capture decision. The template carries the proof rules: focused named checks, revert-run-restore, identical-flow captures taken before then after, or a request demo (with caller rows only behind an auth boundary), mock comparison, device claims, and credentials. The full, unfiltered suite is not this step's: it runs once on the final head (`gw-build` → *Final run*).

If the change touches a mobile surface, flag the real-device pass for a person in the hand-off; the agent cannot do it.

## After the report

- **No meaningful before state is a blocker.** Stop and report; do not continue to review.
- Write the evidence: `gatework task note <id> evidence -` with check names, results, capture paths, and the unverified list on stdin, never the verify document itself: its image links resolve only on the PR artifact. Write the verify document in the scratch folder for every verified change, in the shape `.gatework/references/evidence.md` → *The verify document* gives, and keep it for the hand-off, which publishes it with `gatework task evidence` as the `verify` artifact pinned to the SHA this step verified. Its rows come from the agent's report and the output it kept, never from the implementer's report or the brief's intent: a claim with no kept output is ⚠️ at best. A request transcript goes in its raw output block. Captures and the diagram stay outside the repo (`.gatework/references/agent-briefs.md` → *Verifying agent*). Before keeping the file, open every permalink and diagram label at the ref it names (`.gatework/references/evidence.md` → *Visuals*). Then record the stage: `gatework task stage <id> verify "<one line: the verdict and the SHA>"`.
- If anything changes the code after this step, this evidence is stale and the step runs again.
- Nothing is left running: `gatework app status` prints `No app running`.
