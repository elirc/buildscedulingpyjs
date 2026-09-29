# Worked change: completion compare-and-set

The baseline is [`snapshots/backend-appointments-service.ts.before`](snapshots/backend-appointments-service.ts.before). Its completion branch reads `appointment.status`, validates the state machine, and then contains:

```ts
const item = await tx.appointment.update({
  where: { id },
  data: { status: AppointmentStatus.COMPLETED, completedAt: new Date() },
});
```

This is a real correctness gap because the validation and write use different facts. The staged code keeps the mutation data but changes the predicate and error boundary:

```ts
let item;
try {
  item = await tx.appointment.update({
    where: { id, status: appointment.status },
    data: { status: AppointmentStatus.COMPLETED, completedAt: new Date() },
  });
} catch (error) {
  if (error && typeof error === "object" && "code" in error && error.code === "P2025") {
    throw new AppError("APPOINTMENT_STATUS_CHANGED", 409,
      "Appointment changed before completion was saved.");
  }
  throw error;
}
```

The activity and audit calls remain after the guarded update, preserving their old payload and transaction placement. A stale completion fails before either record is created. The test at [`tests/runtime-appointment-complete.test.mjs`](../tests/runtime-appointment-complete.test.mjs) checks the id/status predicate, accepted `COMPLETED` DTO, activity and audit counts, conflict mapping, invalid policy rejection, and unrelated error identity.

This is intentionally a small change. It does not refactor notification cleanup, rescheduling conflicts, or recurring appointment behavior. Reviewers should compare the snapshot and staged source side by side, then ask whether every side effect follows an accepted database write.

The error mapping is equally deliberate. A no-row result means the row no longer matches the identifier and status predicate, including possible deletion, so the caller can reload. An ordinary database error may represent connectivity, schema, or serialization trouble and must retain its original failure. That distinction keeps client recovery behavior from hiding operational incidents.
