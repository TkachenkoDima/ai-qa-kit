---
name: QA report template
description: 'QA HTML report template: complete HTML/CSS/JS template for test reports with copy buttons, bug cards, and base64 screenshots.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# QA Report HTML Template

## CSS Design System

| Element         | Style                                                       |
| --------------- | ----------------------------------------------------------- |
| Font            | System font stack: `-apple-system, BlinkMacSystemFont, ...` |
| Max width       | `1200px`, centered                                          |
| Background      | `#f8f9fa` (light gray)                                      |
| Cards           | `#fff` background, `border-radius: 8px`, subtle shadow      |
| Green (pass)    | `#16a34a` text, `#dcfce7` badge background                  |
| Red (fail)      | `#dc2626` text, `#fee2e2` badge background                  |
| Amber (blocked) | `#d97706` text, `#fef3c7` badge background                  |
| Blue (total)    | `#2563eb` text                                              |
| Bug borders     | Critical: `#dc2626`, Major: `#ea580c`, Minor: `#d97706`     |
| Table header    | `#f1f5f9` background, uppercase labels                      |

## Full HTML Template

<details>
<summary>Click to expand the complete HTML template</summary>

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Test Report: [Feature Name]</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }
      body {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        line-height: 1.6;
        color: #1a1a1a;
        max-width: 1200px;
        margin: 0 auto;
        padding: 24px;
        background: #f8f9fa;
      }
      h1 {
        font-size: 28px;
        margin-bottom: 8px;
        color: #111;
      }
      h2 {
        font-size: 22px;
        margin: 32px 0 16px;
        padding-bottom: 8px;
        border-bottom: 2px solid #e0e0e0;
      }
      h3 {
        font-size: 17px;
        margin: 20px 0 8px;
      }
      .meta {
        color: #555;
        font-size: 14px;
        margin-bottom: 24px;
      }
      .meta span {
        display: inline-block;
        margin-right: 24px;
      }

      /* Summary cards */
      .summary-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
        gap: 12px;
        margin: 16px 0 32px;
      }
      .summary-card {
        background: #fff;
        border-radius: 8px;
        padding: 16px;
        text-align: center;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      }
      .summary-card .value {
        font-size: 32px;
        font-weight: 700;
      }
      .summary-card .label {
        font-size: 13px;
        color: #666;
        margin-top: 4px;
      }
      .summary-card.pass .value {
        color: #16a34a;
      }
      .summary-card.fail .value {
        color: #dc2626;
      }
      .summary-card.blocked .value {
        color: #d97706;
      }
      .summary-card.total .value {
        color: #2563eb;
      }

      /* Coverage table */
      table {
        width: 100%;
        border-collapse: collapse;
        margin: 16px 0;
        background: #fff;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      }
      th {
        background: #f1f5f9;
        text-align: left;
        padding: 10px 14px;
        font-size: 13px;
        font-weight: 600;
        color: #475569;
        text-transform: uppercase;
        letter-spacing: 0.5px;
      }
      td {
        padding: 10px 14px;
        border-top: 1px solid #e2e8f0;
        font-size: 14px;
      }
      tr:hover td {
        background: #f8fafc;
      }

      /* AC items */
      .ac-section {
        background: #fff;
        border-radius: 8px;
        padding: 20px 24px;
        margin: 12px 0;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      }
      .ac-item {
        padding: 12px 0;
        border-bottom: 1px solid #f1f5f9;
      }
      .ac-item:last-child {
        border-bottom: none;
      }
      .ac-id {
        font-weight: 600;
        font-size: 13px;
        margin-right: 8px;
      }
      .badge {
        display: inline-block;
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .badge-pass {
        background: #dcfce7;
        color: #166534;
      }
      .badge-fail {
        background: #fee2e2;
        color: #991b1b;
      }
      .badge-blocked {
        background: #fef3c7;
        color: #92400e;
      }
      .ac-title {
        font-weight: 500;
      }
      .ac-details {
        margin-top: 8px;
        font-size: 14px;
        color: #444;
      }
      .ac-details p {
        margin: 4px 0;
      }
      .ac-details ol {
        margin: 8px 0 8px 20px;
      }
      .ac-details li {
        margin: 4px 0;
      }
      .ac-details strong {
        color: #222;
      }

      /* Bug cards */
      .bug-card {
        background: #fff;
        border-left: 4px solid #dc2626;
        border-radius: 8px;
        padding: 20px 24px;
        margin: 16px 0;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      }
      .bug-card.major {
        border-left-color: #ea580c;
      }
      .bug-card.minor {
        border-left-color: #d97706;
      }
      .bug-card.trivial {
        border-left-color: #6b7280;
      }
      .bug-header {
        display: flex;
        align-items: center;
        gap: 12px;
        margin-bottom: 12px;
      }
      .bug-header h3 {
        margin: 0;
      }
      .severity {
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .severity-critical {
        background: #fee2e2;
        color: #991b1b;
      }
      .severity-major {
        background: #ffedd5;
        color: #9a3412;
      }
      .severity-minor {
        background: #fef3c7;
        color: #92400e;
      }
      .severity-trivial {
        background: #f3f4f6;
        color: #4b5563;
      }
      .priority-high {
        background: #fee2e2;
        color: #991b1b;
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .priority-medium {
        background: #fef3c7;
        color: #92400e;
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .priority-low {
        background: #f3f4f6;
        color: #4b5563;
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .error-type {
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
      }
      .error-type-frontend {
        background: #dbeafe;
        color: #1e40af;
      }
      .error-type-backend {
        background: #ffedd5;
        color: #9a3412;
      }
      .error-type-both {
        background: #ede9fe;
        color: #5b21b6;
      }
      .api-details {
        margin: 12px 0;
        padding: 12px;
        background: #1e293b;
        border-radius: 6px;
        font-family: 'SF Mono', 'Fira Code', monospace;
        font-size: 13px;
        color: #e2e8f0;
        overflow-x: auto;
      }
      .api-details .api-label {
        color: #94a3b8;
        font-weight: 600;
        display: inline-block;
        min-width: 140px;
      }
      .api-details .api-row {
        margin: 4px 0;
      }
      .api-details .api-body {
        margin-top: 8px;
        padding: 8px;
        background: #0f172a;
        border-radius: 4px;
        white-space: pre-wrap;
        word-break: break-all;
      }
      .bug-field {
        margin: 8px 0;
        font-size: 14px;
      }
      .bug-retest {
        margin-top: 16px;
        padding: 12px;
        background: #f8fafc;
        border-radius: 6px;
        border: 1px solid #e2e8f0;
      }
      .retest-prompt {
        margin-top: 8px;
      }
      .retest-prompt p {
        margin: 4px 0;
        font-size: 14px;
      }
      .retest-prompt ol {
        margin: 8px 0 12px 20px;
      }
      .retest-prompt li {
        margin: 4px 0;
        font-size: 14px;
      }
      .copy-retest {
        margin-top: 8px;
      }
      .bug-field strong {
        display: inline-block;
        min-width: 180px;
        color: #222;
      }
      .bug-steps ol {
        margin: 8px 0 8px 20px;
      }
      .bug-steps li {
        margin: 4px 0;
        font-size: 14px;
      }
      .bug-screenshot {
        margin: 16px 0;
        position: relative;
      }
      .bug-screenshot img {
        max-width: 100%;
        border: 1px solid #e2e8f0;
        border-radius: 8px;
      }

      /* Copy buttons */
      .copy-btn {
        display: inline-flex;
        align-items: center;
        gap: 4px;
        padding: 4px 10px;
        border: 1px solid #d1d5db;
        border-radius: 6px;
        background: #f9fafb;
        color: #6b7280;
        font-size: 12px;
        font-weight: 500;
        cursor: pointer;
        transition: all 0.15s ease;
        white-space: nowrap;
      }
      .copy-btn:hover {
        background: #f3f4f6;
        border-color: #9ca3af;
        color: #374151;
      }
      .copy-btn.copied {
        background: #dcfce7;
        border-color: #86efac;
        color: #166534;
      }
      .copy-btn svg {
        width: 14px;
        height: 14px;
        flex-shrink: 0;
      }
      .bug-header-actions {
        margin-left: auto;
      }
      .ac-item-header {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 6px;
      }
      .ac-item-header .copy-btn {
        margin-left: auto;
      }
      .bug-screenshot .copy-btn {
        position: absolute;
        top: 8px;
        right: 8px;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(4px);
      }
      .bug-screenshot .copy-btn:hover {
        background: #fff;
      }

      /* Footer */
      .footer {
        margin-top: 40px;
        padding-top: 20px;
        border-top: 2px solid #e0e0e0;
        font-size: 14px;
        color: #555;
      }
      .footer h2 {
        color: #333;
      }
      .footer h3 {
        color: #333;
        margin-top: 20px;
      }
      .footer ul {
        margin: 8px 0 16px 20px;
      }

      /* Spec Quality Gate */
      .spec-quality-banner {
        border-radius: 8px;
        padding: 20px 24px;
        margin: 16px 0 12px;
        color: #fff;
        display: flex;
        align-items: center;
        justify-content: space-between;
        flex-wrap: wrap;
        gap: 12px;
      }
      .spec-quality-banner.green {
        background: #16a34a;
      }
      .spec-quality-banner.yellow {
        background: #f59e0b;
      }
      .spec-quality-banner.red {
        background: #dc2626;
      }
      .spec-quality-banner .verdict-label {
        font-size: 18px;
        font-weight: 700;
        letter-spacing: 0.5px;
      }
      .spec-quality-banner .verdict-score {
        font-size: 28px;
        font-weight: 700;
      }
      .spec-quality-banner .verdict-ceiling {
        font-size: 14px;
        opacity: 0.92;
      }
      .spec-quality-banner .verdict-note {
        width: 100%;
        font-size: 13px;
        opacity: 0.95;
        border-top: 1px solid rgba(255, 255, 255, 0.3);
        padding-top: 8px;
        margin-top: 4px;
      }
      .rubric-status {
        display: inline-block;
        padding: 2px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: 600;
        text-transform: uppercase;
      }
      .rubric-status.yes {
        background: #dcfce7;
        color: #166534;
      }
      .rubric-status.partial {
        background: #fef3c7;
        color: #92400e;
      }
      .rubric-status.no {
        background: #fee2e2;
        color: #991b1b;
      }
      .spec-sublist {
        background: #fff;
        border-radius: 8px;
        padding: 14px 24px;
        margin: 8px 0 16px;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
      }
      .spec-sublist h4 {
        margin: 4px 0 10px;
        font-size: 13px;
        color: #475569;
        text-transform: uppercase;
        letter-spacing: 0.5px;
      }
      .spec-sublist ul {
        margin: 0;
        padding-left: 20px;
      }
      .spec-sublist li {
        margin: 4px 0;
        font-size: 13px;
        color: #334155;
      }
      .supplement-type {
        display: inline-block;
        padding: 1px 8px;
        border-radius: 4px;
        background: #e2e8f0;
        color: #475569;
        font-size: 11px;
        font-weight: 600;
        text-transform: uppercase;
        margin-right: 6px;
      }
    </style>
  </head>
  <body>
    <!-- HEADER -->
    <h1>Test Report: [Feature Name]</h1>
    <div class="meta">
      <span><strong>Date:</strong> YYYY-MM-DD</span>
      <span><strong>Environment:</strong> [Environment name] ([URL])</span>
      <span><strong>Branch:</strong> [branch]</span>
      <span><strong>Tester:</strong> Claude AI (Senior QA)</span>
      <span><strong>Browser:</strong> Chromium (Playwright MCP)</span>
    </div>

    <!-- SECTION 1: SPEC QUALITY GATE -->
    <!--
      Rendered from spec-gate.json (written in Phase 1).
      Banner class is one of: green / yellow / red.
      The .verdict-note line and .spec-sublist blocks below the banner are
      conditional — render only when the underlying JSON has non-empty data.
    -->
    <h2>Spec Quality</h2>
    <div class="spec-quality-banner [green|yellow|red]">
      <span class="verdict-label">[GREEN|YELLOW|RED]</span>
      <span class="verdict-score">[N]%</span>
      <span class="verdict-ceiling">[Trust ceiling: 60% | Trust ceiling: 35% | No cap]</span>
      <!-- Show this line only for YELLOW / RED -->
      <div class="verdict-note">Verdicts in this report are conditional — see gaps below.</div>
    </div>
    <table>
      <thead>
        <tr>
          <th>#</th>
          <th>Criterion</th>
          <th>Status</th>
          <th>Score</th>
          <th>Evidence / Gap</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>1</td>
          <td>Scope</td>
          <td><span class="rubric-status [yes|partial|no]">[yes|partial|no]</span></td>
          <td>[100%|50%|0%]</td>
          <td>[quote or gap description]</td>
        </tr>
        <!-- Rows 2-8: Acceptance criteria, Happy path, Error states, Edge cases, Preconditions, Dependencies, Visual/UI rules -->
      </tbody>
    </table>
    <!-- Gaps — render only when at least one criterion is partial or no -->
    <div class="spec-sublist">
      <h4>Gaps</h4>
      <ul>
        <li><strong>[Criterion name]</strong> — [one-line gap description]</li>
      </ul>
    </div>
    <!-- Cross-module contradictions — render only when spec-gate.json.cross_module.contradictions is non-empty -->
    <div class="spec-sublist">
      <h4>Cross-module contradictions</h4>
      <ul>
        <li>
          <strong>[terms|state_transitions|field_rules]</strong> — [summary].
          Primary: "[quote]". Secondary: "[quote]"
          (<a href="[secondary_source]">source</a>)
        </li>
      </ul>
    </div>
    <!-- Supplements — render only when spec-gate.json.supplements.rounds_used > 0 -->
    <div class="spec-sublist">
      <h4>Supplements used</h4>
      <ul>
        <li>
          <span class="supplement-type">[Confluence|Jira|Testomat|Text]</span>
          <a href="[url]">[ref]</a> — [summary] <em>(round [1|2])</em>
        </li>
      </ul>
    </div>
    <!-- Accepted assumptions — render only when spec-gate.json.assumptions_accepted is non-empty -->
    <div class="spec-sublist">
      <h4>Accepted assumptions</h4>
      <ul>
        <li>[assumption text]</li>
      </ul>
    </div>

    <!-- SECTION 2: SUMMARY -->
    <h2>Summary</h2>
    <div class="summary-grid">
      <div class="summary-card total">
        <div class="value">[N]</div>
        <div class="label">Total AC</div>
      </div>
      <div class="summary-card pass">
        <div class="value">[N]</div>
        <div class="label">Passed</div>
      </div>
      <div class="summary-card fail">
        <div class="value">[N]</div>
        <div class="label">Failed</div>
      </div>
      <div class="summary-card blocked">
        <div class="value">[N]</div>
        <div class="label">Blocked</div>
      </div>
      <div class="summary-card pass">
        <div class="value">[N]%</div>
        <div class="label">Pass Rate</div>
      </div>
      <div class="summary-card fail">
        <div class="value">[N]</div>
        <div class="label">Bugs Found</div>
      </div>
    </div>

    <!-- SECTION 3: COVERAGE MATRIX -->
    <h2>Test Coverage Matrix</h2>
    <table>
      <thead>
        <tr>
          <th>Area</th>
          <th>AC Points</th>
          <th>Passed</th>
          <th>Failed</th>
          <th>Blocked</th>
          <th>Coverage</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>[Area name]</td>
          <td>AC-001 – 010</td>
          <td>X</td>
          <td>X</td>
          <td>X</td>
          <td>X%</td>
        </tr>
        <tr style="font-weight:700">
          <td>Total</td>
          <td>[N]</td>
          <td>[N]</td>
          <td>[N]</td>
          <td>[N]</td>
          <td>[N]%</td>
        </tr>
      </tbody>
    </table>

    <!-- SECTION 4: PASSED -->
    <h2>Passed ([X] / [Y])</h2>
    <div class="ac-section">
      <div class="ac-item">
        <span class="ac-id">AC-001</span>
        <span class="badge badge-pass">PASS</span>
        <span class="ac-title">[AC title text]</span>
        <div class="ac-details">
          <p>[1-2 sentence summary of what was tested and observed]</p>
        </div>
      </div>
    </div>

    <!-- SECTION 5: FAILED -->
    <h2>Failed ([X] / [Y])</h2>
    <div class="ac-section">
      <div class="ac-item">
        <div class="ac-item-header">
          <span class="ac-id">AC-XXX</span>
          <span class="badge badge-fail">FAIL</span>
          <span class="ac-title">[AC title text]</span>
          <button class="copy-btn" onclick="copyAcForJira(this)" title="Copy as Jira wiki markup">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="9" y="9" width="13" height="13" rx="2" />
              <path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1" />
            </svg>
            Copy bug
          </button>
        </div>
        <div class="ac-details">
          <p><strong>Steps performed:</strong></p>
          <ol>
            <li>[Exact step 1]</li>
            <li>[Exact step 2]</li>
          </ol>
          <p><strong>Expected:</strong> [expected behavior per AC]</p>
          <p><strong>Actual:</strong> [actual observed behavior with specifics]</p>
          <p><strong>Related bug:</strong> BUG-XXX</p>
          <div class="bug-screenshot">
            <button class="copy-btn" onclick="copyImageToClipboard(this)" title="Copy image to clipboard">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="3" y="3" width="18" height="18" rx="2" />
                <circle cx="8.5" cy="8.5" r="1.5" />
                <path d="M21 15l-5-5L5 21" />
              </svg>
              Copy img
            </button>
            <img src="data:image/png;base64,..." alt="Bug screenshot" />
          </div>
        </div>
      </div>
    </div>

    <!-- SECTION 6: BLOCKED -->
    <h2>Blocked ([X] / [Y])</h2>
    <div class="ac-section">
      <div class="ac-item">
        <span class="ac-id">AC-XXX</span>
        <span class="badge badge-blocked">BLOCKED</span>
        <span class="ac-title">[AC title text]</span>
        <div class="ac-details">
          <p><strong>Reason:</strong> [why this could not be tested]</p>
        </div>
      </div>
    </div>

    <!-- SECTION 7: BUGS -->
    <h2>Bugs ([N])</h2>
    <div class="bug-card major">
      <div class="bug-header">
        <h3>BUG-001: [Clear, descriptive title]</h3>
        <span class="severity severity-major">Major</span>
        <span class="badge priority-high">High Priority</span>
        <span class="error-type error-type-backend">Backend</span>
        <div class="bug-header-actions">
          <button class="copy-btn" onclick="copyBugForJira(this)" title="Copy as Jira wiki markup">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="9" y="9" width="13" height="13" rx="2" />
              <path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1" />
            </svg>
            Copy bug
          </button>
        </div>
      </div>
      <div class="bug-field"><strong>AC Reference:</strong> AC-XXX</div>
      <div class="bug-field"><strong>Error Type:</strong> Backend</div>
      <div class="bug-field"><strong>Priority:</strong> High / Medium / Low</div>
      <div class="bug-field"><strong>Impact:</strong> [Who, what, business impact, user count]</div>
      <div class="bug-field">
        <strong>Environment:</strong> [Environment] ([URL]) | Chromium | 1920x1080 | [Role]
      </div>
      <div class="bug-field">
        <strong>Impact on Other Areas:</strong> [Dependencies, shared logic, potential bugs in other modules]
      </div>
      <div class="bug-field"><strong>Preconditions:</strong> [Required state]</div>
      <div class="bug-field"><strong>Steps to Reproduce:</strong></div>
      <div class="bug-steps">
        <ol>
          <li>[Exact step with URL/element]</li>
          <li>[Exact step]</li>
          <li>[Exact step]</li>
          <li>[Exact step — observe the bug]</li>
        </ol>
      </div>
      <div class="bug-field"><strong>Expected Result:</strong> [Per AC/specification]</div>
      <div class="bug-field"><strong>Actual Result:</strong> [Specific values, statuses, visual state]</div>
      <div class="bug-screenshot">
        <button class="copy-btn" onclick="copyImageToClipboard(this)" title="Copy image to clipboard">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="18" height="18" rx="2" />
            <circle cx="8.5" cy="8.5" r="1.5" />
            <path d="M21 15l-5-5L5 21" />
          </svg>
          Copy img
        </button>
        <img src="data:image/png;base64,..." alt="BUG-001 screenshot" />
      </div>
      <div class="bug-field"><strong>Console Errors:</strong> [JS errors or "None observed"]</div>

      <!-- API Details — MANDATORY for Backend/Both error types, omit for Frontend-only -->
      <div class="api-details">
        <div class="api-row"><span class="api-label">Request:</span> POST /api/v1/endpoint</div>
        <div class="api-row"><span class="api-label">Request Body:</span> {"id": "123"}</div>
        <div class="api-row"><span class="api-label">Response Code:</span> 500 Internal Server Error</div>
        <div class="api-row"><span class="api-label">Response Body:</span></div>
        <div class="api-body">
          { "error": "Internal Server Error", "message": "Error details", "statusCode": 500 }
        </div>
      </div>

      <div class="bug-field"><strong>Suggested Fix Area:</strong> [File/component/API path]</div>
      <div class="bug-field"><strong>Workaround:</strong> [Description or "None"]</div>
      <div class="bug-field bug-retest">
        <strong>Re-test Prompt:</strong>
        <div class="retest-prompt">
          <p>After pulling the latest changes from [branch-name], verify the fix:</p>
          <ol>
            <li>[Verification step 1]</li>
            <li>[Verification step 2]</li>
            <li>[Expected behavior after fix]</li>
          </ol>
          <button class="copy-btn copy-retest" onclick="copyRetestPrompt(this)" title="Copy re-test prompt">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="9" y="9" width="13" height="13" rx="2" />
              <path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1" />
            </svg>
            Copy Re-test Prompt
          </button>
        </div>
      </div>
    </div>

    <!-- SECTION 8: ENVIRONMENT -->
    <div class="footer">
      <h2>Test Environment &amp; Data</h2>
      <ul>
        <li><strong>Test user:</strong> [name, email, role]</li>
        <li><strong>Pre-existing data:</strong> [system state before testing]</li>
        <li><strong>Data created:</strong> [what was created + cleanup status]</li>
        <li><strong>Data modified:</strong> [what was changed + restoration status]</li>
      </ul>
      <h3>Notes &amp; Recommendations</h3>
      <ul>
        <li>[Quality observations]</li>
        <li>[Priority fixes]</li>
        <li>[Additional testing needed]</li>
        <li>[Risks]</li>
      </ul>
    </div>
    <script>
      function flashCopied(btn) {
        const origHTML = btn.innerHTML;
        btn.classList.add('copied');
        btn.innerHTML =
          '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6L9 17l-5-5"/></svg> Copied!';
        setTimeout(() => {
          btn.classList.remove('copied');
          btn.innerHTML = origHTML;
        }, 2000);
      }

      function copyAcForJira(btn) {
        const item = btn.closest('.ac-item');
        const id = item.querySelector('.ac-id')?.textContent?.trim() || '';
        const status = item.querySelector('.badge')?.textContent?.trim() || '';
        const title = item.querySelector('.ac-title')?.textContent?.trim() || '';
        const details = item.querySelector('.ac-details');
        let jira = `h2. [${id}] ${status}: ${title}\n\n`;
        if (details) {
          details.querySelectorAll(':scope > p, :scope > ol').forEach(el => {
            if (el.tagName === 'OL') {
              el.querySelectorAll('li').forEach(li => {
                jira += `# ${li.textContent.trim()}\n`;
              });
              jira += '\n';
            } else {
              const strong = el.querySelector('strong');
              if (strong) {
                jira += `*${strong.textContent.trim()}* ${el.textContent.replace(strong.textContent, '').trim()}\n\n`;
              } else {
                jira += `${el.textContent.trim()}\n\n`;
              }
            }
          });
        }
        navigator.clipboard.writeText(jira.trim()).then(() => flashCopied(btn));
      }

      function copyBugForJira(btn) {
        const card = btn.closest('.bug-card');
        const bugTitle = card.querySelector('.bug-header h3')?.textContent?.trim() || '';
        const severity = card.querySelector('.severity')?.textContent?.trim() || '';
        const priority =
          card.querySelector('.priority-high, .priority-medium, .priority-low')?.textContent?.trim() || '';
        const errorType = card.querySelector('.error-type')?.textContent?.trim() || '';

        let jira = `h2. ${bugTitle}\n\n`;
        jira += `*Severity:* ${severity}\n`;
        if (priority) jira += `*Priority:* ${priority}\n`;
        if (errorType) jira += `*Error Type:* ${errorType}\n`;
        jira += '\n----\n\n';

        card.querySelectorAll('.bug-field:not(.bug-retest)').forEach(field => {
          const strong = field.querySelector('strong');
          if (!strong) return;
          const label = strong.textContent.trim().replace(/:$/, '');
          if (label === 'Steps to Reproduce') return;
          const clone = field.cloneNode(true);
          clone.querySelector('strong').remove();
          const value = clone.textContent.trim();
          jira += `*${label}:* ${value}\n\n`;
        });

        const steps = card.querySelector('.bug-steps ol');
        if (steps) {
          jira += '*Steps to Reproduce:*\n';
          steps.querySelectorAll('li').forEach(li => {
            jira += `# ${li.textContent.trim()}\n`;
          });
          jira += '\n';
        }

        const apiDetails = card.querySelector('.api-details');
        if (apiDetails) {
          jira += '*API Details:*\n{code:none}\n';
          apiDetails.querySelectorAll('.api-row').forEach(row => {
            jira += `${row.textContent.trim()}\n`;
          });
          const apiBody = apiDetails.querySelector('.api-body');
          if (apiBody) {
            jira += `\nResponse Body:\n${apiBody.textContent.trim()}\n`;
          }
          jira += '{code}\n\n';
        }

        const retestBlock = card.querySelector('.bug-retest .retest-prompt');
        if (retestBlock) {
          jira += '----\n\n*Re-test Prompt:*\n';
          retestBlock.querySelectorAll('p, ol').forEach(el => {
            if (el.tagName === 'OL') {
              el.querySelectorAll('li').forEach(li => {
                jira += `# ${li.textContent.trim()}\n`;
              });
            } else if (el.tagName !== 'BUTTON' && !el.querySelector('button')) {
              jira += `${el.textContent.trim()}\n\n`;
            }
          });
        }

        navigator.clipboard.writeText(jira.trim()).then(() => flashCopied(btn));
      }

      async function copyImageToClipboard(btn) {
        let img = null;
        const container = btn.closest('.bug-screenshot') || btn.closest('.screenshot-container');
        if (container) {
          img = container.querySelector('img');
        }
        if (!img) {
          let el = btn.previousElementSibling;
          while (el && el.tagName !== 'IMG') el = el.previousElementSibling;
          img = el;
        }
        if (!img) return;
        try {
          const canvas = document.createElement('canvas');
          const ctx = canvas.getContext('2d');
          canvas.width = img.naturalWidth || img.width;
          canvas.height = img.naturalHeight || img.height;
          ctx.drawImage(img, 0, 0);
          const blob = await new Promise((resolve, reject) => {
            canvas.toBlob(b => (b ? resolve(b) : reject(new Error('toBlob failed'))), 'image/png');
          });
          await navigator.clipboard.write([new ClipboardItem({ 'image/png': blob })]);
          flashCopied(btn);
        } catch (e) {
          console.error('Copy image failed:', e);
          const origHTML = btn.innerHTML;
          btn.innerHTML =
            '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg> Error';
          setTimeout(() => {
            btn.innerHTML = origHTML;
          }, 2000);
        }
      }

      function copyRetestPrompt(btn) {
        const retestBlock = btn.closest('.bug-retest') || btn.closest('.bug-field');
        const prompt = retestBlock.querySelector('.retest-prompt') || retestBlock.querySelector('.bug-field-value');
        if (!prompt) return;
        let jira = '*Re-test Prompt:*\n';
        prompt.querySelectorAll('p, ol').forEach(el => {
          if (el.tagName === 'OL') {
            el.querySelectorAll('li').forEach(li => {
              jira += `# ${li.textContent.trim()}\n`;
            });
          } else if (el.tagName !== 'BUTTON' && !el.querySelector('button')) {
            jira += `${el.textContent.trim()}\n\n`;
          }
        });
        if (jira === '*Re-test Prompt:*\n') {
          const textParts = [];
          prompt.childNodes.forEach(node => {
            if (node.nodeType === 3) {
              const t = node.textContent.trim();
              if (t) textParts.push(t);
            }
          });
          if (textParts.length > 0) jira += textParts.join(' ') + '\n';
          const ol = prompt.querySelector('ol');
          if (ol) {
            ol.querySelectorAll('li').forEach(li => {
              jira += `# ${li.textContent.trim()}\n`;
            });
          }
        }
        navigator.clipboard.writeText(jira.trim()).then(() => flashCopied(btn));
      }
    </script>
  </body>
</html>
```

</details>
