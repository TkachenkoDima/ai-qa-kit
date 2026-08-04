---
name: When user asks for a test re-setup, set up prerequisites only — let them drive the trigger + verification
description: For QA re-tests, the user sometimes wants Claude to set up preconditions (users, records, supporting data) and stop. Don't proceed to the actual trigger or evidence collection.
type: feedback
---
When the user asks me to "create the data, then…" or "set up data for me to test manually" — set up the preconditions only, then stop and hand over IDs/credentials/tokens. Do **not** auto-fire the trigger action, don't poll for results, don't take screenshots. They want to drive the rest themselves.

**Why:** Originally called out during a re-test where I had executed the trigger action myself and was about to verify results; the user interrupted with "set up the data and do no more". They want to perform the final action and verification in the UI themselves so they trust the result first-hand.

**How to apply:** Default to "stop after setup" whenever the user wants to "manually test" / "retest myself" / "do it on my side". After setup, hand over a compact summary: every user (email, role, password / token, userId), entities created, and any `curl` commands they could use to trigger the action themselves. Do not start the trigger.
