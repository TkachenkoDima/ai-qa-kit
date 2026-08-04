---
name: qa-comment-workflow
description: After QA testing a Jira ticket, prepare a structured QA Review comment in ADF format matching the project's QA Review template, show for review, then post to Jira after user confirms.
type: feedback
---

After testing a Jira ticket, always prepare a QA Review comment and post it to Jira (after user confirmation). The project's QA Review template defines the exact format; this rule covers the universal structure:

1. **Header**: Bold title "QA Review — <TICKET-ID>: Title", Environment with code-formatted URL, Date | Type line
2. **Result summary**: Bold "Result: X/Y PASS | Z FAIL | W BLOCKED"
3. **Test Plan table**: Columns: #, AC, Test Case, Result — map each TC to the AC it covers
4. **AC Coverage**: Which ACs were verified, which are code-level only
5. **Bugs section**: 🔴 for must-fix (Major/High), 🟡 for backlog (Minor/Low). Each bug: title, description, curl evidence in code block, expected, fix suggestion
6. **Blocked section** (if any): 🚫 prefix with explanation
7. **Observation**: Non-bug findings, cross-cutting issues
8. **Recommendation**: What to fix before Done, what can go to backlog

**Full QA workflow:**
1. Read the Jira ticket (description, AC, comments)
2. Prepare a test plan (TC list mapped to ACs) and **show it to the user for approval before executing**
3. After user confirms the plan → run tests via `qa-manual-tester` agent
4. Prepare QA Review comment in ADF format (per project's template)
5. Show the comment for review
6. Post to Jira after user confirms

**Why:** User wants to review the test plan before execution starts, and review the comment before it's posted. Don't skip straight to testing without plan approval.

**How to apply:** Every QA testing session — show plan first, get approval, test, show comment, get approval, post.
