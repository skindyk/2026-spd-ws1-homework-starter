# TASK-7 spec — Estimates in whole hours

- Ticket: [docs/tickets/TASK-7.md](https://github.com/skindyk/2026-spd-ws1-homework-starter/blob/main/docs/tickets/TASK-7.md)
- Author: drafted by Claude Code (claude-opus-5-5), driven by @skindyk
- Approval: approved by @skindyk on 2026-11-30

## Behaviour

`createTask` in `lib/tasks.ts` validates `estimateHours` before anything is written:

| Input `estimateHours` | Result |
|---|---|
| field omitted (`undefined`) | accepted, stored as `null` → `estimateHours: null` |
| JSON number, integer, `1 ≤ n ≤ 40` (incl. `1`, `40`, `40.0`) | accepted, stored as `n` |
| anything else: `0`, `41`, `1.5`, `"3"`, `"abc"`, `null`, `true`, `[]`, `{}` | `RuleViolation("estimateHours must be a whole number 1..40")`, nothing stored |

The check is `typeof v === "number" && Number.isInteger(v) && v >= 1 && v <= 40`.
`POST /api/tasks` already maps `RuleViolation` to **422** `{ "error": "<message>" }` and success to **201**; the
route is not changed.

## Acceptance criteria

1. `1` and `40` are accepted; `0`, `41`, `1.5`, `"3"` and `"abc"` are rejected with
   `estimateHours must be a whole number 1..40`, and no row is inserted.
2. `POST /api/tasks` returns 422 with that message for a rejected estimate and 201 for an accepted one.
3. A task without `estimateHours` is created with `estimateHours: null`.
4. Every case in (1) has a unit test in `lib/tasks.test.ts`.

## Tests (`lib/tasks.test.ts`, `describe("estimateHours (TASK-7)")`)

- `accepts <n>` for `1`, `40` — stored value equals input.
- `rejects <value>` for `0`, `41`, `1.5`, `"3"`, `"abc"`, `null` — throws `RuleViolation` with the exact message,
  `listTasks` stays empty.
- `stores null when estimateHours is omitted`.
- API (AC 2): verified by `curl` against `npm run dev` in the evidence file — 201 for `40`, 422 for `1.5` and `"3"`.

## Decisions the ticket leaves open

- **Strings are a 422, not a 400.** `.claude/rules/api-routes.md` says wrong types are a 400 checked in the route;
  the ticket explicitly wants `"3"` and `"abc"` rejected with the 422 message. The ticket wins for this field, and
  the check stays in `lib/tasks.ts` (AGENTS.md rule 2) so the route stays thin.
- **Explicit `null` is rejected.** The ticket allows *omitting* the field; `null` is present and not a whole number.
  This is today's behaviour (`null < 1` already threw), so no client changes.
- **`40.0` is accepted.** JSON can't distinguish it from `40`.
- Message changes from `estimateHours must be 1..40` to the ticket's wording for all rejections.

## Non-goals

- No database migration; the `check (estimate_hours between 1 and 40)` column constraint stays as is.
- No UI change; no change to titles, assignees or status transitions.
- No change to `app/api/tasks/route.ts` or the 400 rule for `title`.
- No coercion: `"3"` is not converted to `3`.

## Docs

- `README.md`: the business-rules line says "estimate 1..40 h" → "estimate whole hours 1..40".
