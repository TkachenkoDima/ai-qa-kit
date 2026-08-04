---
name: QA report structure
description: 'QA report structure: Phase 5 evidence rules, AC references, copy buttons, report sections 1-7, mandatory checklist.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# QA Report Structure

## Phase 5 — Report & Evidence

After all AC points are verified, Claude MUST produce a comprehensive **HTML report**. The report should be **detailed enough that a developer or PM can fully understand what was tested, how it was tested, and what went wrong — without needing to re-run any tests.**

### AC Reference Extraction (MANDATORY)

**CRITICAL:** Every AC item in the report MUST include exact text from the original source document (PDF, Jira, Confluence).

**Format:**

```html
<p><strong>From AC X.Y:</strong> "Exact quoted text from original acceptance criteria document"</p>
<p><strong>Result:</strong> What was actually observed during testing</p>
```

**Examples:**

Correct:

```html
<p>
  <strong>From AC 5.3:</strong> "User can view item details including: name, category, weight, quantity,
  price per unit, and delivery terms."
</p>
<p><strong>Result:</strong> All 6 fields visible on item details page. Values match the data entered during item creation.</p>
```

Incorrect (too generic):

```html
<p><strong>Expected:</strong> User should see both tabs</p>
<p><strong>Actual:</strong> Both tabs are present</p>
```

**How to extract AC references:**

1. **Read the source document** (PDF, Jira description, etc.)
2. **Find the exact AC numbering** used in source (e.g., "4.3", "Step 2 — 4.1", "5.3")
3. **Copy the EXACT wording** from the source, including punctuation
4. **Quote it** in the report with "From AC X.Y:" prefix
5. **For bugs:** Include both the AC reference AND the exact Expected text in bug cards

**For Bug cards:**

```html
<div class="bug-field"><strong>AC Reference:</strong> AC-011 (AC 4.3 from original task)</div>
<div class="bug-field">
  <strong>Expected Result:</strong> Per AC 4.3: "Filter bar shows: Category, Status, Date From,
  Date To, Item Name." All 5 filter fields should be visible.
</div>
```

**Why this matters:**

- Developers need to see exact requirements from original task
- PMs can verify test coverage matches acceptance criteria
- Creates traceability between task → test → bug report
- Prevents ambiguity about what was actually required

### Evidence Collection Rules

- **Screenshots are ONLY for bugs.** Do NOT take screenshots for PASS results.
- **Every FAIL and BLOCKED** AC point MUST have at least one screenshot
- **Every bug** MUST have a screenshot showing the problem state
- Screenshots are saved to `<session>/artifacts/` with descriptive names:
  `bug-001-description.png`. `<session>` is the resolved session folder
  (see qa-manual-tester agent "Session folders" — typically
  `tests/qa-sessions/<kind>/<id>/`).
- Use Playwright MCP `browser_take_screenshot` tool to capture evidence during testing
- **Embed screenshots as base64** — all screenshot `<img>` tags in the report MUST use `data:image/png;base64,...` data URIs instead of relative file paths. This makes the report fully self-contained and enables clipboard copy.

### How to Embed Screenshots as Base64

Let `SESSION=tests/qa-sessions/<kind>/<id>` (the resolved
session folder) in the snippets below.

**Step 1:** Take screenshots during testing and save under the session's
artifacts dir:

```bash
mkdir -p "$SESSION/artifacts"
```

**Step 2:** Encode screenshots to base64:

```bash
base64 -i "$SESSION/artifacts/bug-001-description.png" | tr -d '\n' > /tmp/bug-001-base64.txt
```

**Step 3:** Embed in HTML report using one of these methods:

**Method A: During HTML generation (recommended)**

```bash
BASE64_IMG=$(base64 -i "$SESSION/artifacts/bug-001-description.png" | tr -d '\n')

cat >> "$SESSION/report.html" << EOF
<img src="data:image/png;base64,${BASE64_IMG}" alt="Bug screenshot" />
EOF
```

**Method B: Replace placeholder after HTML generation**

```bash
cat >> "$SESSION/report.html" << 'EOF'
<img src="data:image/png;base64,SCREENSHOT_PLACEHOLDER" alt="Bug screenshot" />
EOF

base64 -i "$SESSION/artifacts/bug-001.png" | tr -d '\n' > /tmp/bug-base64.txt
sed -i '' 's|data:image/png;base64,SCREENSHOT_PLACEHOLDER|data:image/png;base64,'"$(cat /tmp/bug-base64.txt)"'|g' "$SESSION/report.html"
```

**Verification:**

```bash
grep -c "iVBORw0KGgo" "$SESSION/report.html"  # PNG header in base64
ls -lh "$SESSION/report.html"
```

**Troubleshooting:**

- If you see `SCREENSHOT_PLACEHOLDER` in the HTML → base64 wasn't inserted
- If image doesn't display → check browser console for base64 decode errors
- If `sed` command fails → heredoc quotes might be wrong, use Method A instead
- Correct base64 starts with: `iVBORw0KGgoAAAA...` (PNG) or `/9j/4AA...` (JPEG)

### Copy Buttons (Jira Integration)

