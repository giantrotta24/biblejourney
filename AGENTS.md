<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- gatework:start -->
## How work happens in this repo (gatework)

Project context lives in `docs/gatework/`. Read `context.md` and `traps.md` before changing code.

- Changes run through the `gw-build` skill: intake, brief, implement, verify, review, final run, hand-off. A person approves the brief before code is written; small fixes keep that gate, and their brief is four lines. In gated mode each step after the drafted PR body (opening the PR, the review panel, the fix loop) is its own yes or no.
- A task is complete once its PR is ready for a person's review. Later tweaks open a follow-up task (`gatework task open <id> --follows <parent> --reason missed|new`, with the person's answer to whether the pipeline should have caught it); a complete task is never reopened.
- `gatework mode` says whether a run is gated or in autopilot. The autopilot rules are in `.gatework/references/autopilot.md`.
- Research may conclude the plan is wrong. Say so, with the proof.
- A test counts only after you have watched it fail for the reason the change addresses.
- While iterating, run focused checks and call them focused. Claim green only from the one full, unfiltered run on the final head, which the CLI runs and records itself (`gatework task stage <id> final`); `gatework diff check` says when a docs-only change needs less. Name the checks that passed; never write "CI passed".
- Clean means clean outside the brain: `gatework tree check` exits 0. The brain is gatework's own state and lands in its own commit.
- Attach evidence instead of narrating it: command output, before and after captures, and a list of what was not verified; on a PR, evidence goes up as pull request artifacts when the owner turned them on. Evidence leads with the verdict and folds raw output at the end (`.gatework/references/evidence.md`).
- Pin the ref you read. Every claim about code carries a `file:line` at that ref.
- A missing permission or an empty search result is not proof that something is absent.
- Write to the brain only through the `gatework` CLI (`gatework log`, `gatework task`, `gatework trap`), so every update lands in the PR and is reviewed there. That rule is for agents. A person may fix the sections of `context.md` other than Log by hand, since `gatework log` only appends to the Log: in a normal PR in committed or shared-brain mode, or in place in local mode, where the brain stays out of git.
<!-- gatework:end -->
