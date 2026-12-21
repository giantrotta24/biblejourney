# Evidence

How the pipeline's evidence reads to a person: the `verify` document, the visuals, the review table, and the PR body. `gw-verify`, `gw-review`, and `gw-build` point here. Change the shape here, not in a copy.

A person reads the top of each document and stops. So the verdict comes first, the proof is a table of links, and anything raw is folded at the end.

## The verify document

The Markdown file gw-verify writes in the scratch folder, which hand-off publishes with `gatework task evidence <id> verify`. In this order:

1. **The verdict line:** `# ✅ Verified at <short SHA>`, the SHA linked to its commit and equal to the `--commit` the artifact is pinned to. `❌` when any Done-when row is ❌, otherwise `⚠️` when any row is ⚠️, otherwise `✅`.
2. **The result:** one bold sentence that says what now works, in the reader's terms. At most one plain sentence after it on the mechanism.
3. **The visuals** (*Visuals*), each with alt text that says what it shows: the diagram first, then the before/after capture. None when neither is required.
4. **Done when → proof:** a table with one row per Done-when or acceptance line in the approved brief, in its words.

   | Done when | Proof |
   |---|---|
   | `<the brief's line>` | ✅ `<link>` · `<what it shows>` |

   Each row starts ✅ (proven by a check that ran), ⚠️ (argued from the code, or proven only in part: say which), or ❌ (fails). Proof is a link: a permalink pinned to a commit SHA (`https://<host>/<owner>/<repo>/blob/<full sha>/<path>#L<a>-L<b>`), a CI job, or a run. A check that ran only on this machine says `(local run)` and has its output in the raw block below. A ⚠️ row says what was not run.
5. **Cause and scope,** one line each, every one that applies: **Why it broke:** for a bug, the cause with a permalink. **Not shown:** what this evidence does not cover, such as a device pass or a third-party service in test mode.
6. **`<details><summary>Rerun it yourself</summary>`:** the commands, the ref for the before run, and anything set up by hand.
7. **`<details><summary>Raw output</summary>`:** the kept output behind every ✅ row, before then after, each in a fenced block, trimmed to the lines that show the result. Say what was trimmed.

Every claim in rows 1 to 5 is backed by output that was kept. A capture that holds an error (a sandbox refusal, a failed boot) proves that error and nothing else: the row is ❌ or ⚠️, never ✅.

Before publishing, open each permalink at the SHA it names, and each bare `path:line` at the pinned commit, with `git show <sha>:<path>`, and read the lines. `gatework task evidence <id> verify` refuses a `blob` link into the PR's repository that names a branch, a file missing at that commit, or a line past its end, and a relative image with no matching `--attach`. It reads common Markdown, not all of it (a fence inside a list item or indented code can fool it), and it cannot read a diagram, so the check by hand still applies.

## Visuals

`gatework app check` decides, the same way on every run (with `--base origin/<parent branch>` for a stacked unit):

| `app check` says | The verify document carries |
|---|---|
| `live run: required` | A before/after capture of the identical flow at the base and at the head |
| `live run: unknown` | That capture when the change is visible, and a line saying which call was made |
| `diagram: required` | A walkthrough diagram of the change |
| a capture and a diagram | Both, diagram first |
| neither | Neither, and no placeholder |

The `live run:` line is the capture decision, and the verifying brief, gw-verify, and the evidence lens all use it:

- `live run: required`: capture. Skipping it is a blocker.
- `live run: not required`: no capture, even when the change is visible. When it is visible, the Not shown line says so and the hand-off names the path `app.ui_paths` is missing.
- `live run: unknown` (no `app.ui_paths` set): judge whether the change is visible and capture when it is. The verify document says which call was made and why.

`app: not configured` changes how the capture is taken, not whether.

**The before/after capture.** One image with the two states side by side, base left and head right, each labeled with its ref and short SHA. Or two images, before then after.

