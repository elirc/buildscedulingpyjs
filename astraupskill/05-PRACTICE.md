# Practice exercises

All commands run from the repo root with Node 22.13+ and no install. Create new test files under `tests/` (the loader refuses sources outside the repo root, and the snippets below import it as `./helpers-load-typescript.mjs`). Every **Check** below was run against the code as it is in this commit. Reference solutions are in [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md).

Every stub block below uses this status object:

```js
const AppointmentStatus = { REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED', CANCELLED: 'CANCELLED', COMPLETED: 'COMPLETED', NO_SHOW: 'NO_SHOW', RESCHEDULED: 'RESCHEDULED' };
```

---

## Exercise 1 — Run the evidence and read the predicate (easy)

**Goal.** Know what the existing suite proves before changing anything.

1. Run `node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs`.
2. In the test file, find the assertion that pins the update predicate. Write down the two keys and what each one is for.
3. Predict, without running: if the stubbed update throws `{ code: 'P2025' }`, what are the error code, status, activity count, and audit count?

*Hints:* the predicate assertion uses `plain(updates[0].where)`. The second test answers step 3.

**Check.** The run ends with `# pass 5` and `# fail 0`; your step 3 prediction matches the assertions in the test named `P2025 rejects before activity and actual audit helper`.

---

## Exercise 2 — Pin the transition table (easy)

**Goal.** Write your first loader-based test against a pure module.

Create `tests/practice-state-machine.test.mjs` starting from:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { fileURLToPath } from 'node:url';
import { loadTypeScript } from './helpers-load-typescript.mjs';

