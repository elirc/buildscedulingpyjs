# Trace lab

Fill each table from the code before looking at the answer column. Then run the matching test and compare.

## Lab A — `complete` (`appointments.service.ts:304-341`)

| Step | Success | Stale conflict | Invalid state | Database failure |
| --- | --- | --- | --- | --- |
| repository read | `CONFIRMED` | `CONFIRMED` | `CANCELLED` | `CONFIRMED` |
| state check (`:306`) | passes | passes | throws 400 | passes |
| transaction entered | yes | yes | **no** | yes |
| update `where` | id + `CONFIRMED` | id + `CONFIRMED` | — | id + `CONFIRMED` |
| update result | row with `COMPLETED` | throws `P2025` | — | throws ordinary `Error` |
| activity rows | 1 | 0 | 0 | 0 |
| audit rows | 1 | 0 | 0 | 0 |
| outcome | committed row returned | `409 APPOINTMENT_STATUS_CHANGED` | `400 INVALID_APPOINTMENT_STATUS_TRANSITION` | original error, rethrown |

All four columns plus a missing-record case (`404 APPOINTMENT_NOT_FOUND`, transaction never entered) are executed by `tests/runtime-appointment-complete.test.mjs`.

**Variations to trace on paper.** Read returns `NO_SHOW`: the policy rejects exactly as for `CANCELLED` (terminal state; not an executed case). Read returns `RESCHEDULED`: the policy rejects too — `RESCHEDULED -> COMPLETED` is not in the table — though no code writes that status today.

## Lab B — `cancel` and its notifications (`:162-212`)

Start: an appointment booked through `book`, so it has three notifications — confirmation, T-24h reminder, T-1h reminder. Assume the sweep has not sent any yet, so all three are `PENDING`.

| After step | Appointment | Confirmation | Reminder 24h | Reminder 1h | Cancellation notice |
| --- | --- | --- | --- | --- | --- |
| state check (`:168`) | `CONFIRMED` | PENDING | PENDING | PENDING | — |
| update (`:171-178`) | `CANCELLED` (uncommitted) | PENDING | PENDING | PENDING | — |
| notice insert (`:197-204`) | `CANCELLED` (uncommitted) | PENDING | PENDING | PENDING | PENDING |
| commit | `CANCELLED` | PENDING | PENDING | PENDING | PENDING |
| `cancelFutureNotificationsForAppointment` (`:209`) | `CANCELLED` | CANCELLED | CANCELLED | CANCELLED | **CANCELLED** |

The last row is the bug in Exercise 4. Two more questions to answer from the table:

1. If the process crashes between "commit" and the last row, which notifications will the worker send for a cancelled appointment? (All three original ones; `processNotification` only skips rows whose status is `CANCELLED`, `notifications.service.ts:67-69`.)
2. After your Exercise 4 fix, rewrite the table. The sweep and the notice insert both move before "commit", and the last row disappears.

## Lab C — `reschedule` (`:214-302`)

Trace it yourself with the same columns as Lab B plus "new reminder 24h / 1h". Mark which steps are outside any transaction (the conflict check at `:227-236`, the bulk cancel at `:282`, the reminder insert at `:284-299`) and, for each, write one sentence on what goes wrong if the process stops right after it.
