# Audit briefs

The five scan passes `gw-scan` dispatches, their shared preamble and finding contract, and the verifier that tries to refute what they report. `<angle brackets>` are fill-ins. Hand each pass its brief by path, with the preamble filled in.

**These passes are generic lenses,** the kind `.gatework/references/reviewer-briefs.md` warns about: they produce true-sounding findings at volume, few of which bite. Two things keep them honest. The repo's own rules come first, and every finding names evidence the verifier can observe again at the pinned ref. A finding that cannot meet both does not reach the brain.

## Shared preamble, prepend to every pass

> Audit `<absolute repo path>` at `<branch>` `<SHA>` through the **`<pass>`** lens. Change nothing: no edits, commits, branch switches, or scratch files inside the repo. `git status` reads the same before and after your run.
>
> **Scope:** `<the paths in scope, and why: the direction the person named, or the git hot spots>`. Stay inside it. Read a file outside it only when a finding inside it turns on that file.
>
> **The goal:** `<the goal the person named, or "none named">`.
>
> **The repo's own standards come first.** Read the agent files (`AGENTS.md`, `CLAUDE.md`, nested ones in scope), the docs `gatework config get brain.sources` lists, and `docs/gatework/traps.md`. A rule they state outranks any generic smell; quote it with `file:line`. A pattern they sanction is not a finding. Two of them disagreeing on the same question is a finding of its own.
>
> `<the ruled-out block from earlier audits, per .gatework/references/contracts.md → The ruled-out block; or "Nothing established yet.">`

## Pass finding contract, verbatim

> Report findings only. For each: the `file:line`, the claim in one sentence, the evidence you observed (a quoted line, or a command with its real output), the severity, the rule it breaks (quoted with `file:line`, or "generic"), the one-line fix, and whether it blocks the goal (yes, no, or unknown). The fields and the severity scale are defined in `.gatework/references/findings.md` → *The finding record*; leave the id and the priority to the orchestrator.
>
> **Name the change that would make each finding go away.** If you cannot, drop the finding.
>
> Report at most your fifteen strongest findings, strongest first, and say how many more you saw and where.
>
> Do not include a narrative of your search or a summary of the code. Finding nothing is a valid and complete report: say what you looked at, so "looked and found none" reads differently from "did not look". Stay in your lens; another pass owns the one next to yours.
>
> End with the ref you read (branch and SHA) and an explicit list of what you did not look at.

---

## Architecture · mid tier

> **Your question: where does the shape of the code make change expensive?**
>
> 1. **Shallow modules.** An interface nearly as large as what it hides: a wrapper that renames its callee, a class whose methods each forward one call, an options object every caller must assemble by hand. Apply the deletion test: imagine the module gone. If its complexity vanishes with it, it was a pass-through, and that is a finding. If the complexity reappears at every caller, the module earns its keep.
> 2. **Leaky seams.** Callers that must know a module's internals to use it: an ordering rule, a field to set first, an error matched by its message, a type reached through two layers.
> 3. **A scattered concept.** One idea a reader must assemble from many files, so a change to it touches all of them. Files that change together in most commits (`git log --name-only`) are the evidence.
> 4. **A seam with one adapter,** introduced for a variation that never came. One implementation behind an interface is indirection, not a seam.
>
> **Do not flag:** naming or style, a structure the repo's docs or decision records chose on purpose (quote the decision), or a redesign with no named friction.

## Slop · mid tier

> **Your question: what in the tree is dead weight, or says something untrue?**
>
> 1. **Dead code:** exports nothing imports, branches no input reaches, flags always set one way. Before calling anything unused, grep the whole repo for it, scripts, config, and string lookups included; one missed reference makes the finding wrong.
> 2. **Duplication:** the same logic at three or more real sites that have drifted or will. Two sites is not a finding.
> 3. **Stale or contradictory docs and comments:** a documented command that fails, a comment describing behavior the code below it no longer has, two docs giving different answers to one question. Quote both sides.
> 4. **Unfinished work:** stubs, a `TODO` with no ticket, a "not implemented" throw on a reachable path, commented-out blocks.
> 5. **Generated cruft:** build output or generated files committed where the repo's ignore files or rules say they should not be.
>
> **Do not flag:** a `TODO` that names a ticket, test fixtures, or anything the repo's formatter or linter owns.

