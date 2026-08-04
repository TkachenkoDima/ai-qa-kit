# QA Engineer Onboarding

How to use the kit day to day. Read this after `mcp-setup.md` is done.

This guide is written for the QA engineer who will run tests. It assumes the kit is already cloned and MCPs are wired.

---

## Day 1: adopt the kit on your project (~30 min, once per project)

You do this once for each project you test. After day 1, you only run tests.

**1. Open Claude Code from the kit root.**

```bash
cd ~/projects/ai-qa-kit
claude
```

**2. In the chat, run:**

```
/qa-init
```

The wizard asks 10-15 questions: project name, environment URLs, Jira project key, Confluence space, Testomat slug, test accounts. Answer each. No domain knowledge or kit internals required.

**3. Generate API tokens (browser, ~5 min).**

The wizard prints links at the end. Open them, create tokens for Atlassian and Testomat, copy each one.

**4. Paste the tokens into `.env`.**

Open the kit's `.env` file directly (do NOT paste tokens into the chat). Fill the placeholders the wizard appended: tokens, test account emails, test account passwords.

**5. Reload your shell and Claude Code.**

```bash
exec $SHELL
```

Then quit and restart Claude Code so the MCP servers see the new tokens.

**6. Run:**

```
/qa-doctor
```

This verifies every connection. When everything is green, it automatically runs `/domain-pack-bootstrap` in the background. That fills the project's "brain" (terminology, user flows, edge cases) from Confluence + Jira + Testomat. Takes 10-15 minutes. No input needed during the bootstrap. Go get coffee.

**Done.** You will not run `/qa-init` again on this project.

---

## Day 2 and onward: test a ticket

This is your normal workflow. One command.

```
test PROJ-1234
```

(or `/test-feature PROJ-1234`)

The AI does the rest:

1. Reads the Jira ticket and the linked Confluence spec.
2. Scores the spec quality. If it's incomplete, it asks you for more links or to accept assumptions, then proceeds.
3. Extracts acceptance criteria and builds a test plan.
4. **Shows you the test plan and waits for your `yes`.** You can reject or ask to add/remove cases here.
5. Logs into the app, executes every test in a real browser, takes screenshots on failures.
6. Generates an HTML report with bug cards (each has steps, expected vs actual, screenshot, console errors, suggested fix area, re-test prompt).
7. Opens the report in your browser.
8. Quietly appends new findings to the project's domain pack so the next session is smarter.

Time per ticket: about 30-40 minutes from start to report.

### File bugs to Jira

After reviewing the report:

```
/report-bug all
```

Files every bug card to Jira with the right severity, priority, AC reference, and screenshot. Or `/report-bug 2` to file just bug #2.

### Skip a session you don't want to file

If after reviewing the report you decide a "bug" is actually expected behavior or duplicates an existing ticket, just don't file it. The report stays on disk under `tests/qa-sessions/PROJ-1234/...` for the record.

---

## Other commands you'll use

| Command | When to use it |
|---------|----------------|
| `/test-feature <ticket>` | Test any ticket. The main command. |
| `/report-bug all` or `/report-bug <N>` | File bugs from the latest report to Jira. |
| `/explore <ticket-or-module>` | Use when `/test-feature` reports the spec is too vague. AI walks the feature blind, you confirm the matrix. |
| `/update-test-artifacts <links> [description]` | Spec changed mid-sprint. Updates test cases in Testomat to match. |
| `/audit-test-labels [module]` | Clean up Testomat labels. Monthly hygiene. |
| `/qa-doctor` | Run if something feels off (AI can't see Jira, network errors, etc.). |
| `/domain-pack-refresh` | Catch up the project brain with new Confluence pages. Run monthly. |

---

## What you do NOT do

These all happen automatically. If you find yourself doing one of these by hand, stop and ask.

- Write test cases by hand. AI generates them per ticket; `/update-test-artifacts` syncs Testomat.
- Fill in the domain pack (glossary, journeys, edge cases). It auto-fills on adoption and grows from your test sessions.
- Write Playwright `.spec.ts` files. The kit does not produce autotests.
- Format bug reports manually. Every bug card already has steps, screenshot, AC reference, re-test prompt.
- Edit YAML configs after `/qa-init`.

---

## What stays your job (do not delegate this)

The AI is fast and consistent. It is not always right. The human decisions are yours.

- **Triage.** AI flags 5 "bugs". You decide which 2 are real, which is a duplicate, which is "by design", which needs a PM call.
- **Prioritization.** Which ticket gets tested first; what severity a bug really is.
- **Spot-check sample.** Realistic AI accuracy is ~90%. Once a week, pick one ticket the AI passed and re-test it yourself. If you find something the AI missed, paste the correction into the chat. The AI logs it to `hallucination-prone.md` and won't miss the same pattern again.
- **Talk to devs and PMs.** Jira comments, Slack threads, sprint reviews. The AI does not replace QA judgment in conversations.

Time saved on execution gets reinvested in these. The QA role moves from "click buttons" to "think + review AI work".

---

## When things break

| Symptom | What to do |
|---------|-----------|
| AI says it can't see Jira / Confluence / Testomat | `/qa-doctor`. Fix whatever it flags. |
| AI hallucinates a test case the spec doesn't say | Reject the plan in Phase 3. Tell it which AC it invented. |
| AI says a feature passed but you see a bug | Paste a 1-line correction in the chat. The AI re-tests and logs the mistake to `hallucination-prone.md`. |
| Browser session hangs | Type `cancel`. Start over with `/test-feature` again. Sessions are independent. |
| Wrong test account used | Tell AI in chat: "use the `<role>` account instead". It re-logins. |
| Report has no screenshots | Validator failed. Check the message in chat. Usually a missing snapshot on a FAIL. |

When nothing else works: `/qa-doctor`, then ask in chat plainly. The AI usually self-diagnoses.

---

## Weekly hygiene (5 min)

Once a week, do this:

1. Pick one ticket the AI passed and re-test by hand. Catch the 10% where AI was wrong.
2. If your team closed a few important bugs in Jira, run `/domain-pack-refresh`. New edge cases pulled in automatically.

---

## Monthly hygiene (15 min)

1. `/audit-test-labels` to clean Testomat labels.
2. `/domain-pack-refresh` (if not already scheduled).
3. Skim `adoptions/<your-project>/domain-pack/hallucination-prone.md`. If you see entries that no longer apply (UI changed, term renamed), delete them. This file works only if it stays accurate.

---

## What to expect, realistically

- **First 1-2 weeks on a new project:** AI is decent but misses project-specific quirks. Your spot-checks catch ~10-15% of cases. Each correction makes the next session smarter.
- **After 1 month:** Domain pack has grown from your sessions. AI catches more edge cases on its own. Spot-check rate drops to ~5%.
- **After 3 months:** AI is well-calibrated to your project. New QAs onboard in 2-3 days by reading the domain pack instead of shadowing for 2-3 weeks.

This is a tool, not a replacement. Treat it like a junior engineer who learns fast but needs supervision until trust is built.
