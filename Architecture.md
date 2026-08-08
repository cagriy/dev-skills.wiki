# Architecture

**[Interactive architecture diagram](https://cagriy.github.io/dev-skills/diagram/)**: every skill, step, gate, loop-back, and hook in one navigable page. Regenerated with `/dev:diagram-update` after skills change.

## The skill chain

```
(model-only, fires on feature-shaped prompts)
             feature-dispatch
                    │
         ┌──────────┴───────────┐
         ▼ (vague / high-level) ▼ (clear-but-undesigned)
/dev:feature-storm  →  /dev:feature-design  →  /dev:feature-plan  →  /dev:feature-implement
         │                      │                      │                        │
         │                      ├─ feature-mockup      │                        │
         │                      │  (Step 5, only when there's a UI decision left)
         │                      │                      │                        ├──→ offers /dev:evals-code-run
         ├──────────────────────┴──────────────────────┴────────────────────────┤    + /dev:evals-e2e-run
         │     each one resolves its feature folder & writes                    │
         │     to features/feature-v<N>-<desc>/ + tracker.html                  │
         │                                                                      │
         └─────── each one's final step captures one lesson ────────────────────┘
                                            │
                         ~/.claude/dev-skills/lessons/<slug>.md
                                            ↑
                       /dev:lessons-learn <slug> (periodic)
```

Each feature-* skill starts by delegating to `feature-resolve` (folder, version, stage file, tracker) and ends by delegating to `lessons-capture` (one improvement observation per run). `feature-design` has one more delegation in the middle: `feature-mockup`, fired between its clarification loop and writing the design whenever the feature has a user-visible surface whose look isn't already settled. The ordering is load-bearing in both directions: the clarification loop runs first but is carved out from closing appearance, so visual decisions arrive at the mockup rather than being spent as prose in the loop. The bug workflow (`bug-submit`, `bug-fix`) sits outside the chain and delegates its tracker rendering to `bug-tracker-render`.

"Delegating" here means *loading*, not handing off to a separate agent. The internal helpers run **inline, inside the calling skill's own turn**: the `Skill` tool injects their instructions into the caller's context, so the same model carries on with the caller's remaining steps once the helper's output block is out. Nothing waits on the other side and nothing returns. That applies to `feature-resolve`, `feature-mockup`, `lessons-capture` and `bug-tracker-render` alike. The only genuine delegation in the plugin is where a skill launches a subagent with the `Agent` tool, namely `feature-plan`'s planning core, `feature-implement`'s stage units, and the eval subagents. This distinction matters in practice: a helper that ends its instructions with a bare "stop" reads to the model as *end the turn*, which strands the run mid-chain, so each helper's success path explicitly says to continue into the caller's next step.

## Single sources of truth

Three pieces of logic are deliberately extracted into internal skills so the callers can't drift:

- **Pathing and versioning** live in `feature-resolve` alone. The feature skills never scan `features/`, never increment versions, and never build stage file paths themselves; they use the resolver's returned paths verbatim. It asks you to choose only when the answer is genuinely ambiguous: a feature whose folder already holds a *later* stage's file is recognised as having **skipped** that stage rather than being mid-way through it, so starting a brainstorm after a feature that began at `/dev:feature-design` allocates the next version without a prompt. The two read-only skills that merely *observe* the feature folders — `feature-list` and `evals-e2e-run` — are the deliberate exception: they glob `features/` by hand, because the resolver creates folders and seeds trackers as a side effect, and observing must not mutate.
- **The reflection protocol** lives in `lessons-capture` alone. It appends to the per-skill log and never edits any `SKILL.md`.
- **Bug-tracker rendering** lives in `bug-tracker-render` alone. It re-derives everything from the filesystem on every call and holds no state.

## Per-feature output structure

In the **target project's** working directory:

```
features/
  feature-v<N>-<description>/
    feature-storm-v<N>-<description>.md       ← optional
    feature-design-v<N>-<description>.md
    feature-plan-v<N>-<description>.md
    feature-v<N>-tracker.html                 ← live progress page
    mockups/                                  ← optional; written only by feature-mockup
      mockup-v<N>-<name>.html                 ← one per mockup / named alternative
```

The `mockups/` folder appears only when `/dev:feature-design` fired `feature-mockup` for this feature. Its pages are self-contained, offline and non-functional: reference artefacts, never wired into the application. Rejected alternatives are kept deliberately, as the record of what was considered, and the accepted one is marked `Accepted <date>` in its own banner and linked from both the design's §5 and the tracker's *Design* panel.

The tracker is a single self-contained HTML page seeded from the plugin's template when the folder is created. Each skill substitutes its own tokens and flips its own step in the 4-step progress bar (`storm` → `design` → `plan` → `implement`); no skill ever touches another skill's section. The same template doubles as the bug tracker's Issues view.

That progress bar is machine-readable as well as visual: the `data-stage` / `data-state` attributes and each panel's `Updated …` timestamp chip are what `/dev:feature-list` reads to report every feature's status and last activity, so renaming either changes a cross-skill contract, not just the page.

## Hooks

The plugin registers one hook script, `hooks/remote-check.sh`, on **SessionStart** and **UserPromptSubmit**. It fetches (throttled to once per 2 hours on prompts) and, if your branch is behind its upstream, prints a terminal warning and has Claude offer a `git pull --ff-only` on its next reply. It never pulls, never prompts, and never blocks; it's a no-op outside a git repo, without an upstream, or offline.

This is the only executable code in the plugin; everything else is markdown skill definitions and HTML templates.

## Repository layout

```
.claude-plugin/plugin.json       plugin manifest
.claude-plugin/marketplace.json  marketplace catalog (lets users add this repo via /plugin marketplace add)
skills/<slug>/SKILL.md           the product, one directory per skill
templates/feature-tracker.html   HTML template the feature skills and bug-tracker-render substitute into
templates/workflow-diagram.html  HTML template /dev:diagram-update renders the architecture diagram from
diagram/index.html               the generated interactive architecture diagram
hooks/hooks.json                 hook registration (SessionStart + UserPromptSubmit)
hooks/remote-check.sh            the remote-readiness warning script, the only executable code here
tests/                           static cross-file consistency checks + optional LLM judge tests
```
