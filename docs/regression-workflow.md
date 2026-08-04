# AI-Driven Regression Workflow (no autotests)

How regression works in this kit without writing `.spec.ts` files.

## The core idea

Regression test = **structured ledger entry** (JSON in repo), not code.
AI re-executes it via Playwright MCP whenever asked.
Manual QA can edit it in plain English.

```
Traditional autotest model:
  Manual run → developer writes .spec.ts → CI runs nightly → fails → developer fixes

This kit's model:
  Manual run → QA marks as regression → ledger entry created → 
  AI re-runs on demand → fail surfaces to QA → QA decides (bug/UI change/flake)
```

## Anatomy of a regression-flow entry

```jsonc
{
  "id": "REG-MY-MODULE-001",
  "title": "Filter list by date range",
  "module": "my-module",
  "criticality": "high",
  "source_ticket": "PROJ-1234",
  "created_at": "2026-05-26T10:00:00Z",
  "last_run": "2026-05-26T22:10:00Z",
  "last_result": "pass",
  "consecutive_passes": 12,

  "preconditions": {
    "user_role": "main",
    "user_state": "logged in, has ≥ 5 items in last 30 days",
    "fixture_user": "test-user-a@example.com",
    "url": "https://dev.example.com/my-module"
  },

  "steps": [
    {
      "action": "navigate to /my-module",
      "verify": "table with items is visible",
      "evidence": ["snapshot", "url-match"]
    },
    {
      "action": "click button 'Filters'",
      "verify": "filter modal opens, date range fields visible",
      "evidence": ["snapshot", "element-visible:modal"]
    },
    {
      "action": "fill 'Date from' with current date minus 30 days",
      "verify": "input shows the date in DD/MM/YYYY format",
      "evidence": ["snapshot", "value-match"]
    },
    {
      "action": "click button 'Apply'",
      "verify": "modal closes, table reloads, every visible row has date >= filter date",
      "evidence": [
        "snapshot",
        "network:GET /items?date_from=*:200",
        "row-assertion:every-row-date-gte-filter"
      ]
    }
  ],

  "negative_signals": [
    "console errors of severity >= warn",
    "network 4xx or 5xx responses",
    "table shows rows outside filter range"
  ],

  "expected_runtime_minutes": 5,
  "expected_token_cost_usd": 0.30
}
```

**Key design choices:**

- **Steps are deterministic.** AI does not improvise; it executes exactly what's written.
- **Every `verify` has an `evidence` requirement.** Enforcement validator checks the AI report against these requirements.
- **`negative_signals` catches things that shouldn't happen** (console errors, 4xx/5xx). AI fails the step if any are detected.
- **Plain English in steps and verifications.** Anyone who knows the flow can edit; no code knowledge needed.

## Lifecycle of a regression entry

```
┌─────────────────────────────────────────────────────────────────┐
│  CREATION                                                         │
│  • Trigger: QA says "freeze PROJ-1234 as regression"             │
│  • AI distills successful manual run into draft entry             │
│  • QA reviews + edits (in plain English)                          │
│  • Save: kit writes JSON to adoptions/<project>/ledger/           │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  EXECUTION (4 triggers)                                           │
│  • On-demand:    "/regression run my-module"                      │
│  • Pre-release:  "/regression run critical"                       │
│  • Scheduled:    cron calls /regression run nightly               │
│  • Deploy hook:  CI calls regression after deploy to env          │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  RUN                                                              │
│  • Load ledger entry                                              │
│  • Login as fixture_user                                          │
│  • Walk steps via Playwright MCP                                  │
│  • Per verify: take snapshot + collect evidence                   │
│  • Per step: agent self-checks that evidence is attached          │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  RESULT                                                           │
│  • Pass → ledger entry updated (last_run, consecutive_passes++)  │
│  • Fail → retry 1-2 times (flake guard)                           │
│  • Still fail → bug candidate report + alert QA                   │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  REACTION TO FAIL (no code review)                                │
│  • QA examines bug candidate report                               │
│  • Decision:                                                       │
│    a) Real bug → /report-bug → Jira                               │
│    b) UI changed → edit ledger entry in plain English → save      │
│    c) Flaky evidence requirement → tighten or relax                │
│  All decisions happen in chat / via JSON edits, no code           │
└─────────────────────────────────────────────────────────────────┘
```

## Commands

| Command | Effect |
|---------|--------|
| `freeze <TICKET-ID> as regression` | Creates one ledger entry per passing critical case from the ticket's last run; asks for criticality level; optionally runs a baseline pass to set `consecutive_passes=1`. |
| `regression <scope>` | Loads matching ledger entries (scope = module, criticality threshold, or `all`), estimates runtime, executes after `yes`. |
| `file it` (after a regression `FAIL`) | Files the failure to Jira, marks the entry `blocked_by_bug=<JIRA-ID>`, skips it in future runs until the bug closes. |
| `<ENTRY-ID> step N is <description>` | Updates the ledger entry's step / verify text, shows a JSON diff for approval, runs the entry to verify the fix. `consecutive_passes` resets to 1. |

## Cost model

| Item | Value |
|------|-------|
| Average regression flow | ~5-8 min, $0.30-0.80 in LLM tokens |
| Critical suite per project (~20 flows) | ~2-3 hours, $6-15 |
| Full suite per project (~80 flows) | ~10-12 hours, $25-65 |
| Monthly regression budget (4 releases × full) | $100-260 per project |

Compare against autotests:
- Autotest CI cost: ~$0 per run
- Autotest maintenance: $50-100k/yr salary for QA-automation FTE

AI regression wins economically up to ~200-300 flows × N projects. Beyond that, hybrid (autotest critical + AI for tail) makes sense.

## When AI regression is the wrong choice

- **Need <15 minute full regression cycle.** Use CI Playwright suite instead.
- **Already have mature autotest team + suite.** Don't replace; integrate AI for non-covered tail.
- **Highly visual app with canvas/WebGL/animations.** AI can't verify visual correctness reliably.
- **Heavy WebSocket / real-time data.** Snapshot-based verification doesn't capture time-series.

## See also

- [ledger-format.md](./ledger-format.md) — full JSON schema
- [module-fingerprint-spec.md](./module-fingerprint-spec.md) — how AI tracks module changes
