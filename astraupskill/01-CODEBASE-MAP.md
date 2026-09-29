# Codebase map for completion

The appointment route layer calls service methods through controllers and routes under [`backend/src/modules/appointments`](../backend/src/modules/appointments). The focus here is the service file, not the React hooks. `appointmentsService.complete(id, actorId)` calls `this.getById(id)`, which delegates to `appointmentsRepository.getById`; the returned object includes current status, customer, and service information. [`appointment.stateMachine.ts`](../backend/src/modules/appointments/appointment.stateMachine.ts) decides whether the observed status can become `COMPLETED`.

The transaction then updates the appointment, creates an `appointmentActivity` row, and calls `createAuditEvent`. The staged change is at the first write: the `where` object now contains both `id` and `appointment.status`. The accepted update returns `item`, which is returned from the transaction. An error with Prisma code `P2025` is translated to `AppError`, while other errors escape unchanged.

| Boundary | Responsibility | Evidence |
| --- | --- | --- |
| repository read | supply current appointment | `getById` |
| state machine | reject illegal status move | `appointment.stateMachine.ts` |
| conditional update | recheck observed status | `appointments.service.ts` |
| activity | explain appointment transition | transaction create |
| audit | record durable actor action | `audit.service.ts` |
| controller/error middleware | serialize `AppError` | `backend/src/middleware/error.middleware.ts` |

The runtime test at [`tests/runtime-appointment-complete.test.mjs`](../tests/runtime-appointment-complete.test.mjs) imports the real service through a VM loader and records update predicates and write counts. The snapshot lets a reviewer distinguish the original unconditional update from the new compare-and-set boundary. Keep `complete`, `cancel`, and `reschedule` conceptually separate: this task fixes completion only, even though other methods deserve independent state-race review.

The main navigation question is always “which status did policy inspect, and where is that status checked again?” That question leads directly to the changed line.
