---
name: bug-comment-format
description: Preferred format for Jira rejection comments — emoji-prefixed bug cards with inline curl evidence, no tables, no wiki markup blocks.
type: feedback
---

## Jira Rejection Comment Format

Each bug is a standalone block with emoji severity prefix, title, description, curl evidence, expected, and fix. No tables, no `{code}` wiki blocks — plain text with backtick inline code.

### Template

```
🔴 BUG-XXX: Title (for blockers/major)
🟡 BUG-XXX: Title (for minor/low)

  Description of what happens in 1-2 sentences.

curl -X POST /api/v1/...
  -d '{ ... }'
→ actual response

  Expected: what should happen
  Fix: suggested fix (brief, developer-friendly)
```

### Rules
- 🔴 = must fix before Done (Major/High)
- 🟡 = can go to backlog (Minor/Low-Medium)
- Indent description and expected/fix lines with 2 spaces
- Curl commands shown as-is (no code block wrappers)
- Response shown with → arrow prefix
- Keep each bug self-contained — reader should understand without scrolling elsewhere
- No summary tables — just the sequential bug cards
- End with a recommendation line if needed
