# Skills Reference

All user-facing slash commands are namespaced `/dev:` (the plugin manifest name is `dev`).

## The feature chain

### `/dev:feature-storm` *(optional, first step)*

High-level product / requirements brainstorm. Establishes goals, scope, users, technical constraints, and open questions before any technical design starts.

- **Use when:** you want to think through a feature at the product layer before committing to a design.
- **Outputs:** `feature-storm-v<N>-<desc>.md` and updates to the tracker's *Brainstorming* section.
- **Chains into:** `/dev:feature-design`.
- **It brainstorms, it doesn't just interview you.** The discussion step has two halves: it generates ideas your brief didn't contain — the adjacent capability you'll want next, a materially different product approach, a smaller cut that delivers most of the value, the bigger feature this one is a special case of, an unconsidered user or scenario, something worth deliberately *not* building — and offers them alongside its clarifying questions, with a recommendation marked. Ideas are offered, never assumed in: what you adopt shapes the goals and scope sections, an approach you decline is recorded as an alternative considered, and a capability you decline is named in out-of-scope. Nothing considered is dropped without a trace.
- **Then it pushes further than that.** Once you've answered the grounded round, a second round follows with 4–5 deliberately bold ideas — inverting an assumption your brief rests on, making the feature unnecessary altogether, aiming it at a different consumer (an agent, a scheduled job, a downstream system), borrowing a mechanism that's routine in another domain, ten-times ambition, breaking a project convention on purpose to test whether it's load-bearing, or value that only compounds after months of use. It repeats nothing from the first round, and it's introduced as what it is: ambitious ideas, most of which you're expected to decline. It runs even when nothing from the first round survived — that's the strongest reason to reframe. Bold ideas you wave off without engaging aren't recorded, so the alternatives section stays about what you actually weighed.
- **It won't move on until the scope is fully settled.** Every capability discussed ends up either in this version or explicitly deferred by name — "probably", "maybe later" and "depending" are treated as open questions, not answers. The only uncertainty allowed through to the design is design-level (*how* something gets built), which is recorded as an open question for `/dev:feature-design`. If the same item is still unsettled after three rounds you'll be asked outright whether it's in or out for this version.

### `/dev:feature-design`

Produces the technical design for a feature. Runs a mandatory clarification loop until all open decisions are closed, then a self-review pass for functional / security / efficiency gaps.

