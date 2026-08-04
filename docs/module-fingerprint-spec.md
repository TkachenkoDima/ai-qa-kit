# Module Fingerprint — Spec (L5 memory layer, not yet implemented)

> **Status:** Specification — not yet implemented.
>
> **Depends on:** coverage ledger lib being implemented first.

## Purpose

Give the kit a memory of **what each module looked like, behaved like, and rendered as** at the last test run. Detect drift between runs automatically.

Without this, AI starts from scratch every session — even when it tested the same module yesterday. With this, AI can say: "the orders page has 3 new buttons since last week — relevant to this ticket?"

This is the L5 memory layer. L1-L4 already exist or have specs:

| Layer | What | Status |
|------|------|--------|
| L1 — Discipline | Feedback rules, dos/don'ts | Implemented — `.claude/memory/` |
| L2 — Domain knowledge | Glossary, journeys, edge-cases | Implemented — `domain-pack/` |
| L3 — Test history | Coverage ledger per ticket | Spec only — see `ledger-format.md` |
| L4 — Empirical errors | `hallucination-prone.md` | Implemented — `domain-pack/hallucination-prone.md` |
| **L5 — Module state** | **Module fingerprints** | **Spec only — this document** |

## What's captured

Per module (as defined in `qa-config.yml`), one fingerprint file:

`adoptions/<project>/memory/modules/<module-name>.json`

```jsonc
{
  "module": "orders",
  "last_observed": "2026-06-15T14:30:00Z",
  "observation_count": 47,
  "fingerprint_version": 1,

  "ui_signature": {
    "key_elements": [
      {
        "selector": "[data-testid='order-list']",
        "first_seen": "2026-04-01",
        "stable_since": "2026-04-01",
        "observation_count": 47,
        "missing_count": 0,
        "fallback_selectors": ["table.orders-table"]
      },
      {
        "selector": "[data-testid='cancel-btn']",
        "first_seen": "2026-05-12",
        "stable_since": "2026-05-12",
        "observation_count": 35,
        "missing_count": 0
      },
      {
        "selector": "button:has-text('Sort')",
        "first_seen": "2026-04-15",
        "stable_since": "2026-04-15",
        "observation_count": 30,
        "missing_count": 2,
        "last_missing": "2026-06-10",
        "stability_score": 0.93
      }
    ],
    "structural_summary": {
      "page_routes_observed": ["/orders", "/orders/:id"],
      "table_columns": ["ID", "Date", "Status", "Amount", "Actions"],
      "header_action_count": 3,
      "filter_count": 4,
      "tab_labels": ["All", "Active", "Cancelled", "Completed"]
    }
  },

  "network_signature": {
    "endpoints_observed": [
      {
        "method": "GET",
        "url_pattern": "/orders",
        "observation_count": 47,
        "avg_response_ms": 230,
        "p95_response_ms": 450,
        "typical_status": 200,
        "response_shape_hash": "sha1:..."
      },
      {
        "method": "POST",
        "url_pattern": "/orders/:id/cancel",
        "observation_count": 18,
        "avg_response_ms": 450,
        "typical_status": 200
      }
    ]
  },

  "behavioral_baselines": {
    "avg_flow_runtime_minutes": 4.2,
    "p95_flow_runtime_minutes": 7.8,
    "typical_console_warnings_count": 1,
    "typical_console_errors_count": 0,
    "typical_network_requests_count": 12
  },

  "recent_changes": [
    {
      "detected_at": "2026-06-10T10:00:00Z",
      "type": "structure_drift",
      "severity": "low",
      "description": "Header had 2 action buttons, now has 3. New button text: 'Export'.",
      "resolved": true,
      "resolution": "Added to ledger as new feature (PROJ-1789)"
    }
  ],

  "open_anomalies": [
    {
      "detected_at": "2026-06-14T09:15:00Z",
      "type": "selector_missing",
      "severity": "medium",
      "description": "button:has-text('Sort') not found — 3rd time in a week",
      "status": "monitoring",
      "suggested_action": "rename or switch to data-testid selector"
    }
  ]
}
```

## How it's collected

After every `/test-feature <ticket>` run, a post-run hook aggregates:

- **From `browser_snapshot` calls**: extract key selectors (any element with `data-testid`, any button with text, any input with name)
- **From `browser_network_requests`**: extract endpoint URL patterns, methods, status codes, response timings
- **From `browser_console_messages`**: count warnings and errors
- **From the run log**: total runtime per flow

