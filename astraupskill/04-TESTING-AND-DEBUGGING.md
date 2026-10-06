# Testing and debugging with the real-source loader

## How the loader works

`tests/helpers-load-typescript.mjs` exports `loadTypeScript(file, { root, stubs, globals })`:

1. It reads the `.ts` file and strips types with Node's built-in `stripTypeScriptTypes` (no TypeScript install).
2. It evaluates the result as an ES module inside a fresh `vm` context.
3. For every `import`, it resolves in this order: an exact key in `stubs` → a few `node:` builtins → `@/` alias → relative path (loaded as real source) → otherwise **throws** `Unstubbed external dependency`.
4. `globals` lets you replace `Date`, `console`, etc. inside that context.

The stub keys are the **import specifiers exactly as written in the file under test** — `'../../db/prisma.js'`, not a resolved path. Open the file's import list and copy them.

## The stub-and-record pattern

From `tests/runtime-appointment-complete.test.mjs`:

```js
const prisma = { $transaction: async callback => {
  transactions++;
  return callback({
    appointment: { update: async args => {
      updates.push(args);
      if (failure) throw failure;
      return { ...appointment, ...args.data };
    } },
    appointmentActivity: { create: async args => { activities.push(args); } },
    auditEvent: { create: async args => { audits.push(args); } }
  });
} };
```

Each fake method **records its arguments** and can be told to fail. Assertions then target the exact `where` the service sent (`{ id: 'appt-1', status: 'CONFIRMED' }`), how many side-effect writes happened, and which error escaped. A fixed `Date` subclass passed through `globals` makes `completedAt` deterministic.

Two details that will bite you:

- Objects created inside the `vm` context have a different `Object.prototype`. `assert.deepEqual` on them can fail even when they look equal; the existing test round-trips through `JSON.parse(JSON.stringify(...))`, and spreading (`{ ...obj }`, `[...arr]`) works too.
- Stubs that throw on use (`convertLocalToUtc: () => { throw new Error('Unexpected timezone conversion'); }`) are assertions in disguise: they prove the code path never touched that collaborator.

## Debugging a failing case

Work outside-in and stop at the first surprise:

1. Did the read happen? (`reads === 1`)
2. Did the policy pass or throw? (`transactions === 0` means it threw before the transaction.)
3. What was the update predicate? (`updates[0].where`)
4. What did the update return or throw?
5. How many activity and audit writes followed?

| Symptom | Suspect | Check |
| --- | --- | --- |
| stale completion still creates an activity row | an insert moved above the guarded update | order of calls inside the `$transaction` callback |
| conflict surfaces as 500 | `P2025` not mapped | the `catch` condition |
| outage surfaces as 409 | `catch` maps too broadly | an unrelated `Error` must be rethrown by identity |
| illegal status reaches Prisma | state check moved inside or after the transaction | `transactions` counter |
| `Unstubbed external dependency: luxon` | the code path reaches a module you did not expect | either stub it or ask why this path needs it |

## What this cannot tell you

Whether Postgres actually raises `P2025` for this filter, whether a failed audit insert rolls back the update, and whether two real connections interleave the way your fake does. Those need a test database; write them down as follow-ups rather than claiming them.
