<!-- owner: @skindyk · why: a reviewer or a later reader must walk from the merge back to the ticket, spec, tests, evidence and reviewer without asking the author · review-by: 2027-03-01
     Title: "<KEY> <imperative summary>", e.g. "TASK-7 Whole-hour estimates". Branch: <KEY>-<slug>. Every commit: Refs: <KEY> (see .claude/rules/commits.md).
     Use full links (https://github.com/skindyk/2026-spd-ws1-homework-starter/blob/<branch>/<path>): bare paths don't open from a PR page. -->
## Requirement

- Ticket: <!-- full link, e.g. https://github.com/skindyk/2026-spd-ws1-homework-starter/blob/main/docs/tickets/TASK-7.md -->
- Spec: <!-- full link to the committed spec (blob/<branch>/docs/specs/<KEY>.md): acceptance criteria, non-goals; who approved it -->

## Scope

<!-- What changes, in 1–3 lines. One purpose per PR. What is deliberately not in this PR. -->

## Verified, and how

- Revision: <!-- the full SHA the checks ran on; only evidence files may change after it -->
- Evidence: <!-- full link to docs/evidence/<KEY>/<slice>.md: commands, outputs, exit codes -->
- Commands: <!-- e.g. npm test, npm run typecheck, curl per status code, node docs/ai/ci/trace-gate.mjs ... -->
- Tests that prove the acceptance criteria: <!-- file and test names -->

## Known gaps

<!-- What was not verified, and why. "None" only if you mean it. -->

## Rollback

<!-- How to undo: revert the merge commit (git revert -m 1 <merge sha>)? data or config to restore? -->

## Agent involvement

<!-- None, or: tool and model, what it did (spec draft, code, tests, review). Matches the Assisted-by trailers. -->

## Accountable

- Author: <!-- @handle — answers for this change after merge -->
- Reviewer: <!-- @handle of the human who judged it; agent review findings linked or pasted below -->
