# Architecture

**[Interactive architecture diagram](https://cagriy.github.io/dev-skills/diagram/)** — every skill, step, gate, loop-back, and hook in one navigable page. Regenerated with `/dev:diagram-update` after skills change.

## The skill chain

```
(model-only, fires on feature-shaped prompts)
             feature-dispatch
                    │
         ┌──────────┴───────────┐
         ▼ (vague / high-level) ▼ (clear-but-undesigned)
/dev:feature-storm  →  /dev:feature-design  →  /dev:feature-plan  →  /dev:feature-implement
         │                      │                      │                        │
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

Each feature-* skill starts by delegating to `feature-resolve` (folder, version, stage file, tracker) and ends by delegating to `lessons-capture` (one improvement observation per run). The bug workflow (`bug-submit`, `bug-fix`) sits outside the chain and delegates its tracker rendering to `bug-tracker-render`.

## Single sources of truth

Three pieces of logic are deliberately extracted into internal skills so the callers can't drift:

- **Pathing and versioning** live in `feature-resolve` alone. The feature skills never scan `features/`, never increment versions, and never build stage file paths themselves — they use the resolver's returned paths verbatim.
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
```

The tracker is a single self-contained HTML page seeded from the plugin's template when the folder is created. Each skill substitutes its own tokens and flips its own step in the 4-step progress bar (`storm` → `design` → `plan` → `implement`); no skill ever touches another skill's section. The same template doubles as the bug tracker's Issues view.

## Hooks

The plugin registers one hook script, `hooks/remote-check.sh`, on **SessionStart** and **UserPromptSubmit**. It fetches (throttled to once per 2 hours on prompts) and, if your branch is behind its upstream, prints a terminal warning and has Claude offer a `git pull --ff-only` on its next reply. It never pulls, never prompts, and never blocks; it's a no-op outside a git repo, without an upstream, or offline.

This is the only executable code in the plugin — everything else is markdown skill definitions and HTML templates.

## Repository layout

```
.claude-plugin/plugin.json       plugin manifest
.claude-plugin/marketplace.json  marketplace catalog (lets users add this repo via /plugin marketplace add)
skills/<slug>/SKILL.md           the product — one directory per skill
templates/feature-tracker.html   HTML template the feature skills and bug-tracker-render substitute into
templates/workflow-diagram.html  HTML template /dev:diagram-update renders the architecture diagram from
diagram/index.html               the generated interactive architecture diagram
hooks/hooks.json                 hook registration (SessionStart + UserPromptSubmit)
hooks/remote-check.sh            the remote-readiness warning script — the only executable code here
tests/                           static cross-file consistency checks + optional LLM judge tests
```
