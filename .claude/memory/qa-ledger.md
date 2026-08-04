---
name: QA Coverage Ledger
description: Where ledger files live, who writes them, what each contains. Agents read/write JSON directly — no Node CLI.
type: convention
paths:
  - 'adoptions/**'
  - 'tests/qa-sessions/**'
---

# Coverage Ledger — How Agents Use It

The kit remembers what it tested in `adoptions/<project>/ledger/`. Plain JSON, no database, no Node runtime. Agents read and write the files directly via the `Read` / `Write` / `Edit` tools.

Full schema lives in `docs/ledger-format.md`. This file is the operational quick-reference for agents.

## Where things live

```
adoptions/<project>/ledger/
├── tickets/<TICKET-ID>.json         ← per ticket session result
├── regression/REG-<MODULE>-NNN.json ← per regression flow
├── modules.json                      ← module ↔ route / endpoint / Testomat suite
└── _index.json                       ← rollup (regenerated on every write)
```

## Who writes what

| File | Writer | Trigger |
|------|--------|---------|
| `tickets/<TICKET-ID>.json` | `qa-manual-tester` | End of `/test-feature` Phase 6 (after report served) |
| `tickets/<TICKET-ID>__retest-N.json` | `qa-manual-tester` | Re-test of an existing ticket; never overwrite the original |
| `regression/REG-*.json` (create) | `/regression freeze` skill | User runs `/regression freeze <ticket>` |
| `regression/REG-*.json` (update) | `qa-manual-tester` kind=regression | After regression run; updates `last_run`, `last_result`, `consecutive_passes` |
| `modules.json` | `/domain-pack-bootstrap` (initial), `qa-manual-tester` (additive) | Bootstrap creates skeleton; sessions add observed routes / endpoints |
| `_index.json` | Any writer | Must regenerate immediately after any ticket or regression write |

## Read paths (no permission needed)

Any agent or skill can read the ledger to answer questions like:
- Which modules has this ticket area touched before?
- What regression candidates exist for module X?
- When was a flow last passing?
- Which flows are blocked by which open Jira bugs?

The recommended read pattern: load `_index.json` first for fast aggregate answers; drill into individual entries only if needed.

## Conventions agents must follow

- **Never overwrite a ticket entry.** Re-tests use `<TICKET-ID>__retest-<N>.json` (1, 2, 3...).
- **Always regenerate `_index.json`** after writing a ticket or regression entry. Read every file under `tickets/` and `regression/`, aggregate, write the index.
- **Edit a regression entry → reset `consecutive_passes` to 0.** Any structural edit invalidates the green streak.
- **Bug blocks a regression flow → set `blocked_by_bug: <JIRA-ID>`.** That flow is excluded from `/regression run` until the bug closes.
- **Module names match `modules.json` keys.** New module observed during a session → add to `modules.json` (with `status: active`, empty `routes`/`endpoints` if unknown yet).

## What lives outside the ledger

- The HTML report and screenshots → `tests/qa-sessions/<kind>/<id>/`, not in the ledger
- Bug content → Jira (ledger only stores the Jira-ID reference)
- Test case definitions → Testomat (ledger only stores the suite ID in `modules.json`)

The ledger is metadata about what happened, not a copy of every artifact.
