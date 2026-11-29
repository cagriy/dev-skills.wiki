# Evals and Lessons

The plugin measures its own output and improves its own skills over time, through two mechanisms:

- **Evals** score finished work (two read-only skills, JSON logs under `~/.claude/evals/`).
- **Lessons** capture improvement observations per skill and feed them back into the `SKILL.md` files (log under `~/.claude/dev-skills/lessons/`, applied via `/dev:lessons-learn`).

Both log locations are fixed: the skills always write to `~/.claude/` even if you run Claude Code with a different profile via `CLAUDE_CONFIG_DIR`.

## The eval suite

Both eval skills are offered automatically at the end of `/dev:feature-implement` (run in two parallel read-only subagents on consent), and both can be typed directly. Neither ever modifies the repo, commits, or pushes; their only write is the eval log.

### `/dev:evals-code-run`: code quality

Scores everything committed on the current branch but **not yet pushed** (`@{u}...HEAD`, or an explicit base ref passed as an argument when there's no upstream) across four dimensions, each via its own read-only subagent:

| Dimension | What it checks |
|---|---|
| duplication | duplicated logic, checked against the rest of the repo, not just the diff |
| bloat | code that doesn't need to exist for the requirement |
| inefficiency | needlessly slow or wasteful constructs |
| security | vulnerable patterns in the added code |

Each dimension yields `score = round(100 × affected added lines / total added lines)`, which is **0–100 with higher being worse**, plus a ≤100-word language-agnostic recommendation for improving the `feature-implement` skill when issues are found. Four JSON entries per run are appended to `~/.claude/evals/code.json`.

Uncommitted working-tree changes are deliberately out of scope: the expected flow is that `feature-implement` commits each stage before evals run.

### `/dev:evals-e2e-run`: pipeline consistency

Scores a **chain-implemented feature end-to-end**: how good each artefact is, and how faithfully each stage carried the previous one forward. Up to eight evals run as parallel subagents, each included only when its inputs exist:

| Eval | What it scores |
|---|---|
| `storm_quality`, `design_quality`, `plan_quality` | each artefact against its rubric |
| `design_consistency` | storm → design |
| `plan_consistency` | design → plan |
| `code_storm_consistency`, `code_design_consistency`, `code_plan_consistency` | the implementation vs each artefact |

Every score is **0–100, higher is better**; note the *opposite polarity* to `evals-code-run`. Scores below 80 carry a ≤100-word recommendation targeting the responsible skill (`feature-storm` / `feature-design` / `feature-plan` / `feature-implement`). One JSON entry per eval is appended to `~/.claude/evals/design.json`; the entry count varies per run, so consumers key on `eval-type`, never position.

### Log format

Both logs are JSON arrays of flat entries with the same five fields: `repo_name`, `timestamp` (one shared UTC stamp per run), `eval-type`, `score`, `recommendation`. Appends are atomic (temp-file replace); a corrupt log is moved aside to `*.corrupt-<ts>` rather than silently discarded.

## The lessons loop

### Capture (automatic)

Each of the four feature skills and `/dev:bug-fix` ends by delegating to the internal `lessons-capture` skill, which appends one dated entry, either a single skill-improvement recommendation or "none this run", to `~/.claude/dev-skills/lessons/<skill-slug>.md`. Capture never edits any `SKILL.md`; the log just accumulates signal. (`/dev:bug-submit` deliberately skips this; it's a simple filing skill.)

Once a skill's log holds **more than 50 lessons** — entries with a recommendation; "none this run" entries don't count — every run of that skill ends its summary with a reminder:

```
===============================================
You've got more than 50 lessons captured.
Run lessons-learn skill to incorporate them.
===============================================
```

It is a message only: it asks nothing and changes nothing about the run. It stops once `/dev:lessons-learn <skill-name>` has archived the log.

### Apply (manual, periodic)

Around every 15–20 features, run:

```
/dev:lessons-learn <skill-name>
```

It consolidates the active log for that skill, filters the entries (dropping or rewriting language- and framework-specific suggestions, since the skills are deliberately language-agnostic), presents the survivors via a picker, applies the ones you approve to the target `SKILL.md`, and archives the whole active log as a UTC-stamped snapshot (deferred entries are written back to a fresh log). It never auto-commits: you review and commit the skill edits yourself.

The eval recommendations close the same loop from the outside: `evals-code-run` recommendations target `feature-implement`, and each sub-80 `evals-e2e-run` score carries a recommendation for whichever skill produced the weak artefact.
