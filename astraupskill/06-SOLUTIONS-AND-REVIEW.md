# Solutions and review rubric

**Exercise 1.** The predicate is `{ id, status: appointment.status }`. Id selects the appointment; the status confirms that the row is still in the state the state machine evaluated.

**Exercise 2.** The accepted item has status `COMPLETED`, one activity row is created, and one audit row is created. The service returns that committed item from the transaction.

**Exercise 3.** The service throws `AppError` code `APPOINTMENT_STATUS_CHANGED` with status 409. Activity and audit remain zero because the update fails before either call.

**Exercise 4.** `assertValidAppointmentTransition` rejects before `$transaction`. The system must not create a completion update or records for an illegal state.

**Exercise 5.** Capture the ordinary Error object and assert rejection by identity. Only a known no-row condition indicates stale state; preserving other errors retains stack, monitoring classification, and incident context.

**Exercise 6.** Both requests read `CONFIRMED`. Let cancellation commit first. Completion then fails its status predicate with 409; final status is `CANCELLED`, with one cancellation activity/audit and zero completion records. Notification assertions need a fake notification service or outbox inspection.

Review the staged file against [`snapshots/backend-appointments-service.ts.before`](snapshots/backend-appointments-service.ts.before). Approve when the status predicate is explicit, only P2025 is mapped, side effects follow the update, and the runtime suite executes the real service. Request changes if the course claims all appointment operations are race-safe or treats mocked Prisma as live transaction proof.

An excellent review also checks the integration seam: `AppError` must reach Express error middleware as 409, while a separate database test should verify rollback if activity or audit insertion fails after an accepted update. In the tested conflict branch, activity and audit calls are never reached, which is different from proving rollback. The portable test cannot establish those runtime facts, so they belong in a follow-up database or HTTP test rather than an unsupported claim in this handoff.
