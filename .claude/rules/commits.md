<!-- owner: @skindyk · why: without a key and proof per commit, a merged change can't be walked back to its requirement, its evidence or who judged it; CI (.github/workflows/trace-gate.yml) enforces this · review-by: 2027-03-01 -->

# Commits, branches and PRs — traceability

No `paths:`: this applies to every change. Every traced change has a key from `docs/tickets/` (`TASK-<n>`).

- **Branch** `<KEY>-<slug>` (e.g. `TASK-7-whole-hour-estimates`). **PR title** starts with the key:
  `TASK-7 Whole-hour estimates`. The PR body follows `.github/pull_request_template.md`.
- Every commit ends with trailers (last paragraph, one per line):
  - `Refs: <KEY>` — **always**, on every non-merge commit, e.g. `Refs: TASK-7`.
  - `Assisted-by: <tool> (<model>)` — when an agent wrote or changed any part of the commit, e.g.
    `Assisted-by: Claude Code (claude-opus-5-5)`. Omit for human-only commits.
  - `Evidence: docs/evidence/<KEY>/<slice>.md` — on the commit that adds the evidence file.
- **Evidence order:** commit the code → run the checks on that commit → write `docs/evidence/<KEY>/<slice>.md`
  (template `docs/ai/templates/evidence.md`) with the full SHA, commands, raw output and exit codes → commit only the
  evidence. Any later code commit makes the evidence stale; redo it.
- Run the gate before pushing:
  `node docs/ai/ci/trace-gate.mjs --base origin/main --head HEAD --title "<KEY> <summary>" --key-pattern "TASK-[0-9]+"`
- Merge with **Create a merge commit** (never squash/rebase): the SHA in the evidence must stay on `main`.

Example:

```text
Reject fractional estimates

estimateHours must be a whole number 1..40; the API answers 422 otherwise.

Refs: TASK-7
Assisted-by: Claude Code (claude-opus-5-5)
```

Single line (git 2.32+, PowerShell / cmd / Git Bash):
`git commit -m "Reject fractional estimates" --trailer "Refs: TASK-7" --trailer "Assisted-by: Claude Code (claude-opus-5-5)"`

Check what git parsed: `git log -1 --format="%(trailers)"`.
