# Course: race-safe state transitions in the appointment service

This course uses one real fix in this repo as its spine and then has you find and fix the same class of bug elsewhere. Everything runs with plain Node 22 (22.13 or later) — no `npm install`, no database.

**The fix.** `appointmentsService.complete` in [`backend/src/modules/appointments/appointments.service.ts`](../backend/src/modules/appointments/appointments.service.ts) used to validate the status it read and then update by id alone. If a cancellation committed in between, completion still wrote `COMPLETED`. It now puts the observed status in the update predicate (`where: { id, status: appointment.status }`, line 311) and maps Prisma's "no row matched" error `P2025` to `409 APPOINTMENT_STATUS_CHANGED` (lines 317-321). The original method is kept byte-for-byte in [`snapshots/backend-appointments-service.ts.before`](snapshots/backend-appointments-service.ts.before).

**The evidence.** [`tests/runtime-appointment-complete.test.mjs`](../tests/runtime-appointment-complete.test.mjs) loads the real service through [`tests/helpers-load-typescript.mjs`](../tests/helpers-load-typescript.mjs) and runs five cases:

```text
node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs
```

## Route

| Chapter | You will |
| --- | --- |
| [01-CODEBASE-MAP](01-CODEBASE-MAP.md) | locate every layer an appointment request passes through |
| [02-CONCEPTS](02-CONCEPTS.md) | learn compare-and-set, half-open intervals, check-then-insert races, and the outbox shape — each in this repo's code |
| [03-WORKED-CHANGE](03-WORKED-CHANGE.md) | read the completion fix line by line against the snapshot |
| [04-TESTING-AND-DEBUGGING](04-TESTING-AND-DEBUGGING.md) | learn the stub-and-record testing technique the loader enables |
| [05-PRACTICE](05-PRACTICE.md) | 7 exercises, easy → hard, each with a command that tells you if you are done |
| [06-SOLUTIONS-AND-REVIEW](06-SOLUTIONS-AND-REVIEW.md) | reference solutions and a review rubric |
| [07-TRACE-LAB](07-TRACE-LAB.md) | fill in outcome tables for completion and cancellation |
| [VERIFICATION](VERIFICATION.md) | what was executed, when, and what was not |

## Scope and limits (stated once)

The runtime tests execute the real service, state machine, `AppError`, and audit helper. Prisma, the repository, and infrastructure modules are replaced by small stubs you can read in the test file. Nothing here exercises Express, a live Prisma client, Postgres transaction isolation, or BullMQ. When a chapter says "proves", it means "proves about the control flow of the loaded file".