**The diagram** shows how the change flows through the source paths listed under `diagram: required`: the entry point, each step the change touches, and where the behavior differs from the base. Label each step that still exists with `path:line` at the pinned commit. Mark a removed step as removed and label it at the base, as `<base short SHA>:path:line`. Read every label with `git show <ref>:<path>` at the ref it names, never from memory or the diff's hunk headers. Mark what the change added or altered. Draw it as a small self-contained HTML or SVG page and render it to an image with any headless browser on the machine. When nothing can render it, put the diagram in a fenced block as text arrows instead, which reads fine on any page.

**Images.** JPG for screenshots, PNG for diagrams, each under 1 MB. They go up with `--attach` and are linked by file name, never committed and never inlined in the body. With no images, the document is text only and renders the same.

## The review table

gw-review's result in the PR body's Review section, one row per lens that ran:

| Lens | Result | Why |
|---|---|---|
| `<lens>` | ✅ | `<what was checked, with a permalink when it rests on a line>` |
| `<lens>` | ⚠️ `<highest severity>` | `<each confirmed finding in one line, with its severity and its latest recorded outcome>` |

Then one line naming each skipped lens and why, and one line per `gatework diff check` hit with its resolution. A clean pass is a table of ✅ rows, not prose.

## The PR body

Short, and it links rather than repeats. The opening lines and the open block come first, written as `.gatework/references/autopilot.md` → *High risk*, *Grew past small*, and *The PR* say. Then, in this order:

1. **Description:** two or three plain sentences. The first says, in bold, what changes for the person who uses it; then how, at mechanism level. No file-by-file walk.
2. **Done when → proof:** one short row per Done-when line. A row links straight to proof that already exists, such as a CI job or a permalink; a row whose proof is in the verify document points at the `verify` line under the table, or, with `pr.artifacts` off, at the verify proof pasted there. Under the table come the evidence lines: when `pr.artifacts` is on, a `verify` line and a `final-run` line, each drafted with the commit it will be pinned to and updated with the publish result (`gw-build` → *Hand-off*); when it is off, the verify proof and the final-run line. Never paste what an artifact already holds.
3. **Review:** the review table. Then, when the workflow updates the body after a panel round, one line per round: found, fixed, still open, and its tier when recorded, linked to that round's `review` artifact when it has one, otherwise to the posted panel review. Fold the round lines in `<details><summary>Review rounds</summary>` once there are more than two.
4. **Deviations from the approved brief** and **Comments not acted on,** when the fix loop produced any (`.gatework/references/autopilot.md` → *After the PR*).
5. **Not verified:** one line each, or leave it out when nothing was skipped.

Every body, with `pr.artifacts` on or off and under a repo template too, has a final-run line carrying the `pr-body phrase:` the final run printed, and the checkout-config note when the `final:` line has one (`.gatework/references/autopilot.md` → *After the PR*); once the final run has recorded that phrase, `task complete` refuses a stored body without it. A body drafted before the final run says the line is pending; after each green final run, rewrite it in the stored body (`gatework task note <id> pr-body -`) with the phrase that run printed, artifacts on or off. A fallback for one artifact replaces only that artifact's line and starts with `fallback: <reason>`, and a final-run fallback keeps that phrase and the checkout-config note.

### Write it for a person

The rules above fix the lines, sections, markers, and phrases a body must carry, and `task complete` checks some of them. Keep every one of them. This is about the words in them and around them, written for a person with a minute to spare. Under a repo template, the template owns the sections and their order, and these wording rules still hold.

- **Answer first.** The Description (under a repo template, its first summary section), after the top lines and the open block, opens with where the PR stands and what changes for the person who uses it, in their words.
- **Plain words.** In the Description and the proof rows, name a function, flag, or path only when the reader needs it to act or check something. The review table and round lines keep their lens names and counts.
- **One line, one point.** A proof row, a Not verified line, and an open finding's evidence line each say one thing: what was shown, what could still go wrong, or what did not run. A line that needs a second read gets shorter wording, not dropped: every Done-when row and every open finding's evidence and recommendation stay.
- **Fold the history.** A roll-up's unit and fix rows go in a `<details>` block at the end of the body, and round lines fold inside Review as item 3 says. Rerun commands stay in the verify document.
- **First-screen test.** Someone who didn't build it should get what changed, whether it works, and what is left from the first screen. When a draft fails that, cut wording before adding lines.