- **Use when:** you have a clear product picture and need to lock in the technical approach.
- **Outputs:** `feature-design-v<N>-<desc>.md` and updates to the tracker's *Design* section.
- **Picks up a brainstorm even in a fresh session.** Run it with no arguments after a `/clear`, or in a new session, and it continues from the most recent brainstorm still waiting for its design — the pickup is stated in chat so you can redirect in one word. It also stops asking you to confirm a folder title you already gave it, whether as a quoted phrase, a `title=` slot, a standalone title line above your requirements, or the scope you just approved in a dispatch question.
- **It interviews you until the design is fully determined.** Expect several rounds, not one quick set of questions — anything with a data model, an integration, a user flow or a migration will take a few. It works through a fixed coverage list (scope, acceptance criteria, the observable behaviour of each requirement, approach choices, constraints, data and state, interfaces and integration points, failure behaviour, scale and concurrency, permissions and trust boundaries, operability), and stops only when a readiness test passes: it could draft the design end-to-end with no guesses and no "TBD"/"either … or"/"decide during implementation" language, every open question from the brainstorm is closed, two engineers building from it would produce the same behaviour, and the last round surfaced nothing new. A question count is never the exit condition.
- **It won't quietly guess on your behalf.** Choices that are yours — product behaviour, anything you'd notice, anything trading cost against value, anything irreversible, any genuine toss-up — come to you as questions. Mechanical detail that follows from the codebase or plain best practice is decided for you and written into the design *with its rationale*, so it's a recorded decision rather than a hidden assumption. Questions are bundled up to four at a time, so the extra depth costs rounds rather than round-trips.
- **Mocks up the UI first, when there is one to decide.** Between the clarification loop and writing the design, it delegates to `feature-mockup` so you see the surface before it is specified in prose. The decision to do that is a rule with four named exits, not a judgement call: it fires only when the feature has a user-visible surface *and* that surface's look isn't already settled, and skips when there's **no user-visible surface**, when the **appearance is already settled** (you supplied a screenshot, image, wireframe, design-tool link, an existing page to copy, a spec precise enough to implement, or an accepted mockup already exists for that surface), when the change is a **mechanical delta** (one more field, column, row, or label; a value swap you specified exactly), or when **you declined**. Whichever exit applies is stated in chat and recorded in the design's §5, so a missing mockup is always a visible decision. A *partially* supplied reference is a fire rather than a skip: it's passed through for the mockup to extend.
- **A UI-heavy feature always reaches the mockup.** The clarification loop deliberately does *not* close appearance — placement, hierarchy, density, which components carry the surface, type and colour treatment are left for the mockup to settle with a rendered page, including visual questions inherited from the brainstorm's open-questions section. It asks only the visual questions that *bound* the mockup: which platform or breakpoint, a new surface or a modification to an existing one, whether you already have a reference to follow. On top of that, a fire trip-wire is checked before any exit — if the loop touched appearance at all, or the brainstorm left a visual question open, the mockup runs and none of the four exits apply. "Appearance already settled" means something *you* supplied up front; an option you picked in a clarifying question is a direction to render, not a settled surface. Without these two guards the rule inverted: the more visual unknowns a feature had, the more of them the clarification loop absorbed, and the more likely the mockup was to be skipped.
- **Writes a design brief for every other repo the feature touches.** A feature that spans a frontend and a backend, an app and an API, or a service and a shared library can't be built from one design. When the clarification loop establishes that another project is involved, the design step also writes `briefs/brief-v<N>-<project>.md` in the feature folder: that project's own numbered requirements, the full contract between the two sides (endpoints, payload shapes and field types, error codes, auth, versioning), what this side does, constraints, failure behaviour, acceptance criteria, and the questions left for that project to decide. It's written for someone with no access to this repo or this conversation, because that's who reads it — you open a session in the other project and run `/dev:feature-design` with the brief as the requirements. Briefs are always written **here**, never into the other repo; carrying them across is your step, not the skill's.
- **Says when the two sides need one plan, on both sides.** If the projects have to be built step by step against each other rather than independently once the contract is agreed, the design's rollout section and every brief both state that a single implementation plan spanning both projects is required — neither `/dev:feature-plan` run can sequence the other repo's stages, so the coordination only exists if it's written down in both places.
- **Refuses to finish** while any open question remains in §8, including UI questions the mockup left open, which go back through the clarification loop.
- **Chains into:** `/dev:feature-plan`.

### `/dev:feature-plan`

Maps the design 1:1 to a staged, **test-first** implementation plan. Each stage names the files it will touch, the test(s) to write first, the implementation steps, and a definition of done. The planning core runs inside a single subagent that asks no questions: planning-level gaps are decided autonomously and recorded in the plan's *Planning decisions taken* section, while design-level gaps halt the run and point you back at `/dev:feature-design`. The plan closes with an *Execution schedule*: batches of stages in execution order, each serial or parallel, decided by a seven-test independence rule (disjoint files, no symbol or string-keyed dependency, no shared registration point, same base state, category exclusions, security ordering, no shared test resource) with any doubt resolving to serial. The schedule groups the stages already cut — it never splits, merges or invents one to gain parallelism — and `/dev:feature-implement` follows it.

- **Use when:** the design is locked and you want a concrete, executable roadmap.
- **Outputs:** `feature-plan-v<N>-<desc>.md` (including its *Execution schedule*) and updates to the tracker's *Plan* section.
- **Refuses to run** without a design file, or if the design has unresolved §8 questions.
- **It checks the design against the code before staging it.** Grounding verifies the design's *claims*, not just that the things it cites exist: names it says it will add are checked for an existing definition of the same name, payload and config shapes are diffed against the real producer and consumer (transport included), mechanisms it says already exist — a guard test, a CI gate, an event path — are located on disk before a requirement is mapped to them, and any test location it names is confirmed able to run and reach the code under test. Where the design turns out to be factually wrong about existing code, that is corrected in the design in place and logged as a planning decision — it is not treated as a deviation, so a one-line fact fix never blocks the chain.
- **Chains into:** `/dev:feature-implement`.

