---
name: explore
description: 'Exploratory testing — give the agent a URL (full site or specific page), optionally a Figma link as the design reference, plus a short description of what to test. The agent walks the area, observes behavior (and compares to Figma if provided), drafts a test plan, and offers to either run it now or save the cases to Testomat. Use when there is no spec, when the spec is stale, or for ad-hoc recon. Usage: /explore <url> [figma-url] [description]  OR  /explore <ticket-or-module> [figma-url]'
argument-hint: '<url-or-ticket> [figma-url] [short description]'
user-invocable: true
allowed-tools: Agent, Read, Write, Bash
---

# Exploratory Mode

Drives a discovery-first testing session. Input is a URL (or ticket / module ref) plus an optional one-line description of what to focus on. The agent navigates blind, observes, and produces a test plan — then the user picks how to use it.

## Input

The user provides ONE of:

- A live URL — full site (`https://app.example.com`) or a specific area (`https://app.example.com/profile`, `.../orders/:id`)
- A Jira ticket ID — the agent will fetch the ticket and use its description / linked Confluence as the focus, falling back to URL-walking if the spec is too thin
- A module name — `module:invoicing` for brownfield backfill of an entire module

Plus optional extras (any order):
- A **Figma URL** (`figma.com/...`) — used as a design reference. The agent fetches the linked frames before walking and compares observed UI against the design as part of the OBS stream.
- A short description of what to test, e.g. `"profile edit + password change flow"`.

Examples:
- `/explore https://app.example.com/profile` — pure live walk
- `/explore https://app.example.com/profile https://figma.com/design/abc?node-id=10-20` — live walk + design reference
- `/explore PROJ-1234 https://figma.com/design/abc?node-id=10-20 "checkout step 2"` — ticket-anchored walk with design and focus

## Execution

Launch the `qa-manual-tester` agent in **discovery mode**.

Subagent type: `qa-manual-tester`

Prompt:

