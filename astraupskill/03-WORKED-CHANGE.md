# Worked change: completion compare-and-set

## See the whole diff yourself

```text
git diff --no-index astraupskill/snapshots/backend-appointments-service.ts.before backend/src/modules/appointments/appointments.service.ts
```

The only hunk is inside `complete` (snapshot lines 308-314 → current lines 308-322). Every other method is byte-identical, which is itself a review fact: `cancel`, `reschedule`, and `markNoShow` were deliberately left alone.

## Before

```ts
const item = await tx.appointment.update({
  where: { id },
  data: {
    status: AppointmentStatus.COMPLETED,
    completedAt: new Date()
  }
});
```

The validation at line 306 and this write use different facts: the validation used the status read at line 305; the write uses nothing but the id.

## After

```ts
let item;
try {
  item = await tx.appointment.update({
    where: { id, status: appointment.status },
    data: {
      status: AppointmentStatus.COMPLETED,
      completedAt: new Date()
    }
  });
} catch (error) {
  if (error && typeof error === "object" && "code" in error && error.code === "P2025") {
    throw new AppError("APPOINTMENT_STATUS_CHANGED", 409, "Appointment changed before completion was saved.");
  }
  throw error;
}
```

## Why each piece is there

| Piece | Reason |
| --- | --- |
| `status: appointment.status` (not the literal `CONFIRMED`) | the predicate must be exactly the fact the state machine approved; if the table later allows completion from another status, this stays correct |
| `let item` outside `try` | the activity and audit writes stay outside the `try`, so their failures are not mistaken for a stale row |
| the `"code" in error` checks | the error is `unknown`; narrowing avoids importing Prisma's error class (which would also make the loader-based test need another stub) |
| only `P2025` mapped | "no row matched id+status" is the one condition the client can act on (reload) |
| `throw error` | everything else keeps its identity for logs and monitoring |
| activity/audit unchanged and after the update | if the update throws, the transaction callback exits before either insert |
| returns `item` | the caller sees the row the database actually wrote, not a re-read that another writer could have changed |

## What a reviewer should still ask

- Does `errorMiddleware` turn this `AppError` into a 409 response? Yes — `error.middleware.ts:5-12` serializes any `AppError` with its `statusCode`. This is not covered by the runtime test.
- Is `P2025` the code the deployed Prisma version raises for a failed `update` with an extended unique filter? It is the documented "record to update not found" code; only a live database test can confirm it end to end.
- Are the sibling methods affected by the same race? Yes; that is Exercise 5.
