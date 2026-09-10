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

"Delegating" here means *loading*, not handing off to a separate agent. The internal helpers run **inline, inside the calling skill's own turn**: the `Skill` tool injects their instructions into the caller's context, so the same model carries on with the caller's remaining steps once the helper's output block is out. Nothing waits on the other side and nothing returns. That applies to `feature-resolve`, `feature-mockup`, `lessons-capture`, `bug-tracker-render` and `set-herdr-label` alike. The only genuine delegation in the plugin is where a skill launches a subagent with the `Agent` tool, namely `feature-plan`'s planning core, `feature-implement`'s stage units and parallel-batch stages, and the eval subagents. This distinction matters in practice: a helper that ends its instructions with a bare "stop" reads to the model as *end the turn*, which strands the run mid-chain, so each helper's success path explicitly says to continue into the caller's next step.

`set-herdr-label` is the odd one out: it carries no artefact, produces no output, and is wired into nothing by default. No skill in the plugin calls it — Claude invokes it directly when labelling a pane is worth it, and if you want chain runs labelled automatically you record that with `/dev:skill-customize`: an extras bullet per chain skill sets the label to the skill's own name when the customisations load in Step 1 (after the confirmation gate, so a declined run never strands a label), and clears it again at the end of the run and on every early exit. The clear's place in the final step differs deliberately per skill: `feature-storm`, `feature-design` and `feature-plan` clear *before* their chain offer, because on the chain-in branch they hand over through the `Skill` tool and never come back, while `feature-implement` clears at the very end, after the eval relay and the usage report, because control returns there on every branch and clearing earlier would blank the pane while the evals still run. The label belongs to the main agent throughout: an extras bullet tells the planning and stage subagents to ignore the herdr instructions if they find them in a brief.

## Customisations

`/dev:skill-customize <slug>` records a durable house rule for one skill in `${CLAUDE_PLUGIN_DATA}/<slug>.extras` — a plain markdown bullet list that skill reads at the start of its next run. It is the behaviour counterpart to `/dev:lessons-learn`: that one edits a skill's *text* after reviewing its lessons log, this one leaves the skill exactly as shipped and layers your preferences on top. Neither touches the other's files.

Two rules make it safe to leave lying around. First, **a customisation refines a skill and never overrides one**: an instruction that collides with the target's non-negotiable constraints, relaxes a safety rule, or disables a load-bearing step is refused when you make it, and ignored by the reader if the file was hand-edited afterwards. Second, **`${CLAUDE_PLUGIN_DATA}` is resolved, not read** — it is a plugin-config substitution token that Claude Code expands inside hook, MCP and LSP command strings, and it is *not* an exported environment variable, so a skill that simply read it from its shell would silently write to the wrong place. Every consumer carries the same four-rule resolution block, mirrored verbatim and checked by the test suite, because the writer and every reader have to agree on which file is the customisation.

Five skills read their extras file today: the four chain skills and `feature-mockup`. The chain skills load in **Step 1**, beside the usage window and deliberately *after* their Step 0 confirmation gate — a run you declined must not have applied a customisation first. `feature-mockup` loads as its **Step 0**, because it has no gate of its own (its caller already asked).

`/dev:feature-plan` and `/dev:feature-implement` hand their real work to subagents, so the main agent loads the file once and passes the bullets down in each subagent's brief, verbatim. A subagent never resolves the data directory itself — it starts with a fresh context and no reliable anchor to resolve from, and two agents resolving independently is how one stage unit — or one parallel sibling — ends up working to different rules than the next. The file belongs to the main agent for the whole run, exactly as the usage window does.

Loading is silent when there is nothing recorded, which is the common case.

## Single sources of truth

Four pieces of logic are deliberately extracted so the callers can't drift:

- **Pathing and versioning** live in `feature-resolve` alone. The feature skills never scan `features/`, never increment versions, and never build stage file paths themselves; they use the resolver's returned paths verbatim. It asks you to choose only when the answer is genuinely ambiguous: a feature whose folder already holds a *later* stage's file is recognised as having **skipped** that stage rather than being mid-way through it, so starting a brainstorm after a feature that began at `/dev:feature-design` allocates the next version without a prompt. The two read-only skills that merely *observe* the feature folders — `feature-list` and `evals-e2e-run` — are the deliberate exception: they glob `features/` by hand, because the resolver creates folders and seeds trackers as a side effect, and observing must not mutate.
- **The reflection protocol** lives in `lessons-capture` alone. It appends to the per-skill log and never edits any `SKILL.md`.
- **Bug-tracker rendering** lives in `bug-tracker-render` alone. It re-derives everything from the filesystem on every call and holds no state.
- **Transcript parsing and usage arithmetic** live in `scripts/usage_report.py` alone — the plugin's second piece of executable code, after the remote-check hook. The `usage-report` skill is a thin runner over it: it parses its argument string, locates the script, runs it and relays its output. Every figure, the transcript schema and the tracker write stay in the script, so a change to Claude Code's transcript format is a one-file fix rather than four skill edits, and the arithmetic is unit-tested by the repo's own pytest suite instead of being re-derived by a model each run.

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
    briefs/                                   ← optional; only when the feature spans repos
      brief-v<N>-<project-slug>.md            ← one per *other* project involved
```

The `mockups/` folder appears only when `/dev:feature-design` fired `feature-mockup` for this feature. Its pages are self-contained, offline and non-functional: reference artefacts, never wired into the application. Each is also **published as a Claude Artifact** — a private hosted page you review by clicking a link in the conversation — while the file in the feature folder stays the source of record, so the design's relative-path link still resolves in a clone with no network. Rejected alternatives are kept deliberately, as the record of what was considered, and the accepted one is marked `Accepted <date>` in its own banner and linked from both the design's §5 and the tracker's *Design* panel, by artifact URL and relative path both.

The `briefs/` folder appears only when the feature spans more than one project. `/dev:feature-design` writes one brief per *other* repo involved — a self-contained specification of what that project must build and the exact contract between the two sides — and writes it **here**, never into the repo it describes. You carry it across: open a session in the other project and run `/dev:feature-design` with the brief as the requirements. Where the two sides have to be built step by step against each other, both the design and every brief say so explicitly, because neither project's `/dev:feature-plan` run can sequence the other's stages.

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
templates/feature-tracker.html   HTML template with two consumers: usage-report fills the usage
                                 tokens, bug-tracker-render blanks all twenty feature-panel tokens
templates/workflow-diagram.html  HTML template /dev:diagram-update renders the architecture diagram from
diagram/index.html               the generated interactive architecture diagram
scripts/usage_report.py          transcript parsing + usage arithmetic behind the usage-report skill
hooks/hooks.json                 hook registration (SessionStart + UserPromptSubmit)
hooks/remote-check.sh            the remote-readiness warning script, the only executable code here
tests/                           static cross-file consistency checks + optional LLM judge tests
```

Two directories outside the repo hold per-user state: `<config-dir>/dev-skills/` (the lessons logs and the usage log) and `<config-dir>/plugins/data/dev-skills-<marketplace>/` (the `.extras` customisation files, one per skill).

```
```
