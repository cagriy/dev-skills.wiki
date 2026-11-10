# Contributing

## What you're editing

There is no application code and no build step. The product is:

- `skills/<slug>/SKILL.md`: the skill definitions (one directory per skill);
- `templates/feature-tracker.html` and `templates/workflow-diagram.html`: the HTML templates;
- `hooks/remote-check.sh`: the one executable script (remote-readiness warning).

Changes ship as edits to these files. See [Architecture](Architecture) for the full repository layout, and `CLAUDE.md` in the repo root for the detailed contributor notes, including the invariants that are easy to break with a well-meaning edit (tracker token ownership, pathing delegation, versioning rules, and the mirrored sections that must stay aligned across the four feature skills).

## The test suite

Tests live under `tests/` and are uv-managed:

```bash
uv run pytest           # free, static cross-file consistency checks
uv run pytest -m llm    # additionally runs golden-fixture judge tests through the claude CLI
                        # (costs tokens; run on demand)
```

The static checks keep the skill files consistent with each other; for example, that each eval rubric in `evals-e2e-run` stays aligned with the document template of the skill it judges (storm/design/plan). If you change a producer skill's template or an eval rubric, the tests tell you when the two halves drift.

## How skill edits normally flow

The intended path for improving a skill is the lessons loop: skills capture improvement observations as they run, and `/dev:lessons-learn <slug>` applies the accumulated high-signal ones; that keeps changes traceable to real runs. Direct manual edits are fine for wording fixes, broken cross-references between skills, or structural changes the lessons system can't drive.

When editing one of the four feature skills, scan the other three for mirrored sections (the resolver invocation, the chain-in checks, the tracker update step, the lessons-capture call) and keep them aligned. When editing a template, check every skill that substitutes tokens into it. `feature-design` Step 5 and `feature-mockup` are a two-sided contract of their own: the input slots, the result-block keys, the named skip conditions and the inline do-not-end-your-turn guard (with its one waiting-for-the-page exception) must match on both sides, and the static tests fail on drift in either direction. The feedback bar's decision grammar is a third side: `templates/mockup-feedback.html` writes it, `feature-mockup` parses it, and `tests/test_mockup_feedback.py` pins both to `scripts/mockup_feedback.py`.

After skills change, regenerate the architecture diagram:

```
/dev:diagram-update
```

## Conventions

- Keep skills **language-agnostic**; examples should be illustrative lists across ecosystems, not one canonical command.
- **No symlinks** anywhere; copy files instead.
- Integer feature versions only (`v1`, `v2`, …).
