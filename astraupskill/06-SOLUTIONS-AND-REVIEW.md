# Solutions and review rubric

Each fix below was applied to a scratch copy of this repo and the exercise's test was run before and after.

## Exercise 1

The predicate is `{ id, status: appointment.status }` — `id` selects the row, `status` asserts it is still in the state the policy approved. With `P2025`: `AppError` code `APPOINTMENT_STATUS_CHANGED`, status `409`, one update attempt, zero activity rows, zero audit rows.

## Exercise 2

```js
test('terminal states allow nothing', () => {
  for (const s of ['CANCELLED', 'COMPLETED', 'NO_SHOW']) {
    assert.deepEqual([...sm.getAllowedAppointmentTransitions(s)], []);
  }
});
test('illegal move throws a 400 AppError', () => {
  assert.throws(() => sm.assertValidAppointmentTransition('COMPLETED', 'CONFIRMED'),
    e => e.code === 'INVALID_APPOINTMENT_STATUS_TRANSITION' && e.statusCode === 400);
});
```

`RESCHEDULED` is never persisted: `reschedule` validates `-> RESCHEDULED` but writes `CONFIRMED` (`appointments.service.ts:221` vs `:242`). Either the status should go, or reschedule should write it and a second step should reconfirm. Leaving a state in the table that nothing writes misleads every future reader.

## Exercise 3

```ts
import { ZodError } from "zod";
// ...
  if (error instanceof ZodError) {
    return res.status(400).json({
      error: { code: "VALIDATION_ERROR", message: "Invalid request", details: error.issues }
    });
  }

  console.error(error);
```

Placed after the `AppError` branch and before the 500 fallback. Review points: return `issues` (paths + messages), not the raw error object; keep logging only for the 500 path so bad client input does not flood error logs.

## Exercise 4

Inside the `cancel` transaction, before the `tx.notification.create` for the notice:

```ts
await tx.notification.updateMany({
  where: { appointmentId: input.id, status: "PENDING" },
  data: { status: "CANCELLED" }
});
```

then delete the post-commit `await notificationsService.cancelFutureNotificationsForAppointment(input.id);`. The string literals type-check against Prisma's enum and keep the `@prisma/client` import unchanged, so the existing stubs in `tests/runtime-appointment-complete.test.mjs` keep working; importing `NotificationStatus` instead is equally correct but means adding it to every stub of this file. Now the status change, the reminder cancellation, and the new notice commit or roll back together, and the notice is created after the sweep so it stays `PENDING`.

An acceptable alternative is to restrict the bulk cancel to `type: NotificationType.APPOINTMENT_REMINDER`. It fixes the symptom but leaves the cancellation outside the transaction; say so if you choose it.

For `reschedule`, the same reordering applies, and the two new reminders (`:284-299`) should move inside the transaction too.

## Exercise 5

```ts
return prisma.$transaction(async (tx) => {
  let item;
  try {
    item = await tx.appointment.update({
      where: { id, status: appointment.status },
      data: { status: AppointmentStatus.NO_SHOW }
    });
  } catch (error) {
    if (error && typeof error === "object" && "code" in error && error.code === "P2025") {
      throw new AppError("APPOINTMENT_STATUS_CHANGED", 409, "Appointment changed before no-show was saved.");
    }
    throw error;
  }
  // activity + audit unchanged
```

On the helper question: two callers with identical shape is a reasonable point to extract; the counter-argument is that `cancel` and `reschedule` will need different data and side effects, so wait until the third caller shows what actually varies. Either answer is fine if it names the trade-off.

## Exercise 6 rubric

A complete answer says:

1. **Why CAS does not apply:** the conflicting row does not exist when the first transaction reads, so there is nothing to put a predicate on. Both transactions' reads are individually correct under READ COMMITTED.
2. **A concrete guard,** for example:
   - *Exclusion constraint* — `CREATE EXTENSION btree_gist; ALTER TABLE "Appointment" ADD CONSTRAINT no_overlap EXCLUDE USING gist ("staffId" WITH =, tstzrange("startTimeUtc", "endTimeUtc") WITH &&) WHERE (status IN ('REQUESTED','CONFIRMED'));` Postgres reports SQLSTATE `23P01` (exclusion_violation). Prisma does not model exclusion constraints, so the migration is raw SQL and the service should catch the raw error and map it to `409 APPOINTMENT_CONFLICT`. Strongest guarantee; covers every writer, including recurrence.
   - *SERIALIZABLE + retry* — `prisma.$transaction(fn, { isolationLevel: 'Serializable' })`; the loser fails with a serialization error (Prisma `P2034`); retry a bounded number of times, then 409.
   - *Lock the staff row* — `SELECT ... FOR UPDATE` on `StaffProfile` via `$queryRaw` at the start of the transaction; serializes all bookings per staff member.
3. **Keep the application check** as the fast path that produces a friendly error in the common case.
4. **Test it against a real database;** the fake can only show that the code has no guard of its own.

## Exercise 7 rubric

Must include: (1) public `register` lets a caller choose `SYSTEM_ADMIN` (`auth.routes.ts:9`, `auth.schemas.ts:9`); (2) `register` and `login` responses carry `passwordHash` (`auth.controller.ts:8`, `auth.service.ts:49-53`, `schema.prisma:13`); (3) any `CUSTOMER` can cancel/reschedule any appointment and book for any `customerId` (`appointments.routes.ts:19,21,22`). Strong answers order them by severity (1 is a full privilege escalation) and propose tests at the HTTP layer (supertest is already a backend dev dependency).

## Reviewing someone else's solution

Approve when: the predicate or ordering change is minimal; only the intended error code is mapped; side effects follow the guarded write; the new test fails on the old code and passes on the new; and the PR description says what the stub-based test does **not** prove. Request changes when a PR claims database-level safety from a test that never touched a database.
