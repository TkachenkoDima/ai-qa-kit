---
name: qa-jira-comment-after-testing
description: After every QA testing session, post a structured comment on the Jira ticket following the standard QA Review pattern
type: feedback
---

After completing a QA testing session, always post a comment on the Jira ticket with this structure:

1. **Header** — bold title "QA Review — {ticket}: {title}", environment, date, test type
2. **Result summary** — bold one-liner: "Result: X/Y PASS | Z FAIL | W BLOCKED"
3. **Horizontal rule**
4. **Test Plan table** — columns: #, AC, Test Case, Result (PASS/FAIL/BLOCKED)
5. **Horizontal rule**
6. **Bugs Found** — emoji prefix (🟡 minor, 🔴 critical, 🟠 major), bold "BUG-XXX — Severity / Priority (AC ref)", description with cross-references to other tickets if same bug found elsewhere
7. **Blocked section** — 🚫 prefix, explain why blocked and what's needed to unblock
8. **Recommendation** — brief summary of overall status and next steps

**Why:** Developer needs a quick scannable summary directly in the ticket without opening the HTML report. The table format makes it easy to see which AC passed/failed at a glance.

**How to apply:** Post this comment on the Jira ticket immediately after generating the HTML test report. Use markdown format with the `addCommentToJiraIssue` MCP tool. Always ask user for confirmation before posting.
