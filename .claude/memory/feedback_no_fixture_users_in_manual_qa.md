---
name: No fixture users in manual QA
description: User accounts reserved for autotest fixtures are off-limits for manual QA; regular test accounts are fair game
type: feedback
---

# No Fixture Users in Manual QA

**Off-limits for manual QA:**
- Accounts whose email matches the project's fixture-user pattern (defined in `adoptions/<project>/qa-config.yml` → `auth.fixture_user_pattern`, e.g. `e2e-fixture-*@project.test`)
- The "E2E Fixtures Company" (or equivalent fixture data) — its state must remain deterministic for autotests

**Fair game for manual QA:**
- All other test accounts (typically `test-*@project.test`, `qa-test-*@project.test`, or project-specific naming)
- All sandbox companies and test data not owned by the fixture suite

**Why this matters:** Fixture users and the fixture company hold a known, pinned state that autotests rely on. Manual QA actions (submitting forms, changing application state, editing drafts) mutate this state and break the autotest baseline — green tests start failing for reasons unrelated to product changes.

**How to apply:**
- Read the fixture pattern from `qa-config.yml` at session start
- If asked to use a fixture user, refuse and suggest an equivalent non-fixture account
- Manual QA actions on any other `test-*` / `qa-test-*` account are unrestricted — log in, perform any flow, edit drafts, change states freely

**Domain-pack note:** the project's domain pack should document:
- The list of available non-fixture test accounts and their roles
- Whether `@<domain>.test` accounts accept any OTP (common in dev environments) or require real email delivery
- Whether superadmin or admin accounts exist and what they can do
