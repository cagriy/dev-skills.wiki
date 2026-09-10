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

All skills run on your current session model and effort; nothing is pinned to a specific model.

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

Each skill offers to chain into the next when it finishes, so after step 1 you can mostly just say yes. Each step can also be run standalone with an explicit version, e.g. `/dev:feature-design v3`.

One thing to expect in step 2: if the feature has a user-visible surface whose look isn't settled yet, the design skill mocks it up before writing the design and asks what you think. A brand-new surface gets one overall view; a change to an existing surface gets a few named alternatives to choose between. You iterate until you're happy, and the direction you pick goes into the design. It skips this when there's nothing visual to decide: no user-visible surface, a mechanical change like one more field on a form, or you already supplied a screenshot, a design link or a precise enough description (in which case your own artefact is what the design cites).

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
      mockup-v<N>-<name>.html                 ← one per mockup / named alternative
    briefs/                                   ← only when the feature spans more than one repo
      brief-v<N>-<project-slug>.md            ← one per other project, to hand across yourself
```

Open `feature-v<N>-tracker.html` in a browser for a live view of the feature: a summary panel per stage and a 4-step progress bar that each skill updates as it completes. Mockup pages are published as artifacts during the design step, so you review them by clicking a link in the conversation; they also open straight from the filesystem (they're self-contained and need no server), and the accepted one is linked from the tracker's *Design* panel by both artifact URL and relative path.

Bug reports (see [Bug Workflow](Bug-Workflow)) live under `bugs/` in the target repo. The per-skill lessons logs and eval logs live under `~/.claude/` (see [Evals and Lessons](Evals-and-Lessons)); that location is fixed even if you run Claude Code with a different profile via `CLAUDE_CONFIG_DIR`.

## Let the skills improve themselves

The feature skills and `/dev:bug-fix` append one improvement observation (or "none this run") to a per-skill log each time they run. Occasionally, around every 15–20 features, run:

```
/dev:lessons-learn <skill-name>
```

It consolidates the log for that skill, presents the filtered, high-signal improvements for your approval, applies the ones you pick to the skill itself, and archives the log. See [Evals and Lessons](Evals-and-Lessons) for the full loop.
