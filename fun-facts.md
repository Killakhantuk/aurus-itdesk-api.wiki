# Fun facts

Small, verified oddities in the code. Each one can be checked directly in the files cited.

## The logo is a button

The Aurus logo in the dashboard header is not decoration. Its `<img>` tag carries `id="escalateBtn"` in `static/index.html`, styled with `cursor:pointer`, and a click listener runs `runEscalation`, which posts to `POST /tickets/escalate` and reports the result in a banner and toast. The test that pins the wiring, `test_dashboard_targets_the_real_endpoints`, asserts the string `/tickets/escalate` appears in the page.

There is one small mismatch between the control and the chrome around it. While the request is in flight the logo shows nothing, because the busy helper `setBusy` is built for real buttons and tries to swap the element's content for a spinner and a "Syncing…" label; an `<img>` cannot hold child nodes, so that path is inert. The aftermath is loud, though — a success, info, or error banner and a matching toast. Only the in-flight state is silent.

## The SLA table lives twice

`_SLA_HOURS` in `store.py` and `SLA_HOURS` in `static/index.html` are two hand-maintained copies of the same table: low 72, medium 24, high 8, critical 4 hours. There is no build step and no shared module between backend and frontend, so the copies agree only as long as someone remembers to edit both. The dashboard even has a fallback — `slaHoursFor` returns 24 for an unknown priority — so the two copies could drift apart and the UI would keep rendering plausible-looking SLA times.

## String-matching an em dash

The startup initialization routine in `store.py` finds the preconfigured critical ticket by comparing its exact title: `Critical: Authentication service down — all users locked out`. On a match it rewrites that ticket's SLA deadline to two hours in the past. The same literal string is also how the escalation test `test_seed_critical_ticket_escalates_immediately` locates the record before running the scan. The em dash inside that title is load-bearing: rename the ticket, or even swap the dash for a hyphen, and both the backdating step and that test lookup are quietly broken. The title is effectively an undocumented ID.

## Zero TODOs

There is not a single `TODO`, `FIXME`, or `HACK` comment anywhere in the source. The current implementation considerations are documented in the [Known gaps](background--known-gaps) page, so engineers can see their locations and impact without searching through inline comments.

## The oldest code is two days old

Everything in this repository was committed between 23:49 on 28 September 2026 and 01:44 on 29 September 2026. The "archaeology" of the project — every era, every decision, and every feature — fits in one `git log` of ten commits on `main`, most of it inside a single working session that crossed midnight. A separate experimental branch, `demo-baseline`, adds one later commit that removes escalation. The timeline is on the [Lore](lore) page; the proportions on [By the numbers](by-the-numbers).
