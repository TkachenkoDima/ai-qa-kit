---
name: dont-overcall-bugs-during-qa
description: When testing, distinguish honest defects from UX nits, spec-doc disagreements, "not yet implemented" features, and overzealous BLOCKED labels. Don't elevate ambiguity to "bug".
type: feedback
---
When writing QA findings, push back hard on calling something a **bug** unless it's a real defect by a clear definition. Recurring patterns from past QA rounds where findings had to be retracted or downgraded:

## Things that are NOT bugs

1. **AC is silent on the literal copy / wrapper** — e.g., a status row shows extra context like "Closed (date)" when AC only mentions the date. The wrapper isn't forbidden, and the status is already differentiated elsewhere. → Not a bug.
2. **Architecture spec extends/overrides the user-story spec** — e.g., user story lists a feature as "Out of Scope" but architecture explicitly adds it. Dev followed arch. → Not a bug; PM/BA alignment ticket if anything.
3. **Empty state copy is generic but not literally wrong in context** — e.g., a filtered tab shows "No items found" message. The active tab is right above; users read the copy in context. AC just specifies "empty state shown", not the exact wording. → Not a bug.
4. **"Not yet implemented" features that show raw FKs** — e.g., a related entity's UUID rendered in place of a name because the related module isn't built yet. Raw FK is expected until then. **Always ask or check before filing**. → Not a bug, just unimplemented.
5. **BLOCKED label when the code path is verifiable** — if the endpoint returns the correct shape, an edge case unobservable on current data isn't BLOCKED — it's PASS at the code-path level. Reframe as PASS with note.
6. **UX nits with debatable spec interpretation** — e.g., a button "visible-but-disabled" vs spec "feature is not available". Both are defensible. → Observation, not bug.

## When I AM allowed to call it a bug

- **Spec is clear and code clearly violates it** — e.g., AC says "Not specified in this version." literally; FE shows "-" instead. **Bug.**
- **Behavior is broken regardless of spec** — e.g., a button does nothing on click (no nav, no error, no toast). **Bug.**
- **Data binding is wrong** — e.g., one section's header showing another section's content. **Bug.**
- **Functional regression** — e.g., previously rendered text now shows raw UUID in a different view. **Bug.**

## How to apply

When evaluating a finding before writing it as a bug:

1. **Look up the AC verbatim** — does it actually say what I think it says?
2. **Check architecture and ADRs** — do they override the user-story scope?
3. **Compare against another rendering of the same data** — if the field works in view X but not view Y, it's a real defect; if it's broken everywhere, it might be an unimplemented feature.
4. **Ask before filing if uncertain** — better to flag "this looks off, might be a bug or might be intentional" than over-confidently call it a defect.
5. **Use BLOCKED sparingly** — only when the test physically cannot run. "Coverage gap due to missing data" is PASS-with-note, not BLOCKED.

## Why

In a previous QA round, several "bugs" had to be retracted — status wrapper text, dropdown scope, empty state copy, tab contrast, raw FK rendering of an unimplemented feature. Each retraction took rework — better to be honest from the start. Loose bug calls also dilute the credibility of the real defects in the same comment.
