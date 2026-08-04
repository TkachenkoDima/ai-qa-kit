---
name: playwright-qa
description: 'Playwright MCP QA knowledge base — HTML report generation, bug card format, report structure, and HTML template. Covers report sections (summary, coverage matrix, passed/failed/blocked, bugs, environment), severity/priority levels, mandatory bug fields, copy-to-clipboard buttons, base64 screenshot embedding, and re-test prompts.'
allowed-tools: Read
---

# Playwright QA Knowledge

Reference documentation for generating structured HTML test reports with Playwright MCP.

## When to Activate

Load this knowledge when:

- Generating QA test reports (`tests/qa-sessions/<kind>/<id>/report.html`)
- Creating bug cards with severity/priority
- Building HTML reports with embedded screenshots
- Working with Playwright MCP testing workflow report phase
- Files matching `tests/qa-sessions/**`

## Reference Files

| File                                                | Topic                                                         |
| --------------------------------------------------- | ------------------------------------------------------------- |
| `.claude/memory/qa-report-structure.md`           | Report structure: 7 sections, CSS design system, copy buttons |
| `.claude/memory/qa-bug-guidelines.md`             | Bug card mandatory fields, severity/priority levels, re-test  |
| `.claude/memory/qa-report-template.md`            | Full HTML template with CSS, JavaScript, placeholder values   |
| `.claude/memory/qa-optimization.md`               | Report performance optimization (size limits, lazy assets)    |

## Quick Reference

- Session folder: `tests/qa-sessions/<kind>/<id>/` (ticket / regression / exploratory — see `qa-manual-tester` agent for resolution rules)
- Report file inside the session: `report.html`
- Screenshots: `<session>/artifacts/bug-001-description.png`
- Screenshots must be base64 embedded (`data:image/png;base64,...`)
- Serve via: `python3 -m http.server 8787` (required for clipboard API)
- Bug severity: Critical > Major > Minor > Trivial
- Bug priority: High > Medium > Low (independent of severity)
- Every bug needs: AC reference, steps to reproduce, expected/actual, screenshot, re-test prompt
- Every PASS/FAIL claim needs structured assertion phrasing (no prose)
