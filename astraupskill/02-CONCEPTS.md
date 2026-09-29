# State freshness in appointment CRUD

A state machine answers whether a transition is legal for a given observed state. It does not automatically reserve that state for the writer. In the baseline, `complete` read an appointment, asked the state machine whether `CONFIRMED -> COMPLETED` was valid, and then updated by id. A cancellation could win between those operations. The stale completion would still write because the database predicate did not include `CONFIRMED`.

The staged write is a compare-and-set:

```ts
await tx.appointment.update({
  where: { id, status: appointment.status },
  data: { status: AppointmentStatus.COMPLETED, completedAt: new Date() },
});
```

The id identifies the record; the status is the freshness precondition. If the row no longer matches, Prisma emits `P2025`. The service translates only that code to `APPOINTMENT_STATUS_CHANGED` 409. Since the update throws inside the transaction callback, activity and audit creation do not run. A successful update returns the committed item for the caller.

This protects a particular transition boundary. It does not provide a general lock for every field, prevent same-status edits, or prove serializable isolation for all database behavior. A reschedule-and-reconfirm sequence that restores CONFIRMED can pass this status check even though timing changed; status equality is not a complete record version. The Prisma schema must support the extended unique filter, and a live integration test should validate the deployed connector. Other methods such as cancellation and rescheduling still need their own review if they have similar read-then-write windows.

The runtime suite makes the distinctions explicit: success writes one activity and one audit; `P2025` writes neither; an invalid transition stops before persistence; a missing appointment returns 404 before a transaction; and an ordinary database error is not mislabeled as a stale appointment. These are CRUD correctness claims grounded in the actual service control flow.