The aggregated signature is then **diffed against the existing fingerprint**:

```
Old fingerprint:                      New fingerprint:
  header_action_count: 2                header_action_count: 3
  ⇒ structure_drift detected
  
Old fingerprint:                      New fingerprint:
  "[data-testid='cancel-btn']":         "[data-testid='cancel-btn']":
    observation_count: 35                 observation_count: 36
    missing_count: 0                      missing_count: 0
  ⇒ no change
  
Old fingerprint:                      New fingerprint:
  "button:has-text('Sort')":            "button:has-text('Sort')":
    observation_count: 30                 — not observed in this run
    missing_count: 2
  ⇒ selector_missing event recorded (missing_count = 3)
```

Detected changes are:
- Saved to `recent_changes[]` (resolved=false initially)
- Surfaced in chat at the START of the next session on that module
- Linked to ticket if QA confirms "yes, this is from PROJ-XXXX"

## How AI uses it

At the start of every `/test-feature` or `/regression run` involving a module:

1. Load the module's fingerprint
2. Compare key selectors against current page
3. If significant diff: flag in chat BEFORE running tests
4. After run: update fingerprint

When the kit detects significant drift since the last fingerprint (new/missing controls, deleted selectors, latency shifts), it surfaces the change list before executing the matrix and waits for the QA to either investigate or `proceed`.

## Change severity classification

| Severity | Examples | Action |
|----------|----------|--------|
| **info** | New selector observed (additive) | Note in `recent_changes`, no chat alert |
| **low** | New button / new column / new endpoint | Surface in next session, ask "related to current ticket?" |
| **medium** | Selector intermittently missing, response time +50% | Flag in chat, suggest investigation |
| **high** | Critical selector consistently missing, response 5xx | Block testing, demand resolution |

## Resolution mechanics

When AI surfaces a change, QA picks one of:

- **`investigate`** — AI navigates the module and confirms what happened
- **`ignore — known`** — change is intentional, marked resolved with note
- **`ignore — flaky`** — known flake, mark resolved
- **`open a ticket`** — change is a bug → file in Jira
- **`update fingerprint`** — accept new state as the new baseline

Resolved changes move to `recent_changes[].resolved = true`. Unresolved changes accumulate in `open_anomalies[]` and surface every session until handled.

## What it does NOT do

- **Does not auto-fix anything** — only detects + reports
- **Does not predict future failures** — only flags drift
- **Does not replace regression** — fingerprint catches structural drift, regression catches behavioral drift
- **Does not work without ledger** — requires coverage ledger to know which modules to track
- **Does not version-control product itself** — only AI's observation of it

## Privacy / data hygiene

Fingerprints don't contain user data — only structural signatures (selectors, URL patterns, counts). Safe to commit to project repo if team prefers.

If something sensitive is captured accidentally (e.g. user email rendered into a snapshot used as fingerprint key), kit applies regex scrubbing in post-processing:

```
emails    → "<email>"
phone     → "<phone>"
SSN-like  → "<ssn>"
credit    → "<card>"
```

This is opt-out per project via `qa-config.yml`:

```yaml
fingerprint:
  scrubbing: strict          # strict | basic | off
  exclude_modules: []        # modules where fingerprint is disabled
```

## Effort to implement

| Component | Effort |
|-----------|--------|
| Fingerprint JSON schema + validation | 1 day |
| Collection hook in `/test-feature` end | 3-5 days |
| Diff engine + change classification | 3-5 days |
| Chat surfacing at session start | 1-2 days |
| Resolution UI (commands in chat) | 1-2 days |
| Scrubbing layer | 1 day |
| Tests + fixtures | 2-3 days |
| **Total** | **~2-3 weeks part-time** |

## Open design questions

1. **Granularity**: per-module fingerprint, or per-page? Per-module is simpler; per-page captures more drift.
2. **Retention**: how long to keep `recent_changes[]` history? Default: 90 days. Rotated entries archive to `_archive/`.
3. **Cross-environment**: separate fingerprint per env (DEV vs STAGE)? Yes, because DEV often diverges. `memory/modules/<module>/<env>.json`.
4. **Cross-project**: should fingerprints across adopting projects be aggregated to spot industry patterns? **No** — privacy and scope concerns.

## See also

- [ledger-format.md](./ledger-format.md) — depends on coverage ledger
- [regression-workflow.md](./regression-workflow.md) — how fingerprints feed into regression decisions