```
Exploratory QA session (discovery mode).

Input target: <argument from user — URL, ticket, or module>
Focus description: <free-text description if provided, else "none — full walk of the target area">

Session kind: exploratory
Session folder: tests/qa-sessions/exploratory/<YYYY-MM-DDTHH-MM>/

Resolve the session folder FIRST. Write meta.json into it with:
  - kind: "exploratory"
  - input: { type: "url" | "ticket" | "module", value: "<arg>" }
  - figma_url: <if present in input, else null>
  - focus: "<description>"
  - startedAt: <ISO 8601>
  - env: (derived from URL or qa-config.yml)

Then run the discovery flow:

PHASE 0 — Target + env resolution
  - If input is a URL: parse domain → match against qa-config.yml environments to determine env name + portal. Confirm with user if ambiguous.
  - If input is a ticket: getJiraIssue, try to find a linked Confluence spec. If spec is GREEN-quality, suggest the user use /test-feature instead. If spec is missing/weak, continue in discovery mode using the ticket description as the focus.
  - If input is module:<name>: read modules from qa-config.yml + adoptions/<project>/ledger/modules.json to resolve module routes.
  - **If any argument is a figma.com URL**: fetch it via mcp__figma__get_figma_data (pass the fileKey extracted from the URL; if a node-id is present, pass that too to scope). Save the parsed frame tree to $SESSION/figma-context.json with the same shape used by qa-manual-tester's Step 1.1b (frame names, variant states, text labels). If fetch fails (token missing, file private), record figma_fetch_status: "failed" with the reason; continue the session without the design reference.
  - **If no Figma URL was provided in input AND figma-context.json does not exist yet**, ask the user ONCE:

      > Do you have a Figma reference for this area? Paste the URL (frame-scoped if possible, e.g. `figma.com/design/abc?node-id=10-20`) or type "skip". This is optional — without it the walk runs blind against design.

      If user replies with a URL — fetch it via Figma MCP exactly as above and write figma-context.json. If "skip" or empty — record `figma_pass: skipped (user declined)` in meta.json and proceed. Never ask twice in the same session.
  - Ask the user which role(s) to walk with. Default if no answer: pick three contrasting roles to expose RBAC differences (admin / regular user / read-only viewer if available in qa_test_accounts).

PHASE 1d — Discovery walk (replaces the Spec Quality Gate when no spec is given)
  - Authenticate as the first chosen role using credentials from .env.
  - Navigate to the target URL (or module's primary route).
  - browser_snapshot to capture the landing DOM. Save snapshot to artifacts/runtime/.
  - Enumerate visible controls (buttons, links, form fields, dropdowns, modals) via browser_evaluate or by reading the snapshot.
  - For each control: hover, click (NON-DESTRUCTIVE only — see below), capture network calls and DOM changes. Record observations as OBS-N entries in discovery.json.
  - NEVER click controls labelled: delete, remove, archive, cancel order, pay, submit payment, deactivate, force, default, sign contract, declare default. If unsure, skip and note as "unsafe — needs PM confirmation".
  - For form fields: try one valid input + one boundary/invalid input per field. Capture validation behavior.
  - Repeat the walk for each additional role; record per-role visibility/behavior diffs as OBS entries tagged "rbac".
  - Capture network requests (browser_network_requests) for the session; group by endpoint.
  - Console errors after each navigation → OBS entries tagged "console-error" (potential bugs).
  - Time-box: shallow ~3 min, default ~10 min, deep ~25 min based on user input (default if not specified).
  - **If figma-context.json exists**: as you walk each screen, cross-check observed controls and labels against the Figma frame tree. Record DESIGN-MISMATCH observations:
      * tag: "design-mismatch"
      * categories: missing-element (in design, absent live) | extra-element (live, not in design) | label-divergence (text differs) | state-gap (design shows error/empty state but live build has none)
      * Each entry includes both `design_says` (from figma-context.json) and `live_says` (from snapshot).
      * Do NOT treat design mismatches as anomalies/bugs by default — they go into OBS so the user can decide which become tests / bugs / acceptable-divergence during Phase 3d.

PHASE 2d — Derive proposed test plan from observations
  - Group OBS into proposed AC: visibility/RBAC, happy path, validation, negative, console/network anomalies, **design alignment** (only if figma-context.json was used).
  - For each AC, draft TC-NNN entries with priority (critical/high/medium/low based on RBAC sensitivity + console errors). Design-mismatch OBS become medium-priority "design alignment" test cases unless the mismatch is functional (then promote to high).
  - Save proposed plan to $SESSION/test-plan.json with status="proposed".

PHASE 3d — Discovery report + 3-option gate (MANDATORY)
  - Save discovery report to $SESSION/discovery.json:
    {
      "target": "<URL or ticket>",
      "focus": "<description>",
      "observations": [ {id: "OBS-1", role: "...", tag: "happy-path|rbac|validation|console-error|safety-skip", text: "...", evidence: "artifacts/runtime/page-XYZ.yml"}, ... ],
      "anomalies": [ {id: "AN-1", what: "...", why_suspicious: "...", evidence: "..."} ],
      "test_plan_proposed": "$SESSION/test-plan.json"
    }
  - Show the user in chat:
    * Top: 1-paragraph summary of what was walked + how many OBS / anomalies
    * Proposed test plan table (TC-N | proposed AC | type | priority)
    * Anomalies that look like bugs (separated from "this is expected behavior")
    * Three explicit choices to reply with:
      - "test now" — execute the plan in this session (continue Phase 4-6 as in /test-feature)
      - "save to testomat" — push the plan as manual test cases to Testomat (agent will spawn qa-test-creator as a subagent and pass the test-plan.json path)
      - "edit: ..." — describe changes; agent updates test-plan.json and re-shows the report
      - "cancel" — stop here; session folder + discovery.json stay for audit
  - Record approval decision in runlog.json before continuing.
  - "test now" → continue Phase 4 (auth — already done in Phase 1d, can reuse) → Phase 5 execution → Phase 6 report.
  - "save to testomat" → spawn qa-test-creator subagent with:
      prompt: "Read $SESSION/test-plan.json and create manual test cases in Testomat under suite '<suggested suite>' (or create the suite if missing). Map each TC to the proposed AC from the plan. Use labels from labels_list to tag as 'exploratory' + the module name. Return the created suite ID and test count to the parent agent."
    After subagent returns, append the result to discovery.json and emit a short summary in chat.

PHASE 7 — Domain pack auto-learning (always run, even on cancel):
  - New routes observed → append to adoptions/<project>/ledger/modules.json
  - Glossary terms inferred from UI labels → append to domain-pack/glossary.md (mark as auto-learned)
  - RBAC patterns observed → append to domain-pack/critical-journeys.md
  - Anomalies that smell like AI confusion bait → domain-pack/hallucination-prone.md

Safety rules:
- NEVER take destructive actions (see PHASE 1d list above)
- NEVER run against production — refuse if env resolves to prod
- All session output lives in tests/qa-sessions/exploratory/<id>/ — never write outside
- Apply Phase 5.5 sweep at the end (move .playwright-mcp/ leftovers into artifacts/runtime/)
- Screenshots only for anomalies/bugs, not for normal observations (snapshots are enough)
```

## At Phase 3d — MANDATORY orchestrator behavior

When the agent stops at the discovery plan gate, re-render the full proposed plan in the **main chat** before calling `AskUserQuestion`. Must include: target URL/ticket, focus description, walk summary (routes visited, time used), full TC table (# | proposed AC | type | priority), anomalies (separate from observations), open questions, path to `$SESSION/test-plan.json` and `$SESSION/discovery.json`. Only after the table is visible in main chat, ask the user to pick `test now` / `save to testomat` / `edit` / `cancel`. Never compress to a one-liner.

## Depth modes

Optional flag appended to the input:

- `/explore <target>` — default (~10 min, ~30-50 OBS)
- `/explore <target> shallow` — quick scan (~3 min, key flows only)
- `/explore <target> deep` — thorough (~25 min, full RBAC matrix + edge probes)

## Pairing with `/test-feature`

```
/test-feature PROJ-5678
  └── Phase 1 finds spec is RED (< 30%)
  └── Agent suggests: "Spec is too weak to test from. Switch to /explore PROJ-5678?"
```

If user accepts, the session continues in the same folder but with `kind` updated to `exploratory` in `meta.json` and a `mode_switch_at` timestamp.

## What does NOT happen

- **No regression freeze from exploratory runs.** The plan needs PM confirmation first (`/regression freeze` is a separate explicit command).
- **No business-rule inference.** AI only records what is observable. Questions like "should the user be able to cancel after 24h?" go in `discovery.json` under `open_questions` for PM to answer — not assumed.
- **No production runs.** Skill refuses if URL resolves to a prod environment in qa-config.yml.
- **No destructive actions.** See safety list in the agent prompt above.
