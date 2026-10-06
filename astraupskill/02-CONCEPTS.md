# Concepts, in this repo's code

## 1. A state machine answers "is this legal?", not "is this still true?"

`assertValidAppointmentTransition(from, to)` (`appointment.stateMachine.ts:13-21`) looks up `to` in a table keyed by `from`. It is a pure function of the status you pass it. It cannot know whether the row still has that status when you write.

Before the fix, `complete` did:

```ts
const appointment = await this.getById(id);                       // read: CONFIRMED
assertValidAppointmentTransition(appointment.status, COMPLETED);  // legal
// ... a cancellation commits here ...
await tx.appointment.update({ where: { id }, data: { status: COMPLETED, ... } }); // overwrites CANCELLED
```

## 2. Compare-and-set moves the check into the write

```ts
item = await tx.appointment.update({
  where: { id, status: appointment.status },
  data: { status: AppointmentStatus.COMPLETED, completedAt: new Date() },
});
```

(`appointments.service.ts:310-316`.) `id` picks the row; `status` is the precondition. The database evaluates both atomically with the write, so "is it still CONFIRMED?" and "make it COMPLETED" cannot be separated by another request. If no row matches, Prisma throws `P2025` and the service turns it into `409 APPOINTMENT_STATUS_CHANGED` (`:317-321`). Because the throw happens before the activity and audit inserts, no record describes a transition that did not happen.

What it does **not** cover: changes that leave `status` the same (a reschedule writes `CONFIRMED` back, `:242`, so a completion racing a reschedule can still succeed against the new time), and other methods. A full row version (`version Int` incremented on every write) would close the first gap.

Passing a non-unique field (`status`) alongside `id` in `update`'s `where` relies on Prisma's extended unique filters, which are generally available from Prisma 5 onward; this repo depends on `@prisma/client` `^6.8.2` (`backend/package.json`).

## 3. Check-then-insert is a different race, and CAS cannot fix it

`book` (`appointments.service.ts:77-108`) reads "is there an overlapping appointment?" and then inserts. There is no existing row to put a predicate on — the conflict is with a row that *does not exist yet*. Under Postgres's default READ COMMITTED isolation, two transactions can both read "none" and both insert. The options are:

- a database constraint that makes the second insert fail (`EXCLUDE USING gist` on `(staff_id, tstzrange(start, end))`),
- SERIALIZABLE isolation plus retry on serialization failure,
- or a lock on something both requests must touch first (e.g. `SELECT ... FOR UPDATE` on the staff row).

Exercise 6 shows the race with a fake transaction; deciding among these options is the senior-level part.

## 4. Half-open intervals

`overlaps` (`conflictDetection.service.ts:14`) is `aStart < bEnd && aEnd > bStart`. Treating intervals as `[start, end)` means 10:00–11:00 and 11:00–12:00 do not overlap, which is what back-to-back booking needs. The same rule appears as Prisma filters: `startTimeUtc: { lt: newEnd }, endTimeUtc: { gt: newStart }` (`appointments.service.ts:83-88`). The vitest file `conflictDetection.service.test.ts` pins the back-to-back case.

## 5. Local rules, UTC instants

`convertLocalToUtc` (`shared/utils/timezones.ts:10-17`) interprets a wall-clock string in an IANA zone and returns UTC. Recurrence steps a **zoned** cursor (`recurrence.service.ts:23`, `cursor.plus({ weeks })`) so 09:00 stays 09:00 local across DST, then converts each occurrence to UTC (`:97`). If you stepped in UTC instead, half the year's occurrences would land at 08:00 or 10:00 local.

## 6. Notifications as an outbox (almost)

Lifecycle methods insert `Notification` rows in the same transaction as the business change (`book`, `:135-156`). That is the outbox idea: the intent to notify commits atomically with the event. A separate process should pick up due rows and send them. Here, the picker (`enqueuePendingNotifications`) does not filter by due time, and nothing runs it on a schedule — see `CODE_REVIEW_GUIDE.md` finding 8. Cancel and reschedule also run a bulk "cancel pending" *after* their transaction, which both breaks atomicity and cancels the notice they just wrote (Exercise 4).

## 7. Error identity

Only `P2025` is translated. Any other error — a lost connection, a schema mismatch — is rethrown unchanged (`:321`) and reaches `errorMiddleware` as a 500 with the original logged. Translating every error to 409 would tell a client to "reload and retry" during an outage and hide the incident from monitoring.
