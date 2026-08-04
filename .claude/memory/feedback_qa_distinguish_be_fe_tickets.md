---
name: Manual QA — separate BE-testable vs FE-testable findings; post to the right ticket
description: When a feature has split BE/FE Jira tickets, file bugs on the ticket whose layer owns the fix; never mix FE rendering bugs into a BE ticket
type: feedback
---
When a feature has split tickets (BE + FE — e.g. one Jira ticket for backend implementation, another for frontend), QA findings must be posted to the ticket whose layer owns the fix. Mixing FE rendering bugs into a BE ticket creates communication problems for the team — backend devs see UI bugs they can't action, and FE devs don't see the bugs that belong to them.

**Why:** Originally observed when QA comments with multiple FE bugs (countdown component, dropdown items, page-size default, empty-state CTA, wrong-prefix rendering) landed on a BE ticket. The team reported "communication problems inside the team."

**How to apply:**

1. **Before testing,** identify the ticket type:
   - Read the Jira ticket. If the title/labels/components say `[BE]`, `[FE]`, "Backend", "Frontend", treat that as the layer scope.
   - Check Confluence for a sibling ticket on the other layer.
   - Note which AC items are BE-observable (API shape, response codes, status codes, auth, query/sort/filter param handling, default page size if BE controls it, role-based authorization) vs FE-observable (rendering, copy, navigation, modal behavior, dropdown items, layout, prefill, mobile, empty-state visuals).

2. **During testing**, mentally tag each finding:
   - **BE finding** = something a curl can verify (wrong response shape, wrong status, wrong default `limit` from API, missing auth check). Test via Swagger or `curl` first; the browser is just a viewer.
   - **FE finding** = something only visible in the rendered UI (component shows static date instead of countdown, extra menu items, missing CTA, wrong copy, broken prefill). The bug is in the React code, not the API.
   - **Ambiguous** (e.g. page size default) = note both possibilities in the bug, and clearly say "investigate which side owns this."

3. **When posting QA comments,** post each bug to the ticket whose layer owns it. If a bug is ambiguous, note that explicitly and tag both BE/FE leads or pick the most likely owner with the caveat called out.

4. **For the comment table itself,** structure TC results to clearly show: which TCs were testing BE behavior (and how — curl? observed via browser indirectly?) and which were testing FE rendering. A BE ticket QA comment should largely cite API-level evidence; a FE ticket QA comment should cite UI-level evidence.

5. **If a mixup happens,** post a follow-up comment on the wrong ticket acknowledging the mix-up and pointing to the corrected comment on the right ticket.
