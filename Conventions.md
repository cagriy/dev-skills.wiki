# Conventions

Rules the skills enforce and that you'll notice as a user.

## Features

- **One feature per folder.** All artefacts for a given feature live under the same `features/feature-v<N>-<desc>/` in the target project.
- **Integer versions only.** `v1`, `v2`, … `v10`, never `v1.0` or `v1.2`. Versions compare numerically, so `v10` > `v9`.
- **No minor revisions of stage files.** To revise a stage, re-run it on a new feature version (the default), or pass an explicit `version=<N>` to overwrite; the skill asks before overwriting.
- **The tracker** (`feature-v<N>-tracker.html`) is a single self-contained HTML page summarising each stage, with a 4-step progress bar (`storm` → `design` → `plan` → `implement`) and a **Usage** tab holding the feature's cost so far. Each skill fills only its own section and flips only its own progress step; a step is either grey (not done) or green (done).
- **Mockups live with their feature**, under `features/feature-v<N>-<desc>/mockups/`, and only `feature-mockup` writes there. They are self-contained, offline, non-functional reference pages: never application code, never wired into the project, never placed in its template or asset tree. Rejected alternatives are kept, not deleted, since they are the record of what was considered.
- **You review mockups as artifacts, not as file paths.** Each page is published as a Claude Artifact and presented as a link, so you open it in a click, on any device, without leaving the conversation; artifacts start private and are yours to share or not. Revising a direction republishes the same page, so the link you already have updates in place, while a genuinely new direction gets its own link. The file in the feature folder remains the source of record, and a session without artifacts simply presents that file instead.
- **You answer a mockup where you look at it.** Each page carries a feedback bar that sends your choice to the session; each round is one set of options, either side by side on one page or one per page, never both, so two pages never compete for the same decision. The bar is plugin code injected by a tested script, and it is the only script on an otherwise non-functional page. Opened from disk, it tells you to reply in chat.
- **A mockup is only produced when there's a visual decision to take.** No user-visible surface, a mechanical delta, an appearance you already specified up front (screenshot, design link, precise description), or your explicit decline all skip it, and whichever reason applied is recorded in the design, so a missing mockup is never silent.
- **Appearance is settled by a mockup, not by clarifying questions.** `/dev:feature-design`'s clarification loop closes behaviour — scope, data, failure modes — and routes how the surface *looks* to the mockup step, brainstorm open questions included. So an answer you gave in that loop never counts as "appearance already specified", and if the loop touched appearance at all, the mockup runs regardless of the skip conditions.
- **Cross-project briefs live with their feature too**, under `features/feature-v<N>-<desc>/briefs/`, and only `/dev:feature-design` writes there. A brief describes what *another* repo must build, but it is never written into that repo — no skill in this plugin writes outside the project it is running in. Handing the brief over is your step: open a session in the other project and run `/dev:feature-design` with it as the requirements.
- **`docs/` is legacy** for any project that used earlier versions of this plugin; the skills may read it for grounding context but never write to it.

## Design language

- **`DESIGN.md` at the project root records the design language**, following the convention Google Stitch introduced, so other agents find it too. The plugin manages one marked region, between `<!-- design-language:start -->` and `<!-- design-language:end -->`. Everything outside it is yours: never edited, and read as decisions that outrank the code. To override something, write outside the region; edits inside it are overwritten on the next run. An existing `DESIGN.md` gets the region appended.
- **One writer.** Only `/dev:design-language-update` writes `DESIGN.md` and `design/specimen.html`. `/dev:feature-design` calls it; `feature-mockup`, `/dev:feature-plan` and `/dev:feature-implement` only read the file. It never commits: `/dev:feature-implement` commits both files with the feature that changed them.
- **Every entry says where it came from**: a `path:line` in your code, an accepted mockup, a decision of yours with its date, a change pending for feature v<N>, or a decision the skill took, with its reason. A change you accept in a mockup is recorded as `pending v<N>` at design time; it becomes active once the code matches, and turns into drift if that feature finishes with the code still different.
- **The specimen is that language as a page.** `design/specimen.html` is rebuilt only when the recorded data changes, and republished to the same artifact link.
- **Moving an older customisation.** A `feature-mockup.extras` rule about the design language of a project with no UI yet (a house palette, a type stack, a density) no longer steers anything: the mockup reads `DESIGN.md` now. Record it again with `/dev:skill-customize design-language-update`.