### `/dev:feature-implement`

Executes the plan stage-by-stage on the **current branch**. Never creates branches, never pushes; one commit per green stage. After each stage: coverage check → self-review (bloat / duplication / functional issues / inefficiency / security) → run tests → commit. Resumes from the last committed stage on re-runs.

- **Use when:** the plan is approved and you want to actually build the feature.
- **Outputs:** code, tests, and one commit per stage on the current branch; updates to the tracker's *Implementation* section.
- **Tooling autodetect:** picks up `TEST` / `LINT` / `FORMAT_CHECK` / `TYPE_CHECK` / `BUILD` commands from project manifests + CI config; reuses those slot names throughout.
- **Baseline gate:** establishes a test/lint baseline before building; if the test suite is already red it halts and asks whether to investigate, file a bug via `/dev:bug-submit`, or stop; it never builds on a red suite.
- **Execution strategy:** resolved by rule, not by a question, and partitioned by the plan's *Execution schedule*. Serial batches run as consecutive three-stage subagent units by default; it runs directly in the main conversation when you ask it to, when two or fewer stages remain, or when almost nothing is delegatable. A batch the plan marks **parallel** builds concurrently — one subagent per stage, up to four at a time, each in a throwaway detached git worktree the skill creates and removes (no branch is ever created) — and lands on the current branch by cherry-pick in stage order, still one commit per stage, with the test suite run after each landing. Before the first parallel batch a probe provisions one worktree and runs the suite there and in the main tree at the same moment; if either deviates from the baseline the run falls back to serial. A cherry-pick conflict re-runs that stage serially at once; a combined red after landing is fixed with one small reconciliation commit or stops the run. Parallel subagents never edit the plan or any shared artefact — their deviation notes are written by the main conversation after the batch lands. The chosen strategy is announced in one line with the stage count and the batch shape, so you can redirect it in your next message. A unit that hits a stop condition or fails the main agent's own verification shrinks the next unit to a single stage, and a batch that needed a reconciliation or stop demotes the next parallel batch to serial — a deviation recorded and landed green deliberately does not. Before partitioning, the pre-scan probes whether an allegedly manual check has a programmatic route (headless browser, offscreen render, driving the built artefact) and keeps such stages delegated; stages that genuinely need this conversation (main-conversation-only tools, network provisioning) are pulled back into the main conversation at their position in the order, without forcing the whole run to be direct, while checks only a human can perform stay delegated and are collected into a pending-verification list the final summary renders as a hand-off checklist. Stages gated on an unmet external prerequisite are excluded from the count and announced as blocked up front. If you **reject** a subagent launch, that is taken as a strategy override — the rest of the run continues directly in the conversation, and you are not asked again. A unit that is interrupted or crashes is reconciled from the repo rather than re-run: already-committed stages are never redone, a complete-but-uncommitted stage is verified and committed, and a half-finished stage sitting on a failing test is handed forward intact rather than discarded or committed unverified.
- **Live verification is handed back to you when it isn't safe to automate.** Before booting any long-running project process to satisfy a manual check, the skill reads how that process resolves its data/config directory and what it connects to on startup; if it can reach real third-party services or your own accounts, it asks you to run it rather than starting it itself. Environment preconditions named by live-verified stages (an app open, a session unlocked, a device attached) are gathered up front and requested once, before the stage loop, instead of interrupting you at each stage.
- **Closes by offering the eval suite:** on consent, runs `evals-code-run` and `evals-e2e-run` in two parallel read-only subagents and relays their scores.
- **Step 0 confirmation is non-negotiable** because this skill writes code and creates commits.

## Reporting

### `/dev:feature-list [all]` *(standalone, read-only)*

Lists the features tracked under `features/` in the current repo and how far each one travelled through the chain, as a single table in **reverse date order** (newest activity first).