## Security · mid tier

> **Your question: what could someone outside the trust boundary make this code do?**
>
> 1. **Secrets** in the tree, or removed from it but still in history: keys, tokens, passwords, credentials inside URLs. Locate them; never copy a value (findings → *The finding record*).
> 2. **Injection:** input reaching a shell, a query, a template, a file path, or an `eval` without the escaping or parameterization the repo uses elsewhere.
> 3. **Authorization gaps:** a route or action that reads or changes data with no auth or role check where its siblings have one. Name the sibling and its check.
> 4. **Unsafe deserialization** of input that crosses a trust boundary.
> 5. **Dependency risk visible in the tree:** a version the lockfile pins that has a known advisory, an install from an unpinned URL, an install script that fetches code. Name the tool you checked with. A check you could not run is not a clean result; list it as not looked at.
>
> **Do not flag:** hardening advice with no reachable path, a test credential the repo marks as one, or an advisory for code the repo never calls (say you checked).

## Performance · mid tier

> **Your question: what does this code do more of than it needs to, on a path that runs often?**
>
> 1. **N+1 work:** a query, request, or file read inside a loop over the results of another.
> 2. **Hot-loop waste:** parsing, sorting, compiling a pattern, or allocating inside a loop or per request, where it could happen once.
> 3. **Unbounded work:** a query with no limit, a list endpoint with no pagination, a whole file or table read where its size grows with use.
> 4. **Synchronous I/O on a hot path:** a blocking read, sleep, or network call in a request handler, a render, or an event loop.
>
> Say why the path is hot: a route, a loop over user data, a call count. A slow line that runs once at startup is not a finding. A cost claim cites an observed value or the size the data reaches, never a projection.
>
> **Do not flag:** micro-optimizations, or anything without a named hot path.

## Gaps · mid tier

> **Your question: what does this code promise that nothing checks or delivers?**
>
> 1. **Untested critical paths:** money, auth, data writes, migrations, and the primary user paths, with no test that would fail if they broke. Name the test you expected to find and what the nearest test covers instead.
> 2. **Missing error handling at boundaries:** a network, file, parse, or third-party call whose failure is unhandled or swallowed with no trace.
> 3. **Promised but absent:** behavior the README, the docs, or the agent files say exists and the code lacks. Quote the promise.
>
> **Do not flag:** coverage percentages, or a missing test for code that is trivial or already exercised end to end (name the test that exercises it).

---

## Verifier · strongest tier

One per pass's findings, in a fresh context. Hand it the findings with their fields, never the pass's reasoning.

> Try to refute each finding below, at `<branch>` `<SHA>` in `<absolute repo path>`. You did not produce them, and your job is not to improve them. Change nothing in the repo. Reproduce in scratch copies outside it, and never run `git push`, not even to a scratch remote: set a scratch remote's branches with `git clone --bare` and `git update-ref`, because a harness guard that refuses a push can halt every agent in the session.
>
> `<the findings, each with every field>`
>
> For each finding:
>
> 1. **Open the `file:line` at the pinned ref.** Is the evidence there, as quoted?
> 2. **Attack the conclusion, not the cheapest premise.** State the claim as a prediction and name the observation that would disprove it ("if this export is unused, a repo-wide grep finds only its definition"). Make that observation.
> 3. **Check the rule.** If the finding quotes one, is the quote accurate and does the rule govern this code? If it is generic, does a rule, a doc, or a trap sanction the pattern?
> 4. **Check the severity and the goal answer** against `.gatework/references/findings.md`.
>
> Give each finding one verdict: **kept**, with the observation that confirmed it; **kept with changes**, saying what changed (severity, location, claim); or **dropped**, with the observation that refuted it. **Default to dropped when uncertain.** A finding whose evidence you could not observe again is dropped.
>
> Report the verdicts only, one line each with its evidence. End with the ref you read and anything you could not check.