Every FAIL item, BLOCKED item, and Bug card MUST include **copy buttons** for quick Jira ticket creation:

1. **"Copy bug" button** — on each FAIL/BLOCKED `.ac-item` header and each `.bug-card` header
   - Copies the full content as **Jira wiki markup** to clipboard (`h2.` headings, `*bold*` labels, `# ` numbered lists, `{code:none}` blocks)
   - Uses `navigator.clipboard.writeText()`
2. **"Copy img" button** — on each `.bug-screenshot` container (inline, right after `<img>`)
   - Copies the screenshot image as **PNG blob** to clipboard
   - Uses canvas `drawImage()` + `toBlob()` + `navigator.clipboard.write(ClipboardItem)`
   - Requires secure context (localhost), which is why the report is served via HTTP
   - **IMPORTANT:** Buttons MUST be placed inline in HTML, NOT injected via DOMContentLoaded

Both buttons show a green "Copied!" flash confirmation for 2 seconds after clicking.

**Jira Wiki Markup Format:**

All copy functions output **Jira wiki markup** (NOT Markdown) for proper rendering when pasted into Jira:

| Markdown   | Jira Wiki              | Purpose          |
| ---------- | ---------------------- | ---------------- |
| `## Title` | `h2. Title`            | Headings         |
| `**bold**` | `*bold*`               | Bold text        |
| `1. item`  | `# item`               | Numbered lists   |
| `- item`   | `- item`               | Bullet lists     |
| ` ``` `    | `{code:none}...{code}` | Code blocks      |
| `---`      | `----`                 | Horizontal rules |

### Report Delivery

After generating the HTML report:

1. Save the report to `$SESSION/report.html` (the resolved session folder).
2. **Serve via local HTTP server** and open in browser (required for Clipboard API image copy):

   ```bash
   lsof -ti:8787 | xargs kill -9 2>/dev/null
   sleep 1
   cd "$SESSION"
   python3 -m http.server 8787 > /dev/null 2>&1 &
   SERVER_PID=$!
   sleep 2
   if ps -p $SERVER_PID > /dev/null; then
     echo $SERVER_PID > /tmp/http-server.pid
     open http://localhost:8787/report.html
   fi
   ```

3. Present the session folder path and localhost URL to the user
4. To stop the server later: `kill $(cat /tmp/http-server.pid) 2>/dev/null`

---

## Mandatory Checklist — CRITICAL ELEMENTS

**Before finalizing the HTML report, verify ALL items below are present.**

### Required for EVERY Report:

- [ ] **Copy Buttons on FAIL items** — "Copy bug" button in `.ac-item-header` for each FAIL
- [ ] **Copy Buttons on BLOCKED items** — "Copy bug" button in `.ac-item-header` for each BLOCKED
- [ ] **Copy Buttons on Bug cards** — "Copy bug" button in `.bug-header-actions` for each bug
- [ ] **Copy Button on Screenshots** — "Copy img" button placed **inline in HTML** next to each `<img>` (NOT injected via DOMContentLoaded)
- [ ] **JavaScript functions** — All 5 copy functions must be in `<script>` tag:
  - `flashCopied(btn)` — shows green "Copied!" feedback
  - `copyAcForJira(btn)` — copies AC item as Jira wiki markup
  - `copyBugForJira(btn)` — copies bug as Jira wiki markup
  - `copyImageToClipboard(btn)` — copies screenshot as PNG blob
  - `copyRetestPrompt(btn)` — copies re-test prompt as Jira wiki markup
- [ ] **Base64 Screenshots** — All screenshots embedded as `data:image/png;base64,...` (NOT file paths)
- [ ] **AC References from Source** — Each AC item includes **"From AC X.Y:"** with exact text from original task/PDF
- [ ] **Re-test Prompt in EVERY Bug** — `.bug-retest` section with detailed re-test steps, expected behavior, and "Copy Re-test Prompt" button
- [ ] **All Mandatory Bug Fields** — Each bug card MUST have: AC Reference, Error Type, Priority, Impact, Environment, Impact on Other Areas, Preconditions, Steps to Reproduce, Expected Result, Actual Result, Screenshot, Console Errors, API Details (for Backend/Both), Suggested Fix Area, Workaround, Re-test Prompt

### Common Mistakes to AVOID:

- NO relative image paths — `<img src="artifacts/...">` will NOT work; every image MUST be a `data:image/png;base64,...` URI
- NO missing copy buttons — Every FAIL/BLOCKED/Bug must have copy functionality
- NO generic Expected/Actual — Must quote exact text from original AC document
- NO missing Re-test Prompt — Every bug needs verification instructions
- NO skipping "From AC X.Y:" — Must reference original AC numbering
- NO missing Error Type — Every bug must be classified as Frontend / Backend / Both
- NO missing API Details for Backend bugs — Backend/Both bugs must include request/response info

### Report Generation Workflow:

1. **Write HTML** with all structure and placeholders
2. **Embed screenshots** as base64 using sed replacement
3. **Verify base64** embedded: `grep -c "iVBORw0KGgo" report.html`
4. **Serve via HTTP** on localhost:8787 (required for Clipboard API)
5. **Open in browser** and test all copy buttons work

---

## Report Sections

### Overall Layout

```
+------------------------------------------------------------------+
|  h1: Test Report: [Feature Name]                                 |
|  meta: Date | Environment | Branch | Tester | Browser            |
+------------------------------------------------------------------+
|  Section 1: SPEC QUALITY     — verdict, rubric %, gaps, ceiling  |
|  Section 2: SUMMARY          — metric cards in a grid            |
|  Section 3: COVERAGE MATRIX  — table by test area                |
|  Section 4: PASSED           — all PASS items, concise           |
|  Section 5: FAILED           — all FAIL items, detailed + images |
|  Section 6: BLOCKED          — all BLOCKED items with reasons    |
|  Section 7: BUGS             — full bug cards with screenshots   |
|  Section 8: ENVIRONMENT      — test data & recommendations       |
+------------------------------------------------------------------+
```

### Section 1 — Spec Quality Gate

Rendered directly from `spec-gate.json` (written by Phase 1 of the testing flow). Always present in the report — even when verdict is GREEN.

**Layout:**

1. **Verdict banner** — full-width strip at the top. Color: GREEN = `#16a34a`, YELLOW = `#f59e0b`, RED = `#dc2626`. Shows: badge label (`GREEN` / `YELLOW` / `RED`), overall score (e.g. `78%`), and the trust ceiling label (`No cap` / `Trust ceiling: 60%` / `Trust ceiling: 35%`). If YELLOW or RED, the banner also reads "Verdicts in this report are conditional — see gaps below."

