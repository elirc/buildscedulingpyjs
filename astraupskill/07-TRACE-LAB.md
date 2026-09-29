# Trace lab: completion outcomes

Trace [`appointmentsService.complete`](../backend/src/modules/appointments/appointments.service.ts) through four outcomes.

| Step | Success | Stale conflict | Invalid state | Database failure |
| --- | --- | --- | --- | --- |
| repository read | `CONFIRMED` | `CONFIRMED` | `CANCELLED` | `CONFIRMED` |
| state check | passes | passes | throws 400 | passes |
| update where | id + `CONFIRMED` | id + `CONFIRMED` | never reached | id + `CONFIRMED` |
| update result | `COMPLETED` | `P2025` | never reached | ordinary Error |
| activity | one | zero | zero | zero |
| audit | one | zero | zero | zero |
| outcome | committed item | 409 AppError | transition error | original error |

The trace shows why the status predicate belongs on the write. The state machine can only evaluate the object returned by the first read. The database predicate checks whether that observation is still true when the update executes. If it is false, the transaction callback throws before its record creation calls.

Change the read to `NO_SHOW`: the policy rejects and no persistence method should be called. Change the update to throw a non-P2025 error: the service must not disguise it as a user conflict. Change the accepted row to include a new `completedAt`; the returned DTO is the transaction result, so callers see the accepted completion. The fixture executes cancelled and already-completed policy rejection plus exact timestamp and payload checks. NO_SHOW in this paragraph is a proposed trace, not an additional executed case. It also exercises missing-record rejection before entering a transaction. Repeat the trace against a live database later to validate extended unique support.