## Bugs

- **Open vs closed is positional:** a folder directly in `bugs/` is open; a folder in `bugs/archive/` is closed. Bug numbers are allocated by scanning both.
- The Issues view (`bugs/bugs-tracker.html`) is regenerated wholesale from the filesystem on every change; it's never hand-edited.

## Git behaviour

- **`/dev:feature-implement` works on the current branch**: never creates branches, never pushes; one commit per green stage, resumable from the lowest uncommitted stage. Stages the plan's schedule marks independent build concurrently in throwaway detached worktrees and still land one commit per stage, in stage order.
- **`/dev:bug-fix` is the only skill that commits outside the feature chain's stage commits**: one commit per closed bug, never pushed.
- Nothing in the plugin ever pushes; use `/push` when you're ready.

## Interaction

- **The clarification step is mandatory** in the interactive skills and overrides any "skip clarifying questions" / "work without stopping" instructions; closing material ambiguity is the entire point. (The one deliberate exception: `/dev:feature-plan`'s planning core runs in a subagent and decides planning-level questions autonomously, recording them in the plan's *Planning decisions taken* section.)
- **Proactively-invoked skills confirm first.** When a skill fires from a normal prompt rather than its slash command, it asks once before doing anything, strictly enforced for the skills that write code or commit. A stage started by a relaunch or handover arrives as a typed command, so it doesn't ask.
- **A skill ends its turn mid-run in two places only:** a mockup waiting for your answer on the page, and a relaunch or handover that the declared tool acknowledged. Every other helper runs inline and carries straight on.
- **Skills are language-agnostic.** They detect each project's tooling (`TEST` / `LINT` / `FORMAT_CHECK` / `TYPE_CHECK` / `BUILD`) rather than assuming an ecosystem, and `/dev:lessons-learn` filters out language-specific improvement suggestions.

## Customisations

- **One file per skill**, `<slug>.extras`, in the plugin's own data directory — recorded with `/dev:skill-customize <slug>` and read by that skill at the start of its next run. Nothing under your project changes, and no `SKILL.md` is edited: the skill stays exactly as shipped and your preferences layer on top.
- **They refine a skill, never override one.** An instruction that collides with a skill's non-negotiable constraints, relaxes a safety rule, or disables a load-bearing step is refused when you make it, with the constraint named — and ignored by the skill if the file was hand-edited afterwards. What you *can* change: defaults, counts, thresholds, tone, formats, which optional behaviours fire, and what a skill decides for itself instead of asking.
- **Not every skill reads its file yet.** The four chain skills, `feature-mockup`, `design-language-update` and `session-control` do; the rest opt in one at a time. `/dev:skill-customize` says which case you're in, so a rule that's recorded but not yet active is never mistaken for a live one.
- **Customisations reach subagents.** `/dev:feature-plan` writes its plan in a subagent and `/dev:feature-implement` delegates stage units and parallel-batch stages to them; both pass your customisations down verbatim, so a rule like "cut smaller stages" applies to the agent doing the work rather than stopping at the main conversation.
- **Asking to see the file shows it verbatim** — exactly what's on disk, never summarised or reworded.

## Session control

- **Opt-in, one file.** `session-control.extras`, recorded with `/dev:skill-customize session-control`. With no file the chain skills never load the helper and behave as before. Deleting the file switches it all off.
- **Three kinds of line.** Keywords are case-insensitive, and the `_(added …)_` stamp `/dev:skill-customize` appends is ignored.

  | Kind | Form |
  |---|---|
  | Control | ``Session control: relaunch with the tool `<tool>`; a live call answers "<prefix>".`` |
  | Profile | `<slug>[, <slug>…]: <model> / <effort> — ask before switching.` or `… — switch without asking.` |
  | Handover | `Handover: automatic.` or `Handover: ask.` (the default) |

  The tool name must match `[A-Za-z0-9_:-]+`, and profile slugs are the four chain skills. A profile's model matches when its word appears in the session's model id or name; its effort must be equal. A part the skill can't read counts as matching, so an unknown harness never triggers a relaunch.
