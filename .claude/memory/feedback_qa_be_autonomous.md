---
name: Manual QA — be autonomous, don't bottleneck on user clicks
description: During manual QA sessions, drive setup yourself (Playwright + APIs) instead of asking the user to click steps; only stop for genuine blockers
type: feedback
---
When running a manual QA session via Playwright MCP, drive every step yourself — log in, fill forms, perform actions, switch accounts, etc. The user is **not** the manual operator; the agent is. Asking the user to "log in and click X" repeatedly is a productivity hit.

**Allowed autonomous actions:**
- Use any non-fixture account freely — see `feedback_no_fixture_users_in_manual_qa.md`
- Use the project's Admin API (URL from `qa-config.yml`) directly via curl/fetch when seeding data is faster that way
- Sign up brand-new users + create companies + approve onboarding via API when existing accounts don't fit the scenario
- Switch between accounts in separate Playwright browser tabs/contexts
- Retry stuck Playwright fills with alternate strategies (focus + type, evaluate JS, keyboard-only flow) before reporting "couldn't fill"

**When to actually pause for the user:**
- A genuine platform-level blocker (e.g. needed feature isn't built — like the awarding workflow)
- A destructive action (mass deletion, prod-like change)
- Ambiguity in spec interpretation that needs a product call
- A bug discovery that fundamentally changes the scope

**Why:** The user's explicit ask was "you can run admin or whatever on you side, check available accounts" and "in case you struggle with users — just create a new one with company and do it all with API." Manual QA = browser-observable behavior, but the *driver* of the browser is the agent.

**How to apply:** Default to "I'll handle it." Only escalate when there's no path forward without user help.