- **Accepts:** one optional argument whose **only legal value is `all`**. With no argument it lists the *open* features — those whose implementation is not complete. With `all` it lists every feature, finished ones included. Anything else stops the skill with a one-line usage error rather than guessing.
- **Columns:** feature (`v<N> — <description>`), one per chain stage (storm / design / plan / implement), last activity, and the next slash command to run — including `(resume at Stage <M+1>)` for a part-implemented feature.
- **Where the status comes from:** each feature's tracker (`data-stage` / `data-state`), corroborated by the stage `.md` files on disk; a disagreement between the two is shown rather than hidden. Since `/dev:feature-implement` writes no stage file, an implementation *in progress* is detected from its `(plan v<N>): Stage <M>` commits on the current branch.
- **Where the dates come from:** the tracker panels' `Updated <YYYY-MM-DD HH:MM UTC>` chips, falling back to the last commit touching the folder, then file modification time.
- **Writes nothing.** No folders, no trackers, no commits — it deliberately does not go through `feature-resolve`, which would create folders and seed trackers as a side effect. For the same reason it has no confirmation gate: there is nothing to confirm.

## The bug workflow

Covered in depth on the [Bug Workflow](Bug-Workflow) page.

### `/dev:bug-submit` *(standalone, not part of the feature chain)*

Files a bug report as a local folder under `bugs/` in the current repo, with a triage section grounded in a quick read of the relevant code paths.

- **Accepts:** a bug description in `$ARGUMENTS` (or asked for if missing) and image attachments (paths in args, or screenshots already pasted into the conversation).
- **Outputs:** a `bugs/bug-N-<description>/` folder containing the report and any attached images, plus a regenerated `bugs/bugs-tracker.html`. Nothing is sent to GitHub or pushed.

### `/dev:bug-fix [bug number]` *(standalone, not part of the feature chain)*

Diagnoses, fixes (test-first), and closes one open bug tracked under `bugs/`.

- **Accepts:** an optional bug number in `$ARGUMENTS`. With none, it takes the lowest-numbered open bug; if there are no open bugs it stops and hands you over to `/dev:bug-submit`.
- **Outputs:** the code fix + regression test, a `## Resolution` section appended to the bug's report, the bug folder moved to `bugs/archive/`, a regenerated tracker, and **one commit on the current branch** (never pushed).

## The eval suite

Covered in depth on the [Evals and Lessons](Evals-and-Lessons) page.

### `/dev:evals-code-run [base-ref]` *(standalone, read-only)*

Scores everything committed on the current branch but **not yet pushed** across four dimensions (**duplication**, checked against the rest of the repo rather than just the diff; **bloat**; **inefficiency**; and **security**) via four parallel read-only subagents.

- **Accepts:** an optional base ref in `$ARGUMENTS` for when the branch has no upstream; otherwise diffs `@{u}...HEAD`.
- **Scoring:** each dimension is the percentage of added lines affected (0–100, **higher is worse**), plus a ≤100-word recommendation for improving `feature-implement` when issues are found.
- **Outputs:** four JSON entries per run appended to `~/.claude/evals/code.json`. Never modifies the repo, never commits, never pushes.

### `/dev:evals-e2e-run [base-ref]` *(standalone, read-only)*

Scores a **chain-implemented feature end-to-end**: artefact quality (storm / design / plan, rubric-based) and stage-to-stage consistency (storm→design, design→plan, and implementation vs each artefact). Up to eight evals run as parallel subagents, each included only when its inputs exist.

- **Accepts:** an optional base ref in `$ARGUMENTS`; otherwise resolves the feature from the unpushed commit range.
- **Scoring:** every score is 0–100, **higher is better** (opposite polarity to `evals-code-run`); scores below 80 carry a ≤100-word recommendation targeting the responsible feature skill.
- **Outputs:** one JSON entry per eval appended to `~/.claude/evals/design.json`. Never modifies the repo, never commits, never pushes.

## Maintenance skills

### `/dev:lessons-learn <skill-name>` *(user-only)*

Consolidates the lessons log accumulated by a given skill, presents filtered improvements via a picker, edits the target `SKILL.md`, then archives the active log as a UTC-stamped snapshot.

