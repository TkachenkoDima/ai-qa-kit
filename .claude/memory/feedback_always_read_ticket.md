---
name: always-read-ticket
description: Always read the Jira user story before and during testing — check AC, description, comments, linked tickets. Don't rely on memory or summaries alone.
type: feedback
---

Before starting any QA testing session:
1. Read the full Jira ticket (description, AC checklist, comments, linked issues)
2. Cross-reference AC items with test cases — every AC must have at least one test
3. Check comments for clarifications, scope changes, or dev notes
4. Re-read the ticket after testing to verify nothing was missed

Don't rely on conversation context or prior summaries — always fetch the live ticket.