2. **Rubric table** — one row per criterion (8 rows total).

   | # | Criterion | Status | Score | Evidence / Gap |
   |---|-----------|--------|-------|----------------|
   | 1 | Scope | `yes` / `partial` / `no` (badge) | `100%` / `50%` / `0%` | Quote or gap description |
   | 2 | Acceptance criteria | … | … | … |
   | … | … | … | … | … |

   Status cell uses colored badge matching the verdict palette. The `Score` column shows the integer %.

3. **Gaps list** — bulleted list of every criterion scored `no` or `partial`, with the one-line gap description. Hidden if verdict is GREEN with no `partial`.

4. **Cross-module contradictions** — bulleted list. Each entry: axis (terms / state_transitions / field_rules), one-line summary, primary quote, secondary quote with link to secondary source. Hidden if `cross_module.contradictions` is empty.

5. **Supplements used** — list of all links fetched in round 1 and round 2, grouped by round. Each entry: type badge (Confluence / Jira / Testomat / Text), link (if URL), one-line summary. Hidden if no supplements were requested.

6. **Accepted assumptions** — bulleted list of every string in `assumptions_accepted[]`. Hidden if empty. Each PASS/FAIL/BLOCKED item later in the report that depends on an assumption should reference it back here.

**Trust ceiling enforcement.** If `trust_ceiling_percent` is not null, the Summary section (Section 2) must show the capped overall trust score with an annotation like `Trust: 60% (capped — see Spec Quality)`. Per-case trust scores in Sections 4–6 cannot exceed the ceiling either.

### Section 2 — Summary

A grid of **6 metric cards**: Total AC (blue), Passed (green), Failed (red), Blocked (amber), Pass Rate (green %), Bugs Found (red).

### Section 3 — Coverage Matrix

A table breaking down results by test area: Area, AC Points range, Passed/Failed/Blocked counts, Coverage %. Last row is **Total** (bold).

### Section 4 — Passed

Header: `Passed (X / Y)`. Each item: `[AC-001] [PASS badge] [AC title]` + brief 1-2 sentence description. **No screenshots** for PASS items.

### Section 5 — Failed

Header: `Failed (X / Y)`. Each item includes full detail: steps performed, expected/actual, related bug, screenshot with base64 data URI, copy buttons.

### Section 6 — Blocked

Header: `Blocked (X / Y)`. Each item: `[AC-XXX] [BLOCKED badge] [AC title]` + reason why it could not be tested.

### Section 7 — Bugs

Each bug is a `.bug-card` with colored left border based on severity. See `manual-qa-conventions.md` for severity/priority definitions.

**Bug card mandatory fields:** AC Reference, Error Type (Frontend/Backend/Both with colored badge), Priority, Impact, Environment, Impact on Other Areas, Preconditions, Steps to Reproduce, Expected Result, Actual Result, Screenshot, Console Errors, API Details (for Backend/Both), Suggested Fix Area, Workaround, Re-test Prompt.

If the AC referenced by the bug was flagged with `[assumption]` during Phase 2 (Spec Quality Gate had gaps), the bug card must include an **Assumption** field repeating the relevant entry from `spec-gate.json.assumptions_accepted[]` so the reader knows the bug verdict was conditional.

### Section 8 — Environment & Recommendations

Footer with: Test user, Pre-existing data, Data created, Data modified, Notes & Recommendations.

## Artifacts

```
tests/
  reports/YYYY-MM-DD-feature-name.html
  screenshots/feature-name/
    bug-001-description.png
    bug-002-description.png
```
