# Bug Workflow

A local, in-repo bug workflow: no GitHub issues, no external tracker. Bugs live as folders under `bugs/` in the target repo, and a shared `bugs/bugs-tracker.html` gives an expandable Issues view of everything open and closed.

```
bugs/
  bug-3-login-timeout/
    bug-3-login-timeout.md        ← the report (triage grounded in the code)
    screenshot.png                ← optional attachments, copied in
  archive/
    bug-1-.../                    ← closed bugs
    bug-2-.../
  bugs-tracker.html               ← regenerated Issues view (open + closed)
```

Open vs closed is purely positional: a folder directly in `bugs/` is open; a folder in `bugs/archive/` is closed. Bug numbers are allocated by scanning both.

## Filing: `/dev:bug-submit`

Files a bug you've just hit as a triaged report, without leaving the terminal.

1. Takes the description from `$ARGUMENTS` (or asks for it), plus any images: paths passed in arguments, or screenshots already pasted into the conversation.
2. Runs a mandatory clarification round so the report captures what actually happened.
3. Allocates the next bug number, creates `bugs/bug-N-<description>/`, copies the images in, and writes the report, with its triage section grounded in a quick read of the relevant code paths.
4. Regenerates `bugs/bugs-tracker.html`.

Everything stays on the local filesystem: nothing is committed, pushed, or sent to GitHub.

## Fixing: `/dev:bug-fix [bug number]`

Diagnoses, fixes, and closes **one** open bug per run.

- **Selection:** the bug number from `$ARGUMENTS`, or the lowest-numbered open bug when none is given. If there are no open bugs it stops and hands you over to `/dev:bug-submit`. If commits already name the bug — a fix shipped, then left open pending a deploy or device check — it reads them and verifies instead of diagnosing from scratch.
- **Root-cause gate:** it grounds in the codebase and the last feature, clarifies the report with you, and must establish a **fact-based root cause before touching any code**; no guess-and-patch. Where the report is really asking "is this broken or is it meant to work this way?", it goes to whatever documents intent for that area, so a works-as-intended close is backed by evidence rather than opinion.
- **Won't re-ask what you just approved:** if you already told it to fix this specific bug earlier in the conversation, it notes that instead of repeating the opt-in question. The fix approval later on still happens — that one comes after the root cause is known, so nothing said beforehand can stand in for it.
- **Fix approval:** the proposal states the root cause, the fix, how it will be verified, and its **trade-offs and limits** — behaviour the fix gives up, what a detector-style fix will not see, and any project rule or guard test it runs into — so you approve a known cost in one round. A fix that replaces a library or algorithm comes with a short sketch of the replacement.
- **Security bugs:** it also establishes, from evidence, whether the vulnerable path was reachable in a deployed environment, records that as an `Exposure` line in the Resolution, and says so in the closing summary when the fix is still unpushed.
- **TDD:** the fix is implemented test-first: a failing regression test, then the fix, then green. When the bug is in a test itself, the failing step is a mutation check: break the production behaviour the test guards and confirm the repaired test fails. After a fix that changes behaviour other tests pinned, it also reads the ones that still pass, to catch any that now pass without checking anything. When it can't verify automatically (UI behaviour etc.) it asks you to verify, and loops back to diagnosis if the bug isn't actually fixed.
- **Closing:** on confirmed resolution it appends a `## Resolution` section (including lessons learned) to the report, moves the folder to `bugs/archive/`, regenerates the tracker, and makes **one commit on the current branch**. It never pushes; run `/push` when ready.

`bug-fix` is the only skill in the plugin that commits.

## The tracker

Both skills delegate rendering to the internal `bug-tracker-render` skill, which runs the plugin's `scripts/render_bug_tracker.py`. The script regenerates `bugs/bugs-tracker.html` wholesale from the filesystem on every call: one expandable card per bug, with relative-path screenshots, and open/closed counts computed at load. It holds no state, so it works the same whether it's creating the tracker for the first time or updating it, and any problem degrades to a one-line skip note rather than failing the calling skill.

## Relationship to the feature chain

The bug workflow is standalone: it never writes under `features/`, doesn't use the feature chain's pathing, and `bug-submit` is deliberately the one user-facing skill that skips the lessons log (it's a simple filing skill). `bug-fix` does capture lessons, and `/dev:feature-implement`'s red-baseline gate hands over to `/dev:bug-submit` when it finds pre-existing test failures.
