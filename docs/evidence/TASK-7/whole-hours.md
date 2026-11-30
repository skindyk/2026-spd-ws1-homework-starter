# Evidence — TASK-7 whole-hours

- Revision: `78738edd78370302a469c94298ec45715dfd4390` (`git rev-parse HEAD`; `git status --porcelain` empty)
- Ran: 2026-11-30 21:06 +02:00, Windows 11, Node v25.9.0
- Who ran it: Claude Code (claude-opus-5-5), driven by @skindyk
- Ticket: `docs/tickets/TASK-7.md` · Spec: `docs/specs/TASK-7.md` (approved by @skindyk)

## `npm test`

```text
> ws1-homework-starter@0.1.0 test
> vitest run

 RUN  v5.1.0 C:/Users/skind/.vscode/2026-spd-ws1-homework-starter

 Test Files  1 passed (1)
      Tests  13 passed (13)
   Start at  21:05:59
   Duration  132ms (tests 37%, import 31%, transform 20%, worker 11%)
```

Exit code: 0

## `npx vitest run --reporter=verbose` (each acceptance case)

```text
 RUN  v5.1.0 C:/Users/skind/.vscode/2026-spd-ws1-homework-starter

 ✓ lib/tasks.test.ts > tasks > creates a task in todo 3ms
 ✓ lib/tasks.test.ts > tasks > rejects an empty title 1ms
 ✓ lib/tasks.test.ts > tasks > follows todo → doing → done and keeps done final 1ms
 ✓ lib/tasks.test.ts > tasks > does not skip doing 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > accepts 1 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > accepts 40 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects 0 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects 41 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects 1.5 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects "3" 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects "abc" 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > rejects null 1ms
 ✓ lib/tasks.test.ts > estimateHours (TASK-7) > stores null when estimateHours is omitted 1ms

 Test Files  1 passed (1)
      Tests  13 passed (13)
   Start at  21:06:04
   Duration  136ms (tests 37%, import 31%, transform 20%, worker 11%)
```

Exit code: 0

Before the rule change (tests added, `lib/tasks.ts` not yet changed) the same run had `Tests  6 failed | 7 passed (13)`:
all six `rejects …` cases failed; for `"abc"` the database threw
`CHECK constraint failed: estimate_hours between 1 and 40` (the 500 from the ticket).

## `npm run typecheck`

```text
> ws1-homework-starter@0.1.0 typecheck
> tsc --noEmit
```

Exit code: 0

## API — `POST /api/tasks` against `npm run dev` (AC 2, AC 3)

Fresh local DB; every `curl` exited 0.

```text
$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":40}' -w '\nHTTP %{http_code}\n'
{"id":1,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":40,"createdAt":"2026-11-30T19:06:15.777Z"}
HTTP 201

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":1}' -w '\nHTTP %{http_code}\n'
{"id":2,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":1,"createdAt":"2026-11-30T19:06:15.820Z"}
HTTP 201

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence"}' -w '\nHTTP %{http_code}\n'
{"id":3,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":null,"createdAt":"2026-11-30T19:06:15.861Z"}
HTTP 201

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":1.5}' -w '\nHTTP %{http_code}\n'
{"error":"estimateHours must be a whole number 1..40"}
HTTP 422

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":"3"}' -w '\nHTTP %{http_code}\n'
{"error":"estimateHours must be a whole number 1..40"}
HTTP 422

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":"abc"}' -w '\nHTTP %{http_code}\n'
{"error":"estimateHours must be a whole number 1..40"}
HTTP 422

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":0}' -w '\nHTTP %{http_code}\n'
{"error":"estimateHours must be a whole number 1..40"}
HTTP 422

$ curl -s -X POST http://localhost:3000/api/tasks -H 'content-type: application/json' -d '{"title":"TASK-7 evidence","estimateHours":41}' -w '\nHTTP %{http_code}\n'
{"error":"estimateHours must be a whole number 1..40"}
HTTP 422

$ curl -s http://localhost:3000/api/tasks -w '\nHTTP %{http_code}\n'
[{"id":1,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":40,"createdAt":"2026-11-30T19:06:15.777Z"},{"id":2,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":1,"createdAt":"2026-11-30T19:06:15.820Z"},{"id":3,"title":"TASK-7 evidence","status":"todo","assignee":null,"estimateHours":null,"createdAt":"2026-11-30T19:06:15.861Z"}]
HTTP 200
```

Only the three accepted tasks are stored; the five rejected requests stored nothing.

## Trace gate before this evidence commit

```text
$ node docs/ai/ci/trace-gate.mjs --base origin/main --head HEAD --title "TASK-7 Whole-hour estimates" --key-pattern "TASK-[0-9]+"
key TASK-7 (from the PR title)
4 commit(s), 3 with Assisted-by
::error::no commit carries an Evidence: trailer (e.g. Evidence: docs/evidence/<KEY>/<slice>.md)
trace gate: FAIL (1 error(s))
```

Exit code: 1 — expected: the only error is the missing evidence, which this file and its commit add.
CI red run for the same state: https://github.com/skindyk/2026-spd-ws1-homework-starter/actions/runs/46490343086/job/142100945906

## Not verified

- No automated route test: the repo has no route test setup; AC 2 is covered by the `curl` runs above.
- CI (`ci.yml` on ubuntu, Node 24) runs the same `npm test` / `npm run typecheck` on the PR; this file records the local run.
- UI not checked: TASK-7 has no UI change.
