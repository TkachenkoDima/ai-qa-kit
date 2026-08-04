# Edge Cases

Non-obvious scenarios that historically break or get missed. Each AC matrix should consider whether any of these apply.

## Format

```
## EC-NNN: <Title>

**Scenario:** <one-line description>
**Expected:** <what should happen>
**Why this matters:** <real-world reason — keeps the case from being deprioritized>
**Historical bug (if known):** <ticket-id and brief>
```

## Examples

## EC-001: Concurrent action by same user on same entity

**Scenario:** User has two tabs open, performs the same action in both within 1 second.
**Expected:** Second action rejected with a clear conflict error; first action persists.
**Why this matters:** Real users do this. Without an explicit check, creates phantom or duplicate records.

## EC-002: Filter with no results

**Scenario:** User filters by criteria matching zero records.
**Expected:** Empty state with clear "No items match your filters" message + button to clear filters.
**Common AI mistake:** Reports "filter works" because zero rows is technically valid — but doesn't check that the empty state message appears.

## EC-003: Form left open in inactive tab for >30 minutes

**Scenario:** User starts filling a form, switches tabs for >30min (session times out), returns to submit.
**Expected:** Either form auto-saves and resumes after re-auth, OR shows clear "session expired" with no silent data loss.
**Why this matters:** Common user behavior; silent data loss = bad reviews.

## Your edge cases go below

Add as they're discovered. Cross-reference Jira bugs when they relate.
