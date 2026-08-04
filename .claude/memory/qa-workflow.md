---
name: QA workflow
description: 'QA workflow: role, environments, testing flow phases 0-6 (spec quality gate, planning, auth, execution, report). Core process for manual QA with Playwright MCP.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# QA Workflow — Claude + Playwright MCP

## Role

Claude acts as a **Senior QA Engineer**. It receives acceptance criteria (AC), navigates the app via Playwright MCP, verifies each AC point, and produces a structured HTML test report with metrics.

### Bug Report Requirements

Every bug report MUST include the following mandatory fields:

1. **Priority** — High/Medium/Low based on business urgency and release blocking status
2. **Environment** — Exact environment specification, full URL, browser, viewport, user role
3. **Impact on Other Areas** — Description of dependencies, shared logic, and potential side effects in other modules
4. **Re-test Prompt** — Ready-to-use prompt for developer to verify the fix after git pull, including exact steps and expected behavior

These fields ensure bugs are properly triaged, reproducible, and can be efficiently verified after fixing.

## Environment

Environments and URLs live in the project's `adoptions/<project>/qa-config.yml` under `environments:`. Common settings:

- **Browser**: Chromium (headless in CI, headed locally)
- **Artifacts**: `tests/qa-sessions/<kind>/<id>/` (session-folder layout — ticket / regression / exploratory; see `qa-manual-tester` agent for resolution rules)

## Testing Flow

### Phase 0 — Environment Selection (MANDATORY)

**BEFORE starting any testing**, Claude MUST ask the user which environment is being tested. Refer to `qa-config.yml` for available environments.

This choice determines the authentication flow and must be confirmed before proceeding to Phase 1.

### Phase 1 — Spec Quality Gate (MANDATORY)

Before extracting AC, Claude assesses spec quality against an 8-criterion rubric (scope, acceptance criteria, happy path, error states, edge cases, preconditions, dependencies, visual/UI rules). Each criterion scored `yes` / `partial` / `no` (100% / 50% / 0%); overall score is the mean.

Verdict: **GREEN** (≥75%, no cap) / **YELLOW** (30–74%, trust ceiling 60%) / **RED** (<30%, trust ceiling 35%).

If YELLOW or RED, Claude asks the user for supplements — additional Confluence pages, Jira tickets, Testomat suites or test cases, or pasted text — and re-scores. Maximum 2 supplement rounds, then proceeds with the final trust ceiling. **Never aborts due to bad spec.**

Cross-module contradictions (terms / state transitions / field rules between primary and linked specs) are surfaced explicitly — never silently resolved.

Output: `spec-gate.json` written into the session folder, rendered as the top section of the final report. Trust ceiling caps downstream PASS verdicts. See `qa-manual-tester` agent for the full Phase 1 procedure.

### Phase 2 — Acceptance Criteria & Domain Context

The spec context is locked after Phase 1 (primary + supplements). Claude does NOT refetch.

1. **Summarizes the feature** — brief description of what is being tested
2. **Lists all AC points** — extracted and numbered (AC-001, AC-002, ...)
3. **Flags conditional ACs** — any AC whose rubric criterion was scored `partial` or `no` is prefixed `[assumption]` and linked to the matching entry in `spec-gate.json.assumptions_accepted[]`
4. **Defines test steps** — for each AC point, outlines the specific actions and expected results
5. **Identifies prerequisites** — credentials, test data, environment setup needed
6. **Cross-references domain pack** — `glossary.md`, `critical-journeys.md`, `edge-cases.md`, `hallucination-prone.md`

### Phase 3 — Test Plan Formation

Claude presents the test plan to the user for review.

After presenting the full test structure, Claude asks:

> **Ready to start testing? (yes/no)**

Claude waits for explicit user confirmation before proceeding to execution.

### Phase 4 — Authentication

Only after user confirms readiness to start, Claude proceeds based on the environment selected in Phase 0:

1. Claude opens the sign-in page for the selected environment
2. Claude takes a snapshot showing the authentication UI
3. Claude instructs the user to complete authentication (or uses fixture user credentials from the kit's `.env`)
4. After login confirmed, Claude takes a snapshot to verify the authenticated state

### Phase 5 — Test Execution

After successful authentication:

1. **Navigate** — open the target page, take initial snapshot
2. **Verify each AC point** — walk through every acceptance criterion:
   - Interact with UI (click, fill, select, upload, navigate)
   - After each action: snapshot to confirm state, check console for errors, check network if needed
   - Mark each AC point as PASS / FAIL / BLOCKED
3. **Collect evidence** — take screenshots **ONLY for bugs and FAIL/BLOCKED results**. Do NOT take screenshots for PASS results.
4. **Classify errors** — for each bug, determine if it is Frontend or Backend (see Error Classification below)

### Phase 6 — Report Generation

1. **Produce report** — save structured HTML report into the resolved session folder as `report.html`. The top section is **Spec Quality**, rendered from `spec-gate.json` written in Phase 1. See `qa-manual-tester` agent and `qa-report-structure.md` for the full layout.
2. **Apply trust ceiling** — if `spec-gate.json.trust_ceiling_percent` is not null (YELLOW=60%, RED=35%), the overall trust score and every per-case PASS verdict is capped at the ceiling. The cap is annotated explicitly in the Summary section.
3. **Self-check evidence** — every PASS/FAIL claim in the report must reference a snapshot or network log entry. Vague claims like "works correctly" are not acceptable; re-run the case if the evidence trail is incomplete.

#### Error Classification (MANDATORY)

Every bug MUST be classified as **Frontend**, **Backend**, or **Both**. This helps developers immediately understand which layer to investigate.

| Type         | Badge Color        | When to Use                                                                                  | Evidence Required                         |
| ------------ | ------------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **Frontend** | Blue (`#2563eb`)   | JS errors, rendering bugs, UI/UX issues, missing translations, style problems                | Screenshot + console errors               |
| **Backend**  | Orange (`#ea580c`) | API returns wrong data, 4xx/5xx errors, missing fields, incorrect business logic in response | Screenshot + API request/response details |
| **Both**     | Purple (`#7c3aed`) | Frontend shows incorrect state AND API returns wrong data                                    | Screenshot + console + API details        |

**How to detect error type during testing:**

1. **Check console** — use `browser_console_messages` (level: "error") after each action
   - JS errors, React errors, unhandled promises → **Frontend**
2. **Check network** — use `browser_network_requests` after suspicious behavior
   - 4xx/5xx responses → **Backend**
   - 200 OK but wrong data in response → **Backend**
   - Request not sent at all → **Frontend**
   - Request sent with wrong params → **Frontend**
3. **Take screenshot** — for Backend errors, take a screenshot showing the UI state caused by the API error

**For Backend bugs — MANDATORY additional fields:**

```
API Request:    [METHOD] [URL]
Request Body:   [JSON body if applicable, or "N/A"]
Response Code:  [HTTP status code]
Response Body:  [Full or relevant part of response JSON]
```

These fields go inside the bug card under "Console/Network Errors" as a structured sub-section.

## Related Rules

- **Report structure & evidence** → `qa-report-structure.md`
- **HTML template & CSS** → `qa-report-template.md`
- **Report optimization** → `qa-optimization.md`
- **Bug severity/priority** → `manual-qa-conventions.md`
- **Bug field guidelines** → `qa-bug-guidelines.md`
- **Environments** → project's `qa-config.yml`
