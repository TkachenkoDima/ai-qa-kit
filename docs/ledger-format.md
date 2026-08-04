# Coverage Ledger — Format Specification

The coverage ledger is the kit's memory: which tickets were tested, which modules they touched, which evidence was produced, and which flows became regression entries.

**Implementation note:** the ledger is agent-driven JSON. There is no CLI binary. `qa-manual-tester`, `/regression`, and `/domain-pack-bootstrap` read and write these files directly via the `Read` / `Write` / `Edit` tools. The kit stays Markdown/YAML/JSON only — no Node runtime, no `npm install`.

## Storage location

Per project:
```
adoptions/<project-name>/ledger/
├── tickets/                ← one file per tested ticket
│   ├── PROJ-1234.json
│   └── PROJ-1235.json
├── regression/             ← one file per regression flow
│   ├── REG-MY-MODULE-001.json
│   └── REG-MY-MODULE-002.json
├── modules.json            ← module ↔ route/endpoint map
└── _index.json             ← rollup index (regenerated on every ledger write)
```

The `adoptions/` directory is gitignored at the kit level. Per-project backup is the team's responsibility.

## Ticket entry format

```jsonc
{
  "ticket": "PROJ-1234",
  "title": "Add date filter to my-module list",
  "tested_at": "2026-05-26T14:32:11Z",
  "tester": "ai-qa-manual-tester",
  "duration_minutes": 18,
  "modules": ["my-module", "filter-bar"],
  "ac_results": [
    {
      "ac": "AC1",
      "outcome": "pass",
      "evidence": ["snap-001", "snap-003", "network-001"],
      "structured_claim": "after click on Apply (action #14), snapshot #15 contains 3 rows, network log entry #14 shows GET /items?date_from=... → 200"
    },
    {
      "ac": "AC2",
      "outcome": "fail",
      "bug": "PROJ-1235",
      "evidence": ["snap-014", "network-014", "console-014"],
      "structured_claim": "after fill 'Date from' with invalid format (action #21), snapshot #22 shows generic error instead of expected 'Invalid date' message"
    }
  ],
  "matrix_size": 47,
  "regression_candidates_picked": [
    {"from": "PROJ-1201", "spec": "my-module-smoke", "outcome": "pass"},
    {"from": "PROJ-1180", "spec": "date-validation", "outcome": "pass"}
  ],
  "frozen_specs": [],
  "report_path": "tests/qa-sessions/PROJ-1234/2026-05-26T11-12/report.html",
  "session_folder": "tests/qa-sessions/PROJ-1234/2026-05-26T11-12"
}
```

**Field notes:**

- `modules` — names from `modules.json`. AI annotates from spec analysis + network log; QA confirms.
- `ac_results[].evidence` — IDs of snapshots/network/console entries in the raw run log (same IDs as appear in `runlog.json`).
- `structured_claim` — structured assertion phrasing required. The agent rejects free prose like "filter works correctly".
- `regression_candidates_picked` — entries from existing `regression/` ledger that were re-run as part of this ticket's matrix.
- `frozen_specs` — list of regression entry IDs created from this ticket (initially empty; populated if QA freezes flows via `/regression freeze`).

## Regression entry format

See [regression-workflow.md](./regression-workflow.md) for full anatomy. Brief schema:

```jsonc
{
  "id": "REG-<MODULE>-NNN",
  "title": "short human-readable name",
  "module": "module-name",
  "criticality": "low|medium|high|critical",
  "source_ticket": "PROJ-XXXX",
  "created_at": "ISO 8601",
  "last_run": "ISO 8601",
  "last_result": "pass|fail|blocked|skipped",
  "consecutive_passes": <int>,

  "preconditions": {
    "user_role": "<role>",
    "user_state": "<plain English description>",
    "fixture_user": "<email or id>",
    "url": "<starting URL>"
  },

  "steps": [
    {
      "action": "<plain English action>",
      "verify": "<plain English expected state>",
      "evidence": ["snapshot", "url-match", "element-visible:<sel>", "network:<METHOD> <URL>:<STATUS>", "value-match", "row-assertion:<rule>"]
    }
  ],

  "negative_signals": [
    "<plain English signal that means fail>"
  ],

  "expected_runtime_minutes": <int>,
  "blocked_by_bug": "<JIRA-ID>" | null
}
```

The template lives at `kit/templates/ledger-entry.template.json`. `/regression freeze` copies and fills it.

## Modules map format

```jsonc
{
  "authentication": {
    "routes": ["/login", "/register", "/forgot-password"],
    "endpoints": ["POST /auth/*"],
    "owner_team": "platform",
    "testomat_suite": "S-101",
    "status": "active"
  },
  "my-module": {
    "routes": ["/my-module", "/my-module/:id"],
    "endpoints": ["GET /items", "POST /items"],
    "owner_team": "my-team",
    "testomat_suite": "S-201",
    "status": "active"
  },
  "legacy-thing": {
    "routes": ["/old"],
    "status": "deprecated"
  }
}
```

`status: deprecated` modules are excluded from regression candidate suggestions automatically. `routes` and `endpoints` may be empty arrays initially; they fill in as `/test-feature` sessions observe network traffic.

## Index file (auto-regenerated)

```jsonc
{
  "generated_at": "ISO 8601",
  "totals": {
    "tickets_tested": 47,
    "regression_entries": 23,
    "regression_active": 21,
    "regression_blocked": 2,
    "modules_active": 12,
    "modules_deprecated": 1
  },
  "by_module": {
    "my-module": {
      "tickets_tested": 8,
      "regression_entries": 5,
      "last_tested_at": "ISO 8601"
    }
  },
  "stale_tickets": ["PROJ-1100"],
  "blocked_regression": [
    {"id": "REG-MY-MODULE-007", "blocked_by": "PROJ-2050"}
  ]
}
```

Regenerated by the agent whenever it writes a ticket or regression entry. Implementation: read all `tickets/*.json` and `regression/*.json`, aggregate, write `_index.json`.

## Expiry policy

Configurable per-project in `qa-config.yml`:

```yaml
regression_policy:
  expiry_days: 30                 # ledger entries older than this skip auto-suggestion
  freeze_trigger: manual          # manual | auto-on-pass
  critical_modules: [authentication, payments]  # always suggested
  stale_warning_days: 60          # warn QA about entries not re-run
```

## How agents interact with the ledger

| Trigger | Agent / skill | Operation |
|---------|---------------|-----------|
| End of `/test-feature` Phase 6 | `qa-manual-tester` | Write `tickets/<TICKET-ID>.json` from session results |
| `/regression freeze <ticket>` | `regression` skill | Read ticket entry, ask user which PASS cases to freeze, write `regression/REG-<MODULE>-NNN.json` |
| `/regression run <target>` | `qa-manual-tester` (kind=regression) | Read regression entries, walk steps, update `last_run` / `last_result` / `consecutive_passes` |
| `/regression list [module]` | `regression` skill | Read all regression entries, render table |
| `/regression edit <flow-id>` | `regression` skill | Read entry, accept plain-English edit, save with `consecutive_passes` reset |
| `/domain-pack-bootstrap` | bootstrap skill | Write initial `modules.json` from Testomat root suites |

All writes also trigger an `_index.json` regeneration.

## What the ledger is NOT

- Not a test management system (Testomat owns that)
- Not a bug tracker (Jira owns that)
- Not a CI artifact store (project's CI handles that)
- Not analytics (rollup index is minimal; no time-series, no charts)

The ledger is **kit-local memory** of what was tested. It answers one question: "If we test ticket X now, what regression candidates from history should we also re-run?"
