# Testing and debugging completion

Run the staged regression with:

```text
node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs
```

The project-local loader imports the actual TypeScript service and loads the real AppError, state machine and audit helper, while supplying explicit contracts for Prisma, repository and unused infrastructure helpers plus a controlled Date. This means test assertions observe production control flow. They do not test a copied completion function. The test uses a fake transaction object that records the update predicate and increments activity/audit counters.

Debug from the outside inward. Confirm `getById` returns `CONFIRMED`. Confirm the state machine accepts only that transition. Inspect `updates[0].where`: it must contain both `appt-1` and `CONFIRMED`. Force a P2025 and verify the error code/status plus zero counters. Force an invalid read status and verify the transaction is never entered. Finally force an ordinary database error and assert that the identical error object is propagated. The success case inspects the fixed completion instant and exact actor/activity/audit payloads, and a missing-record case exercises the real getById error branch.

| Symptom | Suspect | Check |
| --- | --- | --- |
| stale completion creates activity | side effect precedes guarded update | inspect callback order |
| conflict becomes 500 | P2025 mapping missing | inspect catch condition |
| outage becomes 409 | catch is too broad | assert code before mapping |
| illegal state reaches Prisma | validation moved after transaction | inspect state-machine call |

The portable test does not execute Express middleware, Prisma, a live transaction, or external notification infrastructure. A follow-up integration test should perform cancellation and completion requests against a test database and inspect final status, activity, and audit rows. The current evidence is narrower and reproducible.
