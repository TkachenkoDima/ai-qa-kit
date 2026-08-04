---
name: Manual QA must not inspect codebase
description: QA manual tester agent should never read source code, unit tests, or file paths — only test observable behavior
type: feedback
---

Manual QA testing must be based on observable behavior only — API responses, emails received, UI state, logs.

**Why:** User corrected that as a manual QA tester, you should NOT check codebase and unit tests. Bugs found by reading source code are not valid manual QA findings.

**How to apply:** When launching `qa-manual-tester` agent, explicitly instruct it to NOT read source code files, NOT inspect unit tests, NOT browse the codebase. Only test via API calls, browser, email checks, and log observation. If behavior can't be observed, mark as BLOCKED, not as a code-level bug.
