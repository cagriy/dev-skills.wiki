# Conventions

Rules the skills enforce and that you'll notice as a user.

## Features

- **One feature per folder.** All artefacts for a given feature live under the same `features/feature-v<N>-<desc>/` in the target project.
- **Integer versions only.** `v1`, `v2`, … `v10`, never `v1.0` or `v1.2`. Versions compare numerically, so `v10` > `v9`.
- **No minor revisions of stage files.** To revise a stage, re-run it on a new feature version (the default), or pass an explicit `version=<N>` to overwrite; the skill asks before overwriting.
- **The tracker** (`feature-v<N>-tracker.html`) is a single self-contained HTML page summarising each stage, with a 4-step progress bar (`storm` → `design` → `plan` → `implement`). Each skill fills only its own section and flips only its own progress step; a step is either grey (not done) or green (done).
- **Mockups live with their feature**, under `features/feature-v<N>-<desc>/mockups/`, and only `feature-mockup` writes there. They are self-contained, offline, non-functional reference pages: never application code, never wired into the project, never placed in its template or asset tree. Rejected alternatives are kept, not deleted, since they are the record of what was considered.
- **You review mockups as artifacts, not as file paths.** Each page is published as a Claude Artifact and presented as a link, so you open it in a click, on any device, without leaving the conversation; artifacts start private and are yours to share or not. Revising a direction republishes the same page, so the link you already have updates in place, while a genuinely new direction gets its own link. The file in the feature folder remains the source of record, and a session without artifacts simply presents that file instead — nothing else about the step changes.
- **A mockup is only produced when there's a visual decision to take.** No user-visible surface, a mechanical delta, an appearance you already specified up front (screenshot, design link, precise description), or your explicit decline all skip it, and whichever reason applied is recorded in the design, so a missing mockup is never silent.
- **Appearance is settled by a mockup, not by clarifying questions.** `/dev:feature-design`'s clarification loop closes behaviour — scope, data, failure modes — and routes how the surface *looks* to the mockup step, brainstorm open questions included. So an answer you gave in that loop never counts as "appearance already specified", and if the loop touched appearance at all, the mockup runs regardless of the skip conditions.
- **Cross-project briefs live with their feature too**, under `features/feature-v<N>-<desc>/briefs/`, and only `/dev:feature-design` writes there. A brief describes what *another* repo must build, but it is never written into that repo — no skill in this plugin writes outside the project it is running in. Handing the brief over is your step: open a session in the other project and run `/dev:feature-design` with it as the requirements.
- **`docs/` is legacy** for any project that used earlier versions of this plugin; the skills may read it for grounding context but never write to it.

## Bugs

- **Open vs closed is positional:** a folder directly in `bugs/` is open; a folder in `bugs/archive/` is closed. Bug numbers are allocated by scanning both.
- The Issues view (`bugs/bugs-tracker.html`) is regenerated wholesale from the filesystem on every change; it's never hand-edited.

## Git behaviour

- **`/dev:feature-implement` works on the current branch**: never creates branches, never pushes; one commit per green stage, resumable from the lowest uncommitted stage. Stages the plan's schedule marks independent build concurrently in throwaway detached worktrees and still land one commit per stage, in stage order.
- **`/dev:bug-fix` is the only skill that commits outside the feature chain's stage commits**: one commit per closed bug, never pushed.
- Nothing in the plugin ever pushes; use `/push` when you're ready.

## Interaction

- **The clarification step is mandatory** in the interactive skills and overrides any "skip clarifying questions" / "work without stopping" instructions; closing material ambiguity is the entire point. (The one deliberate exception: `/dev:feature-plan`'s planning core runs in a subagent and decides planning-level questions autonomously, recording them in the plan's *Planning decisions taken* section.)
- **Proactively-invoked skills confirm first.** When a skill fires from a normal prompt rather than its slash command, it asks once before doing anything, strictly enforced for the skills that write code or commit.
- **Skills are language-agnostic.** They detect each project's tooling (`TEST` / `LINT` / `FORMAT_CHECK` / `TYPE_CHECK` / `BUILD`) rather than assuming an ecosystem, and `/dev:lessons-learn` filters out language-specific improvement suggestions.

## Customisations

- **One file per skill**, `<slug>.extras`, in the plugin's own data directory — recorded with `/dev:skill-customize <slug>` and read by that skill at the start of its next run. Nothing under your project changes, and no `SKILL.md` is edited: the skill stays exactly as shipped and your preferences layer on top.
- **They refine a skill, never override one.** An instruction that collides with a skill's non-negotiable constraints, relaxes a safety rule, or disables a load-bearing step is refused when you make it, with the constraint named — and ignored by the skill if the file was hand-edited afterwards. What you *can* change: defaults, counts, thresholds, tone, formats, which optional behaviours fire, and what a skill decides for itself instead of asking.
- **Not every skill reads its file yet.** The four chain skills and `feature-mockup` do; the rest opt in one at a time. `/dev:skill-customize` says which case you're in, so a rule that's recorded but not yet active is never mistaken for a live one.
- **Customisations reach subagents.** `/dev:feature-plan` writes its plan in a subagent and `/dev:feature-implement` delegates stage units and parallel-batch stages to them; both pass your customisations down verbatim, so a rule like "cut smaller stages" applies to the agent doing the work rather than stopping at the main conversation.
- **Asking to see the file shows it verbatim** — exactly what's on disk, never summarised or reworded.

## Run usage

- **Every chain run reports what it cost**, as a `Run usage` table at the end of the run and a matching panel in the feature tracker. Elapsed time is wall clock; *run time* excludes the stretches where the skill was waiting on you, so it reflects work rather than your coffee break.
- **Subagent cost is counted separately and totalled.** `/dev:feature-plan` runs its planning core in a subagent and `/dev:feature-implement` delegates stage units and parallel batches, so the `main` and `subagents` columns show where the work actually went.
- **The usage log is JSONL, not a JSON array** — one `{...}` object per line at `<config-dir>/dev-skills/usage/runs.jsonl`. This deliberately differs from the eval logs under `~/.claude/evals/`, which are arrays: an array has to be read, modified and rewritten, so two parallel sessions finishing a stage at the same moment can silently drop one entry. A single append of one line cannot. The log starts empty and is never backfilled.
- **Nothing from your conversation reaches the log.** The figures are read from Claude Code's own session transcripts, but only numeric usage fields, timestamps and identifiers are extracted — never prompts, replies, file contents or tool arguments.
- **Reporting never breaks a run.** Any problem — no transcript, no `python3`, a cleared session — prints one `usage report skipped — …` line and the skill carries on. A run that halts early still reports, marked `halted`, so stopped runs stay visible in the log rather than vanishing and skewing every average drawn from it.

## Eval scores

- **Polarity differs by suite:** `evals-code-run` scores are the *percentage of the change affected by issues* (higher is worse); `evals-e2e-run` scores are *rubric items met* (higher is better). See [Evals and Lessons](Evals-and-Lessons).
