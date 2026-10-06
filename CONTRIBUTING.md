# Contributing

- Keep controllers thin: read `req`, call one service method, write the response.
- Put Zod request schemas beside their module (`*.schemas.ts`) and attach them with `validate(...)` in the route.
- Throw `AppError(code, status, message?)` for anything the client can fix; let infrastructure errors propagate unchanged.
- Use the Luxon helpers in `backend/src/shared/utils/timezones.ts` instead of raw `Date` arithmetic. Expand recurring rules in local time, convert to UTC last.
- Any change that touches time, authorization, or status transitions needs a test. If you cannot run Vitest, add a `node:test` file under `tests/` using `tests/helpers-load-typescript.mjs` (see [TESTING_GUIDE.md](TESTING_GUIDE.md)) and run it with `node --experimental-vm-modules --test tests/<file>.test.mjs`.
- Before review, walk the checklist in [CODE_REVIEW_GUIDE.md](CODE_REVIEW_GUIDE.md).
