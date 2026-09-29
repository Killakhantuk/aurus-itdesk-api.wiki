# Design decisions

Each choice below has a rationale and a place in the code. Where the why is written down, the source is `AGENTS.md`; where it is not, the inference is hedged. The conventions themselves — how to write code that matches these decisions — are distilled in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## In-memory store, no database

`AGENTS.md` makes this a binding rule: "Do not introduce a database dependency — keep storage in-memory for now." Everything lives in `TicketStore` (`store.py`), which wraps a plain `dict[str, Ticket]` and nothing else. There is no persistence layer, no migrations, no connection handling anywhere in the repo.

The observable consequence: `TicketStore.__init__` calls `_seed()`, so every process start rebuilds the same four demo tickets, including one whose SLA deadline is forced two hours into the past. State is disposable. For a demo this appears to be the point — `pip install`, `uvicorn main:app`, and the world resets on every restart, so a botched demo is one Ctrl-C away from being fixed.

## Strict three-layer split

`AGENTS.md` fixes the layering: routes (`main.py`) do HTTP only, models (`models.py`) are the contract, store (`store.py`) holds all data logic. The code honors it literally — `store.py` imports nothing from FastAPI (only `typing`, `datetime`, `uuid`, and the models), and every handler in `main.py` is parse-input, call-store, map-to-status.

The likely payoff is testability and unambiguous ownership: tests drive the real ASGI app in `tests/test_tickets.py` with no database and no mocks, and "where does this code go" always has one answer. The quick test `AGENTS.md` implies: if the store would need to know about status codes, or a route about SLA math, the layering is wrong.

## Literal types instead of Enum

Status and priority are `Literal["open", "in_progress", "resolved", "closed", "escalated"]` and `Literal["low", "medium", "high", "critical"]` in `models.py`, not Python `Enum`s. `AGENTS.md` prescribes this as a Pydantic v2 idiom.

What it buys: the values are plain strings on the wire (JSON has no enum concept anyway), the OpenAPI schemas expose them as `enum` lists for docs and codegen, and Pydantic rejects anything else with a 422. It likely also avoids the ceremony of named members for what is, in this app, a closed set of wire tokens.

## Ignore-if-None PATCH semantics

A `None` field in `UpdateTicketRequest` means "leave unchanged". `AGENTS.md` requires the merge to live in the store layer so the request models stay purely declarative, and `TicketStore.update` (`store.py:108`) implements it with explicit `req.x if req.x is not None else ticket.x` fallbacks.

The convention chose simplicity over completeness, and the price is known gap #3: because `None` is the "no change" signal, `{"assignee": null}` is indistinguishable from omitting the field, and there is no way to unassign a ticket. The dashboard even ships an "Unassigned" option that sends exactly that null and reports success while the server ignores it. See [Known gaps](background--known-gaps).

## RFC 7807 error shape

Errors carry `type`/`title`/`status` in the `detail` dict. All three 404-raising handlers in `main.py` use the identical dictionary, and `AGENTS.md` makes the shape the standard.

It is machine-readable, and the client actually reads it: `errorMessage()` in `static/index.html` extracts `detail.title` for object-shaped errors (`d.title || d.detail || fallback`) and separately handles FastAPI's 422 validation array (`d[0].msg`). The shape appears chosen so clients can branch on a stable structure rather than parse human text.

## Timezone-aware datetimes for new code, naive legacy stays

`AGENTS.md` requires `datetime.now(timezone.utc)` for new code and bans `datetime.utcnow()`. But the legacy call sites are grandfathered as known gap #4: `store.py:56` (`create`) and `store.py:116` (`update`) still stamp naive datetimes, and `AGENTS.md` explicitly lists them under "do not fix unless explicitly asked."

`escalate_overdue` (`store.py:80`) is the reference pattern for new code — timezone-aware `now`, plus a defensive repair of naive stored deadlines (`if deadline.tzinfo is None: deadline = deadline.replace(tzinfo=timezone.utc)`), which is what keeps escalation working against the naive values `create` writes. The dashboard compensates client-side: `parseDate` in `static/index.html` appends `Z` to any timestamp lacking an offset, so naive UTC values render correctly. The mixed state appears to be a deliberate "new code only" boundary rather than an oversight.

## Dashboard as one self-contained vanilla file

`static/index.html` is a single file with inline CSS and inline JavaScript — no framework, no build step, no external assets. It is served by a `FileResponse` from `GET /` plus the `/static` mount in `main.py`. Two tests pin the decision: `test_dashboard_has_no_external_assets` in `tests/test_dashboard.py` fails the build if a remote script, stylesheet, `@import`, or CDN reference appears, and `test_dashboard_targets_the_real_endpoints` checks the file calls the real API.

The accepted cost is duplication: the SLA hours table exists as `_SLA_HOURS` in `store.py:7` and as `SLA_HOURS` in the dashboard, and the escalation rule exists twice (`escalate_overdue` and `isEscalationCandidate`). The trade appears to be zero-tooling deployment — one `uvicorn` process serves the whole product with nothing to install client-side — in exchange for keeping two copies of two constants in sync by hand.

## Seed data with one force-overdue critical ticket

`_SEED_TICKETS` in `store.py` creates four realistic tickets, then `_seed` string-matches the fourth title — `"Critical: Authentication service down — all users locked out"`, em-dash (U+2014) and all — and overwrites that ticket's `sla_deadline` to two hours in the past.

The why is the demo: `POST /tickets/escalate` has something to escalate the moment the server boots, and `test_seed_critical_ticket_escalates_immediately` depends on it. The cost is brittleness — the match is an exact string comparison against the seed list, so editing the seed text without the check quietly breaks the demo. The mechanism is described in [SLA escalation](features--sla-escalation) and the dashboard in [Service desk dashboard](features--service-desk-dashboard).

## Droid CI from day one

The git history puts the guardrails before the feature work: `AGENTS.md` landed third, then both workflows (`droid.yml`, then `droid-review.yml`), all before the first feature PR merged (SLA auto-escalation, PR #3). Every feature change this repo has merged went through automated review.

`.github/workflows/droid-review.yml` runs the Droid action with `automatic_review: true` and `automatic_security_review: true` on every opened, reopened, or ready-for-review non-draft PR, with concurrency cancellation so superseded runs abort. `.github/workflows/droid.yml` handles `@droid` mentions from comments, issues, and PRs. The ordering likely reflects intent: agent instructions and CI enforcement first, code second. The full history is in [Lore](lore), and the trust boundaries these workflows create are covered on the [Security](security) page.
