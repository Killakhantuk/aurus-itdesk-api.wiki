# Design decisions

Each choice below has a rationale and a place in the code. Where the why is written down, the source is `AGENTS.md`; where it is not, the inference is hedged. The conventions themselves — how to write code that matches these decisions — are distilled in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## In-memory store, no database

The v1 POC keeps storage in memory, with database persistence planned for v2. Everything lives in `TicketStore` (`store.py`), which wraps a plain `dict[str, Ticket]` and nothing else. There is no persistence layer, no migrations, no connection handling anywhere in the repo.

The observable consequence: `TicketStore.__init__` calls `_load_initial_tickets()`, so every process start rebuilds the same four preconfigured operational records, including one whose SLA deadline is forced two hours into the past. State is disposable. That is the point of the v1 POC at this stage — `pip install`, `uvicorn main:app`, and the queue resets to a known state on every restart, so a stale or broken queue is one restart away from being reset.

## Strict three-layer split

`AGENTS.md` fixes the layering: routes (`main.py`) do HTTP only, models (`models.py`) are the contract, store (`store.py`) holds all data logic. The code honors it literally — `store.py` imports nothing from FastAPI (only `typing`, `datetime`, `uuid`, and the models), and every handler in `main.py` is parse-input, call-store, map-to-status.

The likely payoff is testability and unambiguous ownership: tests drive the real ASGI app in `tests/test_tickets.py` with no database and no mocks, and "where does this code go" always has one answer. The quick test `AGENTS.md` implies: if the store would need to know about status codes, or a route about SLA math, the layering is wrong.

## Literal types instead of Enum

Status and priority are `Literal["open", "in_progress", "resolved", "closed", "escalated"]` and `Literal["low", "medium", "high", "critical"]` in `models.py`, not Python `Enum`s. `AGENTS.md` prescribes this as a Pydantic v2 idiom.

What it buys: the values are plain strings on the wire (JSON has no enum concept anyway), the OpenAPI schemas expose them as `enum` lists for docs and codegen, and Pydantic rejects anything else with a 422. It likely also avoids the ceremony of named members for what is, in this app, a closed set of wire tokens.

## Ignore-if-None PATCH semantics

A `None` field in `UpdateTicketRequest` means "leave unchanged". `AGENTS.md` requires the merge to live in the store layer so the request models stay purely declarative, and `TicketStore.update` (`store.py:91`) implements it with explicit `req.x if req.x is not None else ticket.x` fallbacks.

The convention chose simplicity over completeness, and the price is implementation consideration #3: because `None` is the "no change" signal, `{"assignee": null}` is indistinguishable from omitting the field, and there is no way to unassign a ticket. The dashboard even ships an "Unassigned" option that sends exactly that null and reports success while the server ignores it. See [Known gaps](background--known-gaps).

## RFC 7807 error shape

Errors carry `type`/`title`/`status` in the `detail` dict. All three 404-raising handlers in `main.py` use the identical dictionary, and `AGENTS.md` makes the shape the standard.

It is machine-readable, and the client actually reads it: `errorMessage()` in `static/index.html` extracts `detail.title` for object-shaped errors (`d.title || d.detail || fallback`) and separately handles FastAPI's 422 validation array (`d[0].msg`). The shape appears chosen so clients can branch on a stable structure rather than parse human text.

## Timezone-aware datetimes for new code, naive legacy stays

`AGENTS.md` requires `datetime.now(timezone.utc)` for new code and bans `datetime.utcnow()`. The legacy call sites remain in place and are tracked as implementation consideration #4: `store.py:63` (`create`) and `store.py:95` (`update`) still stamp naive datetimes.

The timezone-aware values in the store come from three places: `TicketStore._load_initial_tickets` (`store.py:59`), which backdates the preconfigured critical record's deadline with `datetime.now(timezone.utc)`; `TicketStore.escalate_overdue_critical`, which takes its scan time from `datetime.now(timezone.utc)` (`store.py:109`) and writes that value to the escalated `updated_at` (`store.py:121`); and the module-level `_as_aware_utc` helper (`store.py:10`), which treats a naive deadline as UTC so the scan can compare mixed stored values (`store.py:117`). The dashboard compensates client-side: `parseDate` in `static/index.html` appends `Z` to any timestamp lacking an offset, so naive UTC values render correctly. The mixed state reads as a "new code only" boundary rather than an oversight.

## Dashboard as one self-contained vanilla file

`static/index.html` is a single file with inline CSS and inline JavaScript — no framework, no build step, no external assets. It is served by a `FileResponse` from `GET /` plus the `/static` mount in `main.py`. Two tests pin the decision: `test_dashboard_has_no_external_assets` in `tests/test_dashboard.py` fails the build if a remote script, stylesheet, `@import`, or CDN reference appears, and `test_dashboard_targets_the_real_endpoints` checks the file calls the real API.

The accepted cost is duplication: the SLA hours table exists as `_SLA_HOURS` in `store.py:7` and as `SLA_HOURS` in the dashboard, and the dashboard's `isEscalationCandidate` re-implements the escalation eligibility rule that `TicketStore.escalate_overdue_critical` applies server-side. The trade appears to be zero-tooling deployment — one `uvicorn` process serves the whole product with nothing to install client-side — in exchange for keeping the duplicated constants in sync by hand.

## Startup records with one force-overdue critical ticket

`_INITIAL_TICKETS` (`store.py:16`) lists four realistic tickets, then `_load_initial_tickets` (`store.py:49`) creates them and string-matches the fourth title — `"Critical: Authentication service down — all users locked out"`, em-dash (U+2014) and all — and overwrites that ticket's `sla_deadline` to two hours in the past (`store.py:57-60`).

The purpose is startup readiness: a fresh boot opens with a visibly overdue record, so both the dashboard's SLA tracking — the "Past SLA" tile and the overdue rows in the queue — and the escalation scan are observable without creating anything. Because the record is `critical` and unassigned, it is escalation-eligible the moment the server starts, and `POST /tickets/escalate` escalates it on the first call. The cost is brittleness — the match is an exact string comparison against the startup list, so editing the startup text without the check quietly skips the backdating. The mechanism is described in [In-memory store](systems--in-memory-store) and the scan in [SLA auto-escalation](features--sla-escalation).

## Droid CI from day one

The git history puts the guardrails before the feature work: `AGENTS.md` landed third, then both workflows (`droid.yml`, then `droid-review.yml`), all before the first feature PR merged (SLA auto-escalation, PR #3). Every feature change on that line of history went through automated review.

`.github/workflows/droid-review.yml` runs the Droid action with `automatic_review: true` and `automatic_security_review: true` on every opened, reopened, or ready-for-review non-draft PR, with concurrency cancellation so superseded runs abort. `.github/workflows/droid.yml` handles `@droid` mentions from comments, issues, and PRs. The ordering likely reflects intent: agent instructions and CI enforcement first, code second. The full history is in [Lore](lore), and the trust boundaries these workflows create are covered on the [Security](security) page.
