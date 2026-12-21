---
name: gw-brief
description: Write the implementation brief a person approves before any code is written (gate 1 under gw-build). Use after gw-intake, or when the user asks for a brief, plan, or task prompt for a change in this repo.
---

# gw-brief

The brief is the artifact people most reliably skip writing and skip reading, which is exactly why it is a gate. Read `.gatework/references/contracts.md` → *Every brief carries* first.

## Size

Propose a size and a risk. The person confirms both when they approve the brief, so a change cannot quietly classify itself as small or safe.

Both sizes end with two lines:

- **Risk:** `normal` or `high`. High is a change that is hard to take back once it ships: a migration or schema change, auth, sessions, secrets, payments, a deploy. What high changes is in `.gatework/references/autopilot.md` → *High risk*.
- **Undo:** how to undo it once merged and deployed: a revert, a down migration, a flag, a restore. Write one for a normal change too; what a high-risk task needs from it is in `.gatework/references/autopilot.md` → *High risk*.

**Small,** four lines, then Risk and Undo:

- **What:** the change.
- **Why:** the impact.
- **Done when:** the observable result.
- **Fails first:** the test that should go red before the change, and why it fails.

**Full,** these, then Risk and Undo:

- Intent, in the requester's terms.
- The `Pinned ref:` line, and the plan with every file at a `path:line` anchor at that ref, in the forms `.gatework/references/contracts.md` → *Pin the ref, every time* gives; `task approve` checks them on a full task.
- Tests: each acceptance criterion with the test that proves it; for each existing test the change rewrites, the assertions that must survive. A presentational change stays inside the loose-layout rule in `.gatework/references/agent-briefs.md`; do not turn every criterion into an exact assertion.
- Library facts research read that the implementer cannot easily read itself.
- The falsification licence. What research ruled out is recorded in the task's Ruled out section with `gatework task note <id> ruled-out "<...>"`, not as a block inside the brief; what `task approve` requires of it is in `.gatework/references/contracts.md` → *Pin the ref, every time*.
- Out of scope, and the do-not-edit collision list.
- Acceptance in the repo's own commands: `gatework config get project.test`, `typecheck`, and `lint`, each only where set. If `test` is empty, say how the change will be tested instead.
- The before-state definition for verification.
- The report contract.

Keep it model-agnostic, and do not restate what the repo's agent files already say; point at them.

## Steps

1. Draft the brief.
2. **Resolve every file path in it against the pinned ref, and report the count:** "13 of 13 resolve". A brief with a wrong path sends an agent to build in the wrong place.
3. Show it. Under gw-build this is gate 1: wait for an explicit yes, and revise until approved.
4. Write only the approved brief to the task: `gatework task note <id> brief -` with the brief on stdin; a rewrite replaces the stored brief, so if `task approve` refuses it, write the corrected brief and approve again.
5. Record the size, the risk, and the approval, after writing the brief, so the hash covers the text that was approved: `gatework task size <id> <small|full>`, `gatework task risk <id> <normal|high>` (matching the brief's Risk line), then `gatework task approve <id> --quote "<the approver's own words>"`. The CLI stores the brief's sha256, and the build refuses to implement a brief that no longer matches it. Any later edit to the brief, its size, or its risk needs a new yes and a new `approve`.
