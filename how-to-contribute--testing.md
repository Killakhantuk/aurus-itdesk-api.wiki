# Testing

The test suite uses `pytest` and FastAPI's `TestClient`, backed by `httpx`. Tests exercise the real ASGI application rather than calling store methods as a substitute for the API.

## Run the suite

From the repository root:

```text
pytest
```

The suite contains 17 tests — 13 in `tests/test_tickets.py` and 4 in `tests/test_dashboard.py` — and normally completes in about a quarter of a second.

## Suite shape

`tests/test_tickets.py` covers the ticket API through the client: creation, listing, filtering, retrieval, updates, deletion, not-found responses, and the escalation scan — one test per endpoint plus the 404 and filter cases, with six dedicated escalation cases. Two helpers support those cases: `_create_ticket(**overrides)` posts a default ticket and returns its id, and `_breach_sla(ticket_id, hours=1.0)` backdates a ticket's `sla_deadline` through the module-level store, so a test can force a breach and then exercise the scan through `POST /tickets/escalate`. Each escalation test creates its own ticket rather than relying on the preconfigured backdated ticket in `store.py`. The six cases cover the eligible ticket, the skipped cases (non-critical priority, an assignee, a deadline that has not passed, a ticket that is no longer open), and `test_escalation_is_idempotent`, which pins that a second scan does not return a ticket already escalated. `tests/test_dashboard.py` has four guards that verify the root serves HTML, the dashboard file exists, the page targets the real endpoints (including `/tickets/escalate`), and it has no external assets.

Follow these patterns when adding coverage:

- Create test tickets through the API with `POST /tickets` instead of inserting ticket dictionaries directly. When a test needs a specific SLA outcome, use `_breach_sla` to move the deadline into the past rather than adjusting wall-clock time.
- Assert the HTTP status code first, then assert the important fields in the JSON response.
- Follow the suite's one-test-per-behavior pattern: keep the happy-path case beside a focused case for each distinct outcome, as `test_get_ticket` and `test_get_ticket_not_found` do for the not-found contract, and as the escalation cases do for eligible, skipped, and repeat-scan tickets.
- Run the focused test during development and run all 17 tests before opening a pull request.

## Add an endpoint test

Add the test to `tests/test_tickets.py` beside the related endpoint cases. Use the existing `TestClient`, call the endpoint as an HTTP client would, and assert both its success response and relevant JSON fields. Add a not-found or validation case when the endpoint has a distinct error contract. Then run the focused test and the full `pytest` command.

## Caveats

Tests share one module-level store populated by startup initialization. There is no fixture isolation, so tests can depend on leftovers from earlier tests; this is a tracked limitation. One effect is visible in the escalation coverage: the first escalation call in a run also escalates the preconfigured backdated critical ticket from `store.py`, and that ticket stays `escalated` for the rest of the run.

Runs can emit a `datetime.utcnow()` deprecation warning from `store.py`. That warning is expected noise from the legacy datetime path, not a test failure.

See [Patterns and conventions](how-to-contribute--patterns-and-conventions) and [Known gaps](background--known-gaps) before changing test setup.