const AppointmentStatus = { REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED', CANCELLED: 'CANCELLED', COMPLETED: 'COMPLETED', NO_SHOW: 'NO_SHOW', RESCHEDULED: 'RESCHEDULED' };
const sm = await loadTypeScript('backend/src/modules/appointments/appointment.stateMachine.ts', {
  root: fileURLToPath(new URL('..', import.meta.url)),
  stubs: { '@prisma/client': { AppointmentStatus } },
});
```

Add two tests: (a) the three terminal statuses allow no transitions; (b) `COMPLETED -> CONFIRMED` throws an error with `code === 'INVALID_APPOINTMENT_STATUS_TRANSITION'` and `statusCode === 400`.

Then answer: which status is in the table but never written by any service? Confirm with `grep -rnw "RESCHEDULED" backend/src --include=*.ts` (`-w` skips `APPOINTMENT_RESCHEDULED`).

*Hints:* `getAllowedAppointmentTransitions` returns an array from inside the vm context — compare `[...result]`, not `result`.

**Check.** `node --experimental-vm-modules --test tests/practice-state-machine.test.mjs` → `# pass 2`. The grep shows `RESCHEDULED` only in the state machine, the `assertValidAppointmentTransition` call at `appointments.service.ts:221`, and a `where` filter in `recurrence.service.ts:176` — never in a `data:` write.

---

## Exercise 3 — Validation errors should be 400, not 500 (medium)

**Goal.** Reproduce `CODE_REVIEW_GUIDE.md` finding 3 and fix it.

`validate` passes a `ZodError` to `next()`. Create `tests/practice-error-middleware.test.mjs`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { fileURLToPath } from 'node:url';
import { loadTypeScript } from './helpers-load-typescript.mjs';

class ZodError extends Error {
  constructor(issues) { super('Validation failed'); this.name = 'ZodError'; this.issues = issues; }
}
const { errorMiddleware } = await loadTypeScript('backend/src/middleware/error.middleware.ts', {
  root: fileURLToPath(new URL('..', import.meta.url)),
  globals: { console: { error() {} } },
  stubs: { zod: { ZodError } },          // unused today; your fix will import it
});
function fakeRes() {
  return { statusCode: 0, body: undefined,
    status(code) { this.statusCode = code; return this; },
    json(body) { this.body = body; return this; } };
}
test('a validation failure is reported as a client error', () => {
  const res = fakeRes();
  errorMiddleware(new ZodError([{ path: ['body', 'email'], message: 'Invalid email' }]), {}, res, () => {});
  assert.equal(res.statusCode, 400);
});
test('an unknown error is still a 500', () => {
  const res = fakeRes();
  errorMiddleware(new Error('db down'), {}, res, () => {});
  assert.equal(res.statusCode, 500);
});
```

Run it (first test fails: `actual: 500`). Then change `backend/src/middleware/error.middleware.ts` so a `ZodError` produces 400 with the issues in `details`.

*Hints:* `import { ZodError } from "zod";` and an `instanceof` branch before the `console.error` line. The stub makes the test's class *be* `ZodError` inside the vm.

**Check.** Before your change: `# pass 1`, `# fail 1`. After: `# pass 2`.

---

## Exercise 4 — The cancellation notice that cancels itself (medium)

**Goal.** Reproduce `CODE_REVIEW_GUIDE.md` finding 2 with a test, then fix it so the test passes.

Create `tests/practice-cancel.test.mjs`. The fake keeps one in-memory `notifications` array that both the transaction client and the notifications service operate on, with the same `PENDING → CANCELLED` semantics as `notifications.service.ts:37-47`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { fileURLToPath } from 'node:url';
import { loadTypeScript } from './helpers-load-typescript.mjs';

const AppointmentStatus = { REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED', CANCELLED: 'CANCELLED', COMPLETED: 'COMPLETED', NO_SHOW: 'NO_SHOW', RESCHEDULED: 'RESCHEDULED' };
const notifications = [];
const prisma = {
  $transaction: async (cb) => cb({
    appointment: { update: async (a) => ({ id: a.where.id, ...a.data }) },
    appointmentActivity: { create: async () => {} },
    auditEvent: { create: async () => {} },
    notification: {
      create: async ({ data }) => { notifications.push({ ...data, status: 'PENDING' }); },
      updateMany: async ({ where, data }) => {
        for (const n of notifications) if (n.appointmentId === where.appointmentId && n.status === where.status) n.status = data.status;
      },
    },
  }),
};
const notificationsService = {
  cancelFutureNotificationsForAppointment: async (id) => {
    for (const n of notifications) if (n.appointmentId === id && n.status === 'PENDING') n.status = 'CANCELLED';
  },
};
const { appointmentsService } = await loadTypeScript('backend/src/modules/appointments/appointments.service.ts', {
  root: fileURLToPath(new URL('..', import.meta.url)),
  stubs: {
    '@prisma/client': { AppointmentSource: {}, AppointmentStatus, Prisma: {},
      NotificationType: { APPOINTMENT_CANCELLED: 'APPOINTMENT_CANCELLED' },
      NotificationStatus: { PENDING: 'PENDING', CANCELLED: 'CANCELLED' } },
    '../../db/prisma.js': { prisma },
    '../../shared/utils/timezones.js': { assertValidTimezone() {}, convertLocalToUtc() { throw new Error('unexpected'); } },
    '../../shared/utils/dates.js': { nowUtc() { throw new Error('unexpected'); } },
    '../notifications/notifications.service.js': { notificationsService },
    './recurrence.service.js': { recurrenceService: {} },
    './appointments.repository.js': { appointmentsRepository: {
      getById: async (id) => ({ id, status: 'CONFIRMED', customer: { email: 'c@example.com' } }) } },
  },
});
test('cancellation notice survives cancel()', async () => {
  await appointmentsService.cancel({ id: 'appt-1', actorId: 'u1', reason: 'sick' });
  const notice = notifications.find((n) => n.type === 'APPOINTMENT_CANCELLED');
  assert.equal(notice.status, 'PENDING');
});
```

Run it: it fails with `actual: 'CANCELLED'`. Now fix `cancel` in `appointments.service.ts`.

*Hints:* the bulk cancel has to happen *before* the notice is inserted, and ideally inside the same transaction so it commits or rolls back with the status change. Watch the imports: if your fix adds `NotificationStatus` to the `@prisma/client` import, every other test that stubs `@prisma/client` for this file — including the completion suite — fails with `does not provide an export named 'NotificationStatus'` until its stub gains that key. Using the string literals `"PENDING"` / `"CANCELLED"`, as `recurrence.service.ts:175-181` already does, avoids widening the import. Apply the same reasoning to `reschedule` (no test required).

**Check.** Before the fix: `# fail 1` with `expected: 'PENDING'`, `actual: 'CANCELLED'`. After: `# pass 1`. `node --experimental-vm-modules --test tests/runtime-appointment-complete.test.mjs` still reports `# pass 5`.

---

## Exercise 5 — Give `markNoShow` the same guard (medium-hard)

**Goal.** Apply the completion pattern to a sibling method, test-first.

Create `tests/practice-no-show.test.mjs` with this harness and the two tests below, run it (both fail), then change `markNoShow` (`appointments.service.ts:343-371`) until both pass.

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { fileURLToPath } from 'node:url';
import { loadTypeScript } from './helpers-load-typescript.mjs';

const AppointmentStatus = { REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED', CANCELLED: 'CANCELLED', COMPLETED: 'COMPLETED', NO_SHOW: 'NO_SHOW', RESCHEDULED: 'RESCHEDULED' };
let failure = null;
const updates = [], activities = [];
const prisma = { $transaction: async cb => cb({
  appointment: { update: async args => { updates.push(args); if (failure) throw failure; return { id: args.where.id, ...args.data }; } },
  appointmentActivity: { create: async args => { activities.push(args); } },
  auditEvent: { create: async () => {} },
}) };
const { appointmentsService } = await loadTypeScript('backend/src/modules/appointments/appointments.service.ts', {
  root: fileURLToPath(new URL('..', import.meta.url)),
  stubs: {
    '@prisma/client': { AppointmentSource: {}, AppointmentStatus, NotificationType: {}, Prisma: {} },
    '../../db/prisma.js': { prisma },
    '../../shared/utils/timezones.js': { assertValidTimezone() {}, convertLocalToUtc() {} },
    '../../shared/utils/dates.js': { nowUtc() {} },
    '../notifications/notifications.service.js': { notificationsService: {} },
    './recurrence.service.js': { recurrenceService: {} },
    './appointments.repository.js': { appointmentsRepository: { getById: async id => ({ id, status: 'CONFIRMED' }) } },
  },
});
test('no-show only writes if the row is still in the status that was checked', async () => {
  updates.length = activities.length = 0; failure = null;
  await appointmentsService.markNoShow('appt-1', 'staff-1');
  assert.deepEqual({ ...updates[0].where }, { id: 'appt-1', status: 'CONFIRMED' });
});
test('a concurrent change becomes a 409 with no activity row', async () => {
  updates.length = activities.length = 0;
  failure = Object.assign(new Error('Record to update not found'), { code: 'P2025' });
  await assert.rejects(() => appointmentsService.markNoShow('appt-1', 'staff-1'), e => e.statusCode === 409);
  assert.equal(activities.length, 0);
});
```

*Hints:* copy the shape of `complete`, not just the `where`. Write a distinct message so logs tell the two apart.

Stretch: would you extract a helper (`updateIfStatus(tx, id, expected, data)`) now, or wait for a third caller? Write one paragraph either way.

**Check.** Before: `# fail 2`. After: `# pass 2`, and the completion suite still reports `# pass 5`.

---

## Exercise 6 — Watch two bookings both succeed (hard)

**Goal.** See why `book` needs a database-level guard, and design it.

Create `tests/practice-race.test.mjs`. The fake transaction buffers inserts until its callback finishes ("commit"), and its `findFirst` yields to the event loop after reading — the window READ COMMITTED leaves open between two concurrent transactions.

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { fileURLToPath } from 'node:url';
import { loadTypeScript } from './helpers-load-typescript.mjs';

// Just enough of a Luxon DateTime for book().
const dt = ms => ({ valueOf: () => ms, toJSDate: () => new Date(ms),
  plus: ({ minutes = 0, hours = 0 }) => dt(ms + (minutes + hours * 60) * 60000),
  minus: ({ minutes = 0, hours = 0 }) => dt(ms - (minutes + hours * 60) * 60000) });

const committed = [];
const tick = () => new Promise(r => setTimeout(r, 0));
const prisma = { $transaction: async cb => {
  const pending = [];
  const result = await cb({
    service: { findUnique: async () => ({ id: 'svc', isActive: true, durationMinutes: 60 }) },
    staffProfile: { findUnique: async () => ({ id: 'staff', isActive: true }) },
    staffService: { findUnique: async () => ({ id: 'ss' }) },
    appointment: {
      findFirst: async ({ where }) => {
        const hit = committed.find(a => a.staffId === where.staffId
          && a.startTimeUtc < where.startTimeUtc.lt && a.endTimeUtc > where.endTimeUtc.gt) ?? null;
        await tick();          // the other request runs here: after our read, before our commit
        return hit;
      },
      create: async ({ data }) => { const row = { id: `appt-${committed.length + pending.length + 1}`, ...data }; pending.push(row); return row; },
    },
    appointmentActivity: { create: async () => {} },
    auditEvent: { create: async () => {} },
    customerProfile: { findUnique: async () => ({ email: 'c@example.com' }) },
    notification: { createMany: async () => {} },
  });
  committed.push(...pending);  // commit
  return result;
} };
const { appointmentsService } = await loadTypeScript('backend/src/modules/appointments/appointments.service.ts', {
  root: fileURLToPath(new URL('..', import.meta.url)),
  stubs: {
    '@prisma/client': { AppointmentSource: {}, AppointmentStatus: { REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED' },
      NotificationType: { APPOINTMENT_CONFIRMATION: 'C', APPOINTMENT_REMINDER: 'R' }, Prisma: {} },
    '../../db/prisma.js': { prisma },
    '../../shared/utils/timezones.js': { assertValidTimezone() {}, convertLocalToUtc: () => dt(Date.parse('2030-01-01T15:00:00Z')) },
    '../../shared/utils/dates.js': { nowUtc: () => dt(Date.parse('2029-12-31T00:00:00Z')) },
    '../notifications/notifications.service.js': { notificationsService: {} },
    './recurrence.service.js': { recurrenceService: {} },
    './appointments.repository.js': { appointmentsRepository: {} },
  },
});
const input = { customerId: 'c1', staffId: 'staff', serviceId: 'svc', startTimeLocal: '2030-01-01T09:00:00', timezone: 'America/Chicago', source: 'CUSTOMER_PORTAL' };

test('two concurrent bookings for the same slot', async () => {
  const results = await Promise.allSettled([appointmentsService.book(input), appointmentsService.book({ ...input, customerId: 'c2' })]);
  console.log(results.map(r => r.status), 'committed rows:', committed.length);
  assert.equal(committed.length, 2);   // characterization: today both succeed
});
test('a later booking for the same slot is rejected', async () => {
  await assert.rejects(() => appointmentsService.book({ ...input, customerId: 'c3' }),
    e => e.code === 'APPOINTMENT_CONFLICT' && e.statusCode === 409);
});
```

Then, in writing:

1. Explain why adding `status` (or anything else) to a `where` clause cannot fix this the way it fixed `complete`.
2. Choose between an exclusion constraint, SERIALIZABLE + retry, and locking the staff row. For your choice, name the Prisma error the service would see and the HTTP status it should map to.

*Hints:* this fake models what the database *allows*, not what it always does — the test is deterministic only because `tick()` forces the interleaving. Note that the sequential case is already rejected.

**Check.** `# pass 2` and the log line `[ 'fulfilled', 'fulfilled' ] committed rows: 2`. Your written answers cover the points in the Exercise 6 rubric in 06.

---

## Exercise 7 — Write the security review (hard, reading)

**Goal.** Practise writing review comments a senior engineer would accept.

Without opening `CODE_REVIEW_GUIDE.md`, review `backend/src/modules/auth/` (routes, schemas, service, controller) and `appointments.routes.ts`. For each problem write: risk, evidence (file:line), smallest fix, and the test that would prove the fix.

*Hints:* look at what the public `register` endpoint accepts; look at what `login` returns; compare the minimum roles on the appointment routes with what a `CUSTOMER` should be allowed to touch.

**Check.** `grep -n "role" backend/src/modules/auth/auth.schemas.ts` prints the line your first comment should cite (line 9). Then compare your list with findings 1, 4 and 5 in `CODE_REVIEW_GUIDE.md`: you should have all three, each with a line number that matches.
