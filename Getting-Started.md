# Getting Started

## Install

dev-skills is a Claude Code plugin, installed via the plugin system. Inside Claude Code:

```
/plugin marketplace add cagriy/ai-tools
/plugin install dev-skills@ai-tools
```

The first command adds the [`ai-tools` marketplace](https://github.com/cagriy/ai-tools); the second installs the `dev-skills` plugin from it. The plugin's manifest name is `dev`, so its slash commands are namespaced `/dev:` (e.g. `/dev:feature-design`).

Alternatively, run `/plugin` interactively and pick `dev-skills` from the list.

To update later, re-run `/plugin install dev-skills@ai-tools`. To remove, use `/plugin uninstall dev-skills`.

All skills run on your current session model and effort; nothing is pinned to a specific model. To run each chain stage on a model of your choosing, and have one stage start the next in a cleared conversation, declare it yourself: see [Choose a model per stage](#choose-a-model-per-stage-optional).

## Build your first feature

Pick your entry point by how well-formed the requirement is:

- **`/dev:feature-storm`**: the idea is still vague or high-level and needs shaping at the product layer first (goals, scope, users, success criteria, rough technical direction).
- **`/dev:feature-design`**: you know what you want; the work just needs a proper technical design before code lands.

You don't have to remember this: describe the feature in a normal prompt and the plugin's dispatcher (`feature-dispatch`, model-invoked) spots non-trivial feature work and offers to route you to the right entry point before any code is written.

A typical session:

```text
# 0. (or just describe the feature, and feature-dispatch offers to route you)

# 1. Brainstorm (optional)
/dev:feature-storm Add reminders to the todo app

# 2. Lock the design
/dev:feature-design

# 3. Stage it as a TDD plan
/dev:feature-plan

# 4. Build it, stage by stage (independent stages concurrently)
/dev:feature-implement

# 5. Score the result (also offered automatically at the end of step 4)
/dev:evals-code-run
/dev:evals-e2e-run
```

Each skill offers to chain into the next when it finishes, so after step 1 you can mostly just say yes. Each step can also be run standalone with an explicit version, e.g. `/dev:feature-design v3`, and a leading `solo` (`/dev:feature-plan solo v3`) makes a stage stop when it's done instead of offering the next. Wherever the chain stops, it prints one table of tokens and cost for the whole feature so far.

One thing to expect in step 2: if the feature has a user-visible surface whose look isn't settled yet, the design skill mocks it up before writing the design and asks what you think. A brand-new surface gets one overall view; a change to an existing surface gets a few named alternatives to choose between. You iterate until you're happy, and the direction you pick goes into the design. It skips this when there's nothing visual to decide: no user-visible surface, a mechanical change like one more field on a form, or you already supplied a screenshot, a design link or a precise enough description (in which case your own artefact is what the design cites).

## Choose a model per stage (optional)

Each stage can run on its own model and effort, and hand over to the next in a cleared conversation with nobody at the keyboard. This needs a relaunch tool from your harness: one tool the model can call that, once the turn ends, clears the conversation, switches model and effort, and runs a slash command. dev-skills names no harness; you declare the tool. With the `cc` plugin, which is specified to register `mcp__cc__relaunch`, the file looks like this:

```markdown
- Session control: relaunch with the tool `mcp__cc__relaunch`; a live call answers "cc: queued".
- feature-storm, feature-design: fable / xhigh — ask before switching.
- feature-plan, feature-implement: opus / xhigh — switch without asking.
- Handover: automatic.
```

Record it with `/dev:skill-customize session-control`. Then:

- `/dev:feature-plan` typed on another model restarts itself on Opus / xhigh in a cleared conversation without asking; `/dev:feature-storm` asks first.
- When a stage finishes, the next one starts by itself in a cleared conversation. Design runs on storm's session, because its profile only asks; plan and implement switch to theirs. A plan that deviates from its design, or a design that wrote briefs for other repos, stops and asks instead.
- `solo` still keeps one stage to itself.
- If the tool is missing, or doesn't answer with the declared prefix, the chain behaves as it does without the file, and says so in one line where a switch was wanted.

The file lives in the plugin's data directory under each Claude config directory, so a second profile needs its own copy. Outside auto mode, allow the tool once so an unattended handover isn't stopped by a permission prompt. Delete the file to switch it all off. The full grammar is on the [Conventions](Conventions#session-control) page.

## See what's in flight

```
/dev:feature-list        # open features only (implementation not complete)
/dev:feature-list all    # every feature, finished ones included
```

Prints one table in reverse date order: a column per chain stage, when the feature was last touched, and the next command to run for it — including where to resume a part-implemented feature. It reads the trackers and the stage files, and writes nothing.

## Where the artefacts go

The skills write into the **target project's** working directory:

```
features/
  feature-v<N>-<description>/
    feature-storm-v<N>-<description>.md       ← optional
    feature-design-v<N>-<description>.md
    feature-plan-v<N>-<description>.md
    feature-v<N>-tracker.html                 ← live progress page
    mockups/                                  ← only when the design step mocked up a UI
      mockup-v<N>-<name>.html                 ← one per page: overview, alternative, or side-by-side set
    briefs/                                   ← only when the feature spans more than one repo
      brief-v<N>-<project-slug>.md            ← one per other project, to hand across yourself
```

Open `feature-v<N>-tracker.html` in a browser for a live view of the feature: a summary panel per stage, a 4-step progress bar that each skill updates as it completes, and a **Usage** tab with the feature's tokens and cost so far. Mockup pages are published as artifacts during the design step, so you review them by clicking a link in the conversation and answer with the feedback bar at the bottom of each page; they also open straight from the filesystem (they're self-contained and need no server), and the accepted one is linked from the tracker's *Design* panel by both artifact URL and relative path.

The first feature with a user-visible surface also writes two files at the project root, kept current by `/dev:design-language-update` on every later UI feature:

```
DESIGN.md                                     ← the project's design language, in one marked region
design/
  specimen.html                               ← that language as a page, also published as an artifact
```

Write your own design rules in `DESIGN.md` outside the marked region: they are never edited, and they outrank what the code says. `/dev:feature-implement` commits both files with the feature. To capture an existing project's design language without starting a feature, run `/dev:design-language-update` on its own.

Bug reports (see [Bug Workflow](Bug-Workflow)) live under `bugs/` in the target repo. The per-skill lessons logs and eval logs live under `~/.claude/` (see [Evals and Lessons](Evals-and-Lessons)); that location is fixed even if you run Claude Code with a different profile via `CLAUDE_CONFIG_DIR`.

## Let the skills improve themselves

The feature skills and `/dev:bug-fix` append one improvement observation (or "none this run") to a per-skill log each time they run. Occasionally, around every 15–20 features, run:

```
/dev:lessons-learn <skill-name>
```

It consolidates the log for that skill, presents the filtered, high-signal improvements for your approval, applies the ones you pick to the skill itself, and archives the log. See [Evals and Lessons](Evals-and-Lessons) for the full loop.
