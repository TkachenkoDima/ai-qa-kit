# Coverage Ledger

The kit's memory of what was tested: per-ticket records, regression flows, module map.

**No code lives here.** The ledger is plain JSON files written/read directly by agents and skills via the `Read` / `Write` / `Edit` tools. Per kit philosophy: the kit is Markdown/YAML/JSON only, no Node runtime.

## Full spec

See [../../../docs/ledger-format.md](../../../docs/ledger-format.md) (schemas, write triggers) and [../../../docs/regression-workflow.md](../../../docs/regression-workflow.md) (regression lifecycle).

## Files in this directory

- `README.md` — this file. Convention reference for agents that need to understand the ledger but don't ship code.

That's it. There's no `package.json`, no `src/`, no CLI. The directory exists as a stable location for `docs/ledger-format.md` cross-references and for future helpers (e.g. a schema-validation script) if ever needed.

## Storage location (per adopting project)

```
adoptions/<project-name>/ledger/
├── tickets/<TICKET-ID>.json         ← written at end of /test-feature
├── regression/REG-<MODULE>-NNN.json ← written by /regression freeze
├── modules.json                      ← written by /domain-pack-bootstrap
└── _index.json                       ← auto-regenerated on every write
```

Plain JSON. Diffable, mergeable, readable. No database. The per-project `adoptions/<...>/` directory is gitignored at the kit level — back it up via your team's preferred channel.

## Who writes what

| File | Writer |
|------|--------|
| `tickets/<TICKET-ID>.json` | `qa-manual-tester` agent at end of Phase 6 |
| `regression/REG-*.json` | `/regression freeze` (creates) and `qa-manual-tester` kind=regression (updates result/counter) |
| `modules.json` | `/domain-pack-bootstrap` (initial), `qa-manual-tester` (adds observed routes/endpoints as it learns) |
| `_index.json` | Any agent that writes a ticket or regression entry must regenerate the index right after |

Read paths are wide open — any skill that needs to answer "what was tested in module X" reads the ledger directly.
