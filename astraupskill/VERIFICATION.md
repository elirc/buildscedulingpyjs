# Verification record

Executed from the staged project directory:

```text
node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs
```

Final reviewed result: five tests passed and zero failed. The success test executed the real `appointmentsService.complete`, asserted id and read-status in the update predicate, verified `COMPLETED` and one activity plus one audit. The stale test forced P2025 and verified `APPOINTMENT_STATUS_CHANGED` status 409 with zero activity/audit writes. The real invalid-transition cases stopped cancelled and already-completed records before a transaction; the missing-record case returned the actual 404 error. The unrelated-error test preserved the database failure and produced no side effects.

The project-local loader is [`tests/helpers-load-typescript.mjs`](../tests/helpers-load-typescript.mjs); the exact original service is [`snapshots/backend-appointments-service.ts.before`](snapshots/backend-appointments-service.ts.before). The real service, state-machine policy, AppError and audit helper execute. Explicit contracts replace Prisma, the repository and unused infrastructure modules, and a controlled Date supplies the completion instant. Vitest, Express, live Prisma, transaction isolation, external notifications, full typecheck, and deployed schema behavior were not exercised.

This evidence covers completion’s read-to-write status boundary only. It does not establish that cancellation, rescheduling, recurring appointments, or booking conflict checks have equivalent guards. The handoff records the command, numeric count, source links, snapshot, and limits for Astra review.

The project-local evidence file mirrors the JSON result used by the batch check, while the snapshot remains the exact pre-change service bytes. A reviewer can therefore reproduce the five cases without installing the full dependency graph, then decide whether a live integration test is needed for extended unique support and transaction rollback semantics.

The check result uses a numeric `executedTests` value of five and records the exact command. This prevents a documentation expectation from being mistaken for executed evidence. The staged specification also names the unchanged appointment methods that were intentionally outside scope.

## Astra execution evidence

The captured focused production-source suite executed 5 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b02-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.
