---
name: Never commit without explicit request
description: Never run git commit unless the user explicitly says "commit" — do not infer intent from ambiguous confirmations
type: feedback
---
Never run `git commit` unless the user explicitly asks to commit. Saying "go ahead", "yep", or similar is NOT a commit request — it may refer to something else entirely.

**Why:** User was frustrated when a commit was made based on an ambiguous "go ahead" response. The user did not intend a commit and it was made to the wrong context.

**How to apply:** When changes are staged or modified, do NOT default to committing. Only commit when the user says something unambiguous like "commit this", "make a commit", "/commit", etc. If unsure, ask what the user wants to do.
