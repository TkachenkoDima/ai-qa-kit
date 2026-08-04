---
name: Manual QA conventions
description: 'Manual QA conventions: bug severity/priority, evidence standards, test run naming, defect lifecycle.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# Manual QA Conventions

## Bug Severity (Technical Impact)

| Severity     | Definition                                | Example                                         |
| ------------ | ----------------------------------------- | ----------------------------------------------- |
| **Critical** | Feature broken, data loss, security issue | Transaction saved with wrong amount, unauthorized access |
| **Major**    | Core flow impaired, no workaround         | Cannot complete multi-step registration wizard  |
| **Minor**    | Works with issues, workaround exists      | Filter resets on page refresh                   |
| **Trivial**  | Cosmetic only, no functional impact       | Alignment off by 2px                            |

## Bug Priority (Business Urgency)

| Priority   | Definition                          | Release Impact     |
| ---------- | ----------------------------------- | ------------------ |
| **High**   | Must fix before release             | Blocks release     |
| **Medium** | Should fix, but release can proceed | Fix in next sprint |
| **Low**    | Fix in future iterations            | Backlog            |

Severity and priority are **independent**. A Critical-severity bug in a rarely-used admin feature may be Medium priority.

## Evidence Standards

- Screenshots ONLY for FAIL and BLOCKED results
- Every bug MUST have at least one screenshot
- Screenshots: `<session>/artifacts/bug-NNN-description.png` where
  `<session>` is the resolved session folder
  (`tests/qa-sessions/<kind>/<id>/`)
- All screenshots base64 embedded in HTML reports (self-contained)
- Console errors captured via Playwright `browser_console_messages`
- Network errors captured via `browser_network_requests` when relevant

## Test Report Path

Sessions live under `tests/qa-sessions/<kind>/<id>/` with a
fixed inner layout (`report.html`, `report.json`, `runlog.json`,
`meta.json`, `artifacts/`). Path examples by kind:

- Ticket: `tests/qa-sessions/PROJ-226/2026-03-12T10-44/report.html`
- Regression: `tests/qa-sessions/regression/2026-03-12-r1/report.html`
- Exploratory: `tests/qa-sessions/exploratory/2026-03-12T15-08/report.html`

See `qa-manual-tester` agent for full session-folder resolution rules.

## Test Run Naming (Testomat)

```
[Type] Feature Name — YYYY-MM-DD
```

Examples:

- `[Smoke] Client App — 2026-03-12`
- `[System] Registration — 2026-03-12`
- `[Regression] Pre-release v1.2 — 2026-03-12`

## Defect Lifecycle

```
Open → In Progress → Fixed → Verified → Closed
                                      → Reopened → In Progress
```

| Status      | Who            | Action                                   |
| ----------- | -------------- | ---------------------------------------- |
| Open        | QA files bug   | Jira ticket created with full bug card   |
| In Progress | Dev picks up   | Developer working on fix                 |
| Fixed       | Dev marks done | Fix merged, ready for verification       |
| Verified    | QA re-tests    | Bug confirmed fixed using re-test prompt |
| Closed      | QA closes      | Done                                     |
| Reopened    | QA re-opens    | Fix didn't work or regression            |

## Jira Bug Fields

| Field       | Value                                                      |
| ----------- | ---------------------------------------------------------- |
| Project     | `<JIRA-PROJECT-KEY>` (set in qa-config.yml)                |
| Issue Type  | `Bug`                                                      |
| Labels      | `qa-testing`, feature label (from domain pack modules list) |
| Priority    | High / Medium / Low                                        |
| Description | Full bug card (AC ref, steps, expected/actual, screenshot) |

## Testing Coverage Labels (Testomat)

Every test case gets exactly **3 labels**:

1. **feature** — module name from the project's domain pack (e.g. `auth`, `checkout`, `user-management`)
2. **type** — test nature: `positive`, `negative`, `validation`, `security`, `edge-case`
3. **coverage** — tier: `smoke` (~34%), `regression` (~33%), `extended` (~33%)

The feature label list is project-specific and lives in `adoptions/<project>/domain-pack/glossary.md`.

## Test Execution Order

Follow the risk-based priority from the project's Test Strategy. Default order:

1. **CRITICAL modules first** — modules where failure blocks revenue or causes data corruption
2. **HIGH modules next** — modules with high traffic but workarounds exist
3. **MEDIUM modules last** — secondary features and admin tools

The specific module categorization is project-specific and lives in `adoptions/<project>/domain-pack/critical-journeys.md`.
