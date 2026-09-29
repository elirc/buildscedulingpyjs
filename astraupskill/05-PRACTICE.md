# Practice exercises

Use [`backend/src/modules/appointments/appointments.service.ts`](../backend/src/modules/appointments/appointments.service.ts), [`backend/src/modules/appointments/appointment.stateMachine.ts`](../backend/src/modules/appointments/appointment.stateMachine.ts), and [`tests/runtime-appointment-complete.test.mjs`](../tests/runtime-appointment-complete.test.mjs).

**Exercise 1, 2 points.** Identify the two fields in the completion update predicate and explain the role of each.

**Exercise 2, 3 points.** The read returns `CONFIRMED`, the update returns `COMPLETED`, and no error occurs. Predict activity writes, audit writes, and returned status.

**Exercise 3, 3 points.** The update throws `{code: "P2025"}`. Predict the `AppError` code/status and every write count.

**Exercise 4, 3 points.** The read returns `CANCELLED`. Which function rejects, and why should the transaction callback remain untouched?

**Exercise 5, 4 points.** Design a test for an ordinary `Error("database unavailable")`. Explain why preserving its identity matters to operations.

**Exercise 6, 5 points.** Plan a live integration test racing cancellation and completion from `CONFIRMED`. Include final appointment status, activity count, audit count, and the expected 409 response. Name the test seam required for notifications if the completion path later gains one.

Score yourself on exact predicate 2, side effects 5, state policy 3, failure taxonomy 4, and integration limits 6. Write concrete expected values before reading solutions.

As a design extension, explain why silently retrying completion after a conflict is unsafe: a cancellation may be intentional, and the next legal transition may differ from the original request.

For a code review exercise, write the smallest assertion that proves there was no second read after a successful update. Then explain why returning the committed `item` is safer than querying by id again: another writer could alter the appointment between commit and reread, making the audit explanation disagree with the accepted mutation.
