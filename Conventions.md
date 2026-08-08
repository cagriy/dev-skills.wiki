# Conventions

Rules the skills enforce and that you'll notice as a user.

## Features

- **One feature per folder.** All artefacts for a given feature live under the same `features/feature-v<N>-<desc>/` in the target project.
- **Integer versions only.** `v1`, `v2`, … `v10`, never `v1.0` or `v1.2`. Versions compare numerically, so `v10` > `v9`.
- **No minor revisions of stage files.** To revise a stage, re-run it on a new feature version (the default), or pass an explicit `version=<N>` to overwrite; the skill asks before overwriting.
- **The tracker** (`feature-v<N>-tracker.html`) is a single self-contained HTML page summarising each stage, with a 4-step progress bar (`storm` → `design` → `plan` → `implement`). Each skill fills only its own section and flips only its own progress step; a step is either grey (not done) or green (done).
- **Mockups live with their feature**, under `features/feature-v<N>-<desc>/mockups/`, and only `feature-mockup` writes there. They are self-contained, offline, non-functional reference pages: never application code, never wired into the project, never placed in its template or asset tree. Rejected alternatives are kept, not deleted, since they are the record of what was considered.
- **A mockup is only produced when there's a visual decision to take.** No user-visible surface, a mechanical delta, an appearance you already specified up front (screenshot, design link, precise description), or your explicit decline all skip it, and whichever reason applied is recorded in the design, so a missing mockup is never silent.
- **Appearance is settled by a mockup, not by clarifying questions.** `/dev:feature-design`'s clarification loop closes behaviour — scope, data, failure modes — and routes how the surface *looks* to the mockup step, brainstorm open questions included. So an answer you gave in that loop never counts as "appearance already specified", and if the loop touched appearance at all, the mockup runs regardless of the skip conditions.
- **`docs/` is legacy** for any project that used earlier versions of this plugin; the skills may read it for grounding context but never write to it.

## Bugs

- **Open vs closed is positional:** a folder directly in `bugs/` is open; a folder in `bugs/archive/` is closed. Bug numbers are allocated by scanning both.
- The Issues view (`bugs/bugs-tracker.html`) is regenerated wholesale from the filesystem on every change; it's never hand-edited.

## Git behaviour

- **`/dev:feature-implement` works on the current branch**: never creates branches, never pushes; one commit per green stage, resumable from the last committed stage.
- **`/dev:bug-fix` is the only skill that commits outside the feature chain's stage commits**: one commit per closed bug, never pushed.
- Nothing in the plugin ever pushes; use `/push` when you're ready.

## Interaction

- **The clarification step is mandatory** in the interactive skills and overrides any "skip clarifying questions" / "work without stopping" instructions; closing material ambiguity is the entire point. (The one deliberate exception: `/dev:feature-plan`'s planning core runs in a subagent and decides planning-level questions autonomously, recording them in the plan's *Planning decisions taken* section.)
- **Proactively-invoked skills confirm first.** When a skill fires from a normal prompt rather than its slash command, it asks once before doing anything, strictly enforced for the skills that write code or commit.
- **Skills are language-agnostic.** They detect each project's tooling (`TEST` / `LINT` / `FORMAT_CHECK` / `TYPE_CHECK` / `BUILD`) rather than assuming an ecosystem, and `/dev:lessons-learn` filters out language-specific improvement suggestions.

## Eval scores

- **Polarity differs by suite:** `evals-code-run` scores are the *percentage of the change affected by issues* (higher is worse); `evals-e2e-run` scores are *rubric items met* (higher is better). See [Evals and Lessons](Evals-and-Lessons).