- **No control line, no session control.** A malformed file — two control lines, an unknown slug, two profiles for one slug, a control line missing its tool or prefix — turns it off for that run, and the stage names the offending line once.
- **A switch is a relaunch.** Changing model or effort always clears the conversation and restarts the stage; there is no in-place switch. A handover sends a model and effort only when the next stage's profile says `switch without asking`; otherwise the next stage keeps the current session.
- **Holds always ask.** Even in `automatic` mode, a plan whose *Deviations from design* isn't "None", and a design that wrote briefs for other projects, put the chain offer to you — with "Not now" recommended for a deviation, or for briefs that need a joint plan.
- **Queued means acknowledged.** A stage ends its turn only when the tool's answer starts with the declared prefix. A refusal, an error, a declined permission prompt or a missing tool carries on in the current conversation, with at most one line saying so.
- **`solo` and `from=`.** A leading `solo` keeps one stage from handing over or offering. `from=<slug>` is added by the chain itself to a relaunched or handed-over run, and a run that carries it is never asked about or relaunched again.

## Run usage

- **One report per feature cycle, printed where the chain stops.** A stage closes its usage window quietly; chat gets a `Cycle usage` table when you decline the offer, run a stage `solo`, a stage halts, or `/dev:feature-implement` finishes. It covers every logged run of that feature version in this repo — re-runs and halted runs included — with one column per stage: each token type and its cost, the cost per stage, the models, run counts and elapsed time. A stage with no logged run shows `—`.
- **Cost is API list price, dated.** Each request is priced from a table pinned in the plugin: input, cache writes by lifetime, cache reads, output and web searches, with Haiku 5.5's prompt-size tier and fast-mode rates decided per request. The footnote gives the table's date and says it isn't subscription billing. A model the table doesn't price is counted but not costed: its cost cells carry `+` and the footnote names it. Runs logged before costs were recorded are priced from their totals only when that is exact.
- **The tracker shows it too.** Each stage panel keeps its own table — elapsed and *run time* (which excludes the stretches the skill was waiting on you), requests, throughput and tokens — and its headline chip gains the stage's cost. The **Usage** tab after Implementation holds the cycle report, rewritten after every stage, including stages that handed over silently. A tracker created before the tab existed keeps working without it.
- **Subagent cost is counted separately and totalled.** `/dev:feature-plan` runs its planning core in a subagent and `/dev:feature-implement` delegates stage units and parallel batches, so each stage panel's `main` and `subagents` columns show where the work actually went.
- **The usage log is JSONL, not a JSON array** — one `{...}` object per line at `<config-dir>/dev-skills/usage/runs.jsonl`. This deliberately differs from the eval logs under `~/.claude/evals/`, which are arrays: an array has to be read, modified and rewritten, so two parallel sessions finishing a stage at the same moment can silently drop one entry. A single append of one line cannot. The log starts empty and is never backfilled; lines written before costs were recorded keep their shape.
- **One log per profile.** A cycle reads the log under the Claude config directory it runs in; a stage run under another profile shows `—`.
- **Nothing from your conversation reaches the log.** The figures are read from Claude Code's own session transcripts, but only numeric usage fields, timestamps and identifiers are extracted — never prompts, replies, file contents or tool arguments. The working directory is recorded, so a cycle can tell repos apart.
- **Reporting never breaks a run.** Any problem — no transcript, no `python3`, a cleared session — prints one `usage report skipped — …` line and the skill carries on. A run that halts early still reports, marked `halted`, so stopped runs stay visible in the log rather than vanishing and skewing every average drawn from it.

## Eval scores

- **Polarity differs by suite:** `evals-code-run` scores are the *percentage of the change affected by issues* (higher is worse); `evals-e2e-run` scores are *rubric items met* (higher is better). See [Evals and Lessons](Evals-and-Lessons).
