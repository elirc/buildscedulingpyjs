# Codebase map

## One request, every layer

Take `POST /api/appointments/:id/complete` with a staff token.

| Step | File | What happens |
| --- | --- | --- |
| 1 | `backend/src/app.ts:20-48` | Express middleware chain; `authMiddleware` decodes the Bearer token into `req.user` (never rejects) |
| 2 | `backend/src/modules/appointments/appointments.routes.ts:23` | `requireRole(Role.STAFF)` → 401 if no user, 403 if the role is below `STAFF`; then `validate(appointmentIdSchema)` |
| 3 | `appointments.controller.ts` `complete` | calls `appointmentsService.complete(req.params.id, req.user?.id)` and responds `{ appointment }` |
| 4 | `appointments.service.ts:304-341` | read → state check → transaction (guarded update, activity, audit) |
| 5 | `appointments.repository.ts:32-47` | `getById` returns the row with customer, staff, service, notifications, and activities (newest first) |
| 6 | `appointment.stateMachine.ts:13-21` | `assertValidAppointmentTransition` throws `400 INVALID_APPOINTMENT_STATUS_TRANSITION` |
| 7 | `modules/audit/audit.service.ts` | `createAuditEvent(tx, …)` writes through whichever client it is given — here the transaction client |
| 8 | `middleware/error.middleware.ts:5-21` | an `AppError` becomes `{ error: { code, message, details } }` with its status; anything else becomes 500 |

## The appointment module

| File | Role | Worth reading for |
| --- | --- | --- |
| `appointments.service.ts` | all lifecycle methods | the four update methods side by side (`cancel` 162, `reschedule` 214, `complete` 304, `markNoShow` 343) — only one has a status predicate |
| `appointment.stateMachine.ts` | transition table | `RESCHEDULED` is in the table but never written |
| `conflictDetection.service.ts` | `overlaps()` | the half-open interval rule |
| `recurrence.service.ts` | series creation and cancellation | local-time stepping; all-or-nothing transaction |
| `appointments.repository.ts` | reads and `findConflict` | `findConflict` excludes the appointment being rescheduled |
| `appointments.schemas.ts` | Zod request shapes | what the API will accept |

## Neighbours you will touch in the exercises

| File | Why |
| --- | --- |
| `modules/notifications/notifications.service.ts` | `cancelFutureNotificationsForAppointment` (37-47) is called by `cancel` and `reschedule` |
| `modules/availability/slotGeneration.service.ts` | the read side of booking; takes `prisma` as a parameter, so it is easy to fake |
| `middleware/validate.middleware.ts` | forwards `ZodError` to the error middleware |
| `tests/helpers-load-typescript.mjs` | loads real `.ts` with stubbed imports — your test harness |

## The navigation question

For any write, ask: **which status did the policy inspect, and where is that status checked again?** In `complete` the answer is "line 306, then again in the database at line 311". In `cancel`, `reschedule`, and `markNoShow` the answer is "nowhere" — which is what Exercise 5 is about.