- **Use when:** the log for a skill has built up (typically after 15–20 runs) and you want to apply the high-signal improvements.
- **Filters out:** language- or framework-specific suggestions, since the skills are deliberately language-agnostic.
- **Never auto-commits**; leaves the edits for you to review and commit.

### `/dev:skill-customize <skill-name> [show | your instruction]`

Records a house rule for one of this plugin's own skills, so a preference you'd otherwise have to repeat every run sticks. Each skill gets one file, `<skill-name>.extras`, in the plugin's data directory; the skill reads it at the start of its next run and applies it on top of its own defaults.

- **Use when:** you keep telling the same skill the same thing. *"Always draw three mockup alternatives, even for a new surface."* *"Never publish artifacts — local files only."*
- **The argument is a skill slug**, and the only accepted values are the directories under the plugin's `skills/` folder. A near-miss gets a "did you mean…" prompt; an unknown name gets the list of what is accepted. Nothing is ever corrected silently — the customisation would land on the wrong skill and stay invisible until that skill started behaving oddly.
- **If you already said what you want**, in the command or in the message that triggered it, it's used as-is. Otherwise you get three concrete candidates drawn from that skill's own decision points, plus free text.
- **Customisations refine a skill; they never override one.** An instruction that collides with the skill's non-negotiable constraints, relaxes a safety rule (writing outside its output folder, putting real data in an artefact, committing or pushing where it says it never does), or disables a load-bearing step is refused when you make it — with the constraint named, and the rest of your instructions still written.
- **`show`** (or asking to see it) prints the file **verbatim**: exactly what's on disk, never summarised, reordered or reworded.
- A repeat of something already recorded changes nothing; a refinement replaces that line in place; a contradiction asks once which one wins, so the skill is never left with two rules that disagree.
- **Writes one file, outside your project.** Never a `SKILL.md`, never a project file, never a commit or push. Changing a skill's *text* is `/dev:lessons-learn`'s job — this changes its *behaviour*, and leaves the skill as shipped.
- **Not every skill reads its file yet.** Five do: `feature-storm`, `feature-design`, `feature-plan`, `feature-implement` and `feature-mockup`. For the two that delegate their work to subagents (`feature-plan`, `feature-implement`) your customisations are passed down to every subagent, so they apply to the code actually being written, not just to the wrapper. `/dev:skill-customize` tells you which case a skill is in, so a recorded-but-not-yet-active rule is never mistaken for a live one.

### `/dev:diagram-update` *(runs only inside the dev-skills repo)*

