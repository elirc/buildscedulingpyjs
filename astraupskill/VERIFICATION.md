# Verification record

## Original change (2026-09-22)

The completion fix was checked with:

```text
node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs
```

Result: 5 tests, 5 passed, 0 failed, 0 skipped. The command, timestamps, exit code, and limits are recorded in [`evidence/results.json`](evidence/results.json) and [`evidence/results-crud-b02.json`](evidence/results-crud-b02.json). The `cwd` and `project` fields in those files point at the staging folder on the machine that produced them; they are a historical record, not paths you need. The captured console log they mention (`crud-b02-astra-runtime.log`) was not committed to this repo.

What the five cases execute: the real `appointmentsService.complete`, `assertValidAppointmentTransition`, `AppError`, and `createAuditEvent`, with Prisma, the repository, timezone/date helpers, notifications, and recurrence replaced by stubs, and `Date` fixed. What they do not execute: Vitest, Express routing and error middleware, a live Prisma client, Postgres isolation or rollback, BullMQ, or a typecheck.

## Documentation refresh (2026-10-06)

Re-ran on Node 22.16.0 from a fresh clone, no `npm install`:

- `tests/runtime-appointment-complete.test.mjs` → `# pass 5`, `# fail 0`.
- Every test in [05-PRACTICE.md](05-PRACTICE.md) was extracted verbatim into a scratch copy of the repo and run against the unmodified source: Exercise 2 passes (2/2); Exercise 3 fails 1 of 2 (`actual: 500`); Exercise 4 fails (`actual: 'CANCELLED'`); Exercise 5 fails 2 of 2; Exercise 6 passes with `[ 'fulfilled', 'fulfilled' ] committed rows: 2`.
- The fixes in [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md) for Exercises 3, 4 and 5 were then applied together to that scratch copy: all practice tests pass and the completion suite still reports `# pass 5`. No source file in this repo was changed by the refresh.
- Vitest case count (7) was counted from the four `*.test.ts` files; Vitest itself was not run.
