# Fun facts

Small, verified oddities in the code. Each one can be checked directly in the files cited.

## The logo is a button

The Aurus logo in the dashboard header is not decoration. Its `<img>` tag carries `id="escalateBtn"` in `static/index.html`, styled with `cursor:pointer`, and a click listener sends `POST /tickets/escalate` — escalating every critical, unassigned ticket in the store whose SLA deadline has passed. While the request is in flight, the logo itself shows nothing: the busy handler tries to swap its content for a spinner and a "Syncing…" label, a routine built for real buttons, but an `<img>` cannot hold child nodes. The aftermath is loud, though — a toast, a banner, and flashing rows. Only the trigger is silent.

## The SLA table lives twice

`_SLA_HOURS` in `store.py` and `SLA_HOURS` in `static/index.html` are two hand-maintained copies of the same table: low 72, medium 24, high 8, critical 4 hours. There is no build step and no shared module between backend and frontend, so the copies agree only as long as someone remembers to edit both. The dashboard even has a fallback — `slaHoursFor` returns 24 for an unknown priority — so the two copies could drift apart and the UI would keep rendering plausible-looking SLA times.

## String-matching an em dash

`_seed` in `store.py` finds the seeded critical ticket by comparing its exact title: `Critical: Authentication service down — all users locked out`. On a match it rewrites that ticket's SLA deadline to two hours in the past. `tests/test_tickets.py` looks the ticket up by the same string. The em dash inside that title is load-bearing: rename the ticket, or even swap the dash for a hyphen, and the seed logic and a test both break. The title is effectively an undocumented ID.

## Zero TODOs

There is not a single `TODO`, `FIXME`, or `HACK` comment anywhere in the source. Instead the rough edges are catalogued in `AGENTS.md` as eight known gaps, each with its location and a rule not to fix them unless explicitly asked — a ledger where other projects would scatter promises. The full list is on the [Known gaps](background--known-gaps) page.

## The oldest code is two days old

Everything in this repository was committed between 23:49 on 28 September 2026 and 01:44 on 29 September 2026. The "archaeology" of the project — every era, every decision, every feature — fits in one `git log` of ten commits, most of it inside a single working session that crossed midnight. The timeline is on the [Lore](lore) page; the proportions on [By the numbers](by-the-numbers).