Regenerates `diagram/index.html`, the [interactive architecture diagram](https://cagriy.github.io/dev-skills/diagram/), from whatever is on disk: every skill, hook, and template is re-read in full and the page is rebuilt wholesale from `templates/workflow-diagram.html`.

- **Refuses to run** outside the dev-skills plugin repo itself.
- **Writes only** `diagram/index.html`; never commits or pushes.

### `/push [message]` *(user-only)*

Commits all outstanding changes with a generated (or provided) commit message in the repo's existing style, and pushes to the remote. Adds obvious non-repo files to `.gitignore` first; the repo must be clean after the push.

### `/release [major|minor|patch]` *(user-only)*

Releases the current project: detects the language (Python, Swift, or generic manifest), bumps the semantic version in the right source(s), updates `CHANGELOG.md` (Keep a Changelog format), then commits, tags, and pushes. Defaults to `patch`.

## Internal skills (not user-invocable)

You don't call these directly; the user-facing skills (or the model) delegate to them.

- **`feature-dispatch`**: model-only prompt router. Fires when your message looks like non-trivial feature work (roughly ≥75 lines of code) and asks once whether to route into `/dev:feature-storm` (vague / high-level) or `/dev:feature-design` (clear but undesigned), or continue without dispatch. Stays silent for small changes, bug reports, or when you already picked an entry skill.
- **`feature-resolve`**: single source of pathing. Computes the right `features/feature-v<N>-<desc>/` folder, creates it on first use, seeds the tracker from the plugin template, and emits the resolved paths for the calling skill's later steps. It runs inline in the caller's turn rather than as a subagent, so a successful resolution never ends the turn: the run continues straight into the caller's next step.
- **`feature-mockup`**: the visual step of `/dev:feature-design` (its Step 5). Grounds in the project's existing design language (UI layer, design tokens / theme, prior mockups in sibling feature folders), then writes self-contained, offline, non-functional HTML pages under `features/feature-v<N>-<desc>/mockups/` and publishes each one as a **Claude Artifact**, so you review a hosted page by link rather than hunting for a file (the file stays the source of record; a session without artifacts falls back to presenting it). A **brand-new surface** gets one overall view (`mockup-v<N>-overview.html`: screens, states, and how it slots into the existing navigation) presented for your opinion; a **modification to an existing surface** (a new section or element, adjusted fonts or colours) gets 2 to 4 uniquely named alternatives, one file each, each rendering the surface as it is today plus the proposed change and each differing on a real axis. It iterates with you until you accept one: revisions overwrite the same file and republish to the same URL, so your existing link stays live; genuinely new directions get new names and their own links, and three non-converging rounds force an explicit settle / hand-back / drop choice. Every rejected alternative is kept as the record of what was considered, and the accepted direction comes back as concrete UI decisions for the design to build on. Any visual reference you supplied outranks the project's own conventions and bounds the alternatives offered; it never draws over a decision you already made. Writes nothing outside that `mockups/` folder, never application code, and never wires a mockup into the project. It is also the first skill to honour customisations: anything you recorded with `/dev:skill-customize feature-mockup` is loaded before it starts and applied on top of its defaults — though never over its own non-negotiable constraints, and silently when there's nothing recorded.
- **`bug-tracker-render`**: single source of bug-tracker rendering. Called by `bug-submit` and `bug-fix` whenever the set of bugs on disk changes; regenerates `bugs/bugs-tracker.html` wholesale from the shared template plus the current `bugs/` / `bugs/archive/` state.
- **`lessons-capture`**: single source of the reflection protocol. Called as the final step of the four feature skills and `bug-fix`; appends one improvement entry (or "none this run") to `~/.claude/dev-skills/lessons/<slug>.md`.
- **`set-herdr-label`**: labels the [herdr](https://github.com/cagriy/herdr) agent pane the session is running in, so a workspace of parallel agents can be told apart at a glance. No skill calls it by default — Claude invokes it directly when a pane is worth labelling, and if you want every chain run labelled automatically you record that once per skill with `/dev:skill-customize`: an extras bullet sets the pane to the skill's own name (`feature-storm`, `feature-design`, `feature-plan`, `feature-implement`) when the run starts, and clears it again when the run ends or halts — so the sidebar shows which stage of the chain each pane is working through, and shows nothing once the run is over. It takes the desired label as its only argument and renames the current pane; an empty argument clears the label instead. Free-form text is fine: herdr only accepts names matching `^[a-z][a-z0-9_-]{0,31}$`, so `Fix login bug` is normalised to `fix-login-bug` before the call. **Outside a herdr terminal it does nothing at all, silently** — it runs only when `HERDR_ENV=1`, targets the pane named by `HERDR_PANE_ID` and no other, and reports nothing back in chat on either success or a skip, since the label is already visible in your own sidebar. It writes no files and changes nothing about the workspace but that one label, which you can always override yourself.
- **`usage-report`**: reports what a chain run cost. Each of the four feature skills calls it twice — once at the start of a run to open the usage window, and once at the end to close it. Closing it prints a **Run usage** table in chat — two halves side by side, time / requests / throughput beside the full token breakdown, each split across main agent / subagents / total, appends one line to `<config-dir>/dev-skills/usage/runs.jsonl`, and fills that stage's panel in the feature tracker with the same figures plus a headline chip. Subagent cost is counted separately and totalled, so `/dev:feature-plan` (whose planning core is a subagent) and `/dev:feature-implement` (whose stages are) show where the work actually went. The figures come from Claude Code's own session transcripts — nothing new is instrumented, and no conversation content is ever read into the log or the table, only numbers and timestamps. **Reporting can never break your run:** every failure path prints at most one `usage report skipped — …` line and carries on, so a missing transcript, an absent `python3`, or a cleared session costs you the report and nothing else. A run that halts early still reports, marked `halted`, so stopped runs don't silently vanish from the log.
