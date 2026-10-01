# Fun facts

Small, verified oddities in the code. Each one can be checked directly in the files cited.

## The logo is a button

The Aurus logo in the dashboard header is not decoration. Its `<img>` tag carries `id="escalateBtn"` in `static/index.html`, styled with `cursor:pointer`, and a click listener runs `runEscalation`, which posts to `POST /tickets/escalate` and reports the result in a banner and toast. The test that pins the wiring, `test_dashboard_targets_the_real_endpoints`, asserts the string `/tickets/escalate` appears in the page.

There is one small mismatch between the control and the chrome around it. While the request is in flight the logo shows nothing, because the busy helper `setBusy` is built for real buttons and tries to swap the element's content for a spinner and a "Syncing…" label; an `<img>` cannot hold child nodes, so that path is inert. The aftermath is loud, though — a success, info, or error banner and a matching toast. Only the in-flight state is silent.

## The SLA table lives twice

`_SLA_HOURS` in `store.py` and `SLA_HOURS` in `static/index.html` are two hand-maintained copies of the same table: low 72, medium 24, high 8, critical 4 hours. There is no build step and no shared module between backend and frontend, so the copies agree only as long as someone remembers to edit both. The dashboard even has a fallback — `slaHoursFor` returns 24 for an unknown priority — so the two copies could drift apart and the UI would keep rendering plausible-looking SLA times.

## String-matching an em dash

The startup initialization routine in `store.py` finds the preconfigured critical ticket by comparing its exact title: `Critical: Authentication service down — all users locked out`. On a match it rewrites that ticket's SLA deadline to two hours in the past. The em dash inside that title is a real U+2014 character, and it is load-bearing: rename the ticket, or swap the dash for a hyphen, and the backdating step quietly stops working while the ticket still renders as freshly created. The title is effectively an undocumented ID, and since the history was re-created on 30 September 2026 that coupling lives in one place only. The escalation test that used to look the startup ticket up by the same string, `test_seed_critical_ticket_escalates_immediately`, is gone from the history, and the six tests that replaced it build and backdate their own tickets through the `_create_ticket` and `_breach_sla` helpers.

## Zero TODOs

There is not a single `TODO`, `FIXME`, or `HACK` comment anywhere in the source. The current implementation considerations are documented in the [Known gaps](background--known-gaps) page, so engineers can see their locations and impact without searching through inline comments.

## The branch history is 29 minutes long

Every commit reachable from a branch is stamped on the evening of 30 September 2026: the initial commit at 23:16:29 and the escalation commit at 23:45:07, twenty-nine minutes apart. The reflog shows the seams. The initial commit was amended 21 minutes after it was created, and the escalation feature was committed twice, once as 9bfd461 on the abandoned branch `issue-1-sla-auto-escalation` and then as 34a7697 on `feature/sla-auto-escalation` eighteen minutes later, so the same subject line appears twice in the reflog with different contents — 122 insertions against 110. The ten commits of 28 and 29 September, the `demo-baseline` experiment, and the two pull requests are all reflog archaeology now, readable by hash rather than from a branch. The timeline is on the [Lore](lore) page; the proportions on [By the numbers](by-the-numbers).
