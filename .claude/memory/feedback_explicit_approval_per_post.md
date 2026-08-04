---
name: explicit-approval-per-jira-post
description: Each individual Jira comment post needs its own explicit user approval, even within a single QA session — a prior approval does not extend to the next post.
type: feedback
---
Each Jira comment post requires its own explicit "yes / go / post" from the user. Approval on a previous round (one ticket) does not carry over to the next post (another ticket), even within the same conversation.

**Why:** Originally called out after a comment was posted without being shown for review first. Drafted comment was correct; the issue was process — treating "user approved similar comment last time" as durable authorization, which it isn't. The user reads the drafted comment as part of their workflow; skipping that step removes their oversight.

**How to apply:** After every QA session, draft the comment in chat → ask explicitly "Shall I post this?" → wait for `yes / post / go` → only then call `addCommentToJiraIssue`. Treat each post as an independent action requiring fresh consent. Same applies to other one-shot side effects (creating Jira tickets, sending Slack messages, etc.).
