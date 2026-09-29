# Testing

The test suite uses `pytest` and FastAPI's `TestClient`, backed by `httpx`. Tests exercise the real ASGI application rather than calling store methods as a substitute for the API.

## Run the suite

From the repository root:

```text
pytest
```

The suite contains 14 tests and normally completes in about 0.25 seconds.

## Suite shape

`tests/test_tickets.py` covers the ticket API through the client: creation, listing, filtering, retrieval, updates, deletion, not-found responses, and SLA escalation behavior. The suite has endpoint coverage plus filter and escalation cases. `tests/test_dashboard.py` has four guards that verify the root serves HTML, the dashboard file exists, the page targets the real endpoints, and it has no external assets.

Follow these patterns when adding coverage:

- Create test tickets through the API with `POST /tickets` instead of inserting ticket dictionaries directly.
- Assert the HTTP status code first, then assert the important fields in the JSON response.
- For behavior with exclusion rules, follow the skip-case pattern in `test_escalate_skips_non_qualifying_tickets`: include tickets that fail each criterion and verify they remain unchanged.
- Run the focused test during development and run all 14 tests before opening a pull request.

## Add an endpoint test

Add the test to `tests/test_tickets.py` beside the related endpoint cases. Use the existing `TestClient`, call the endpoint as an HTTP client would, and assert both its success response and relevant JSON fields. Add a not-found or validation case when the endpoint has a distinct error contract. Then run the focused test and the full `pytest` command.

## Caveats

Tests share one module-level store seeded with tickets. There is no fixture isolation, so tests can depend on leftovers from earlier tests; this is known gap #8. The SLA tests also use `_set_sla_deadline`, a helper that reaches directly into `store._tickets` to create deterministic deadlines.

Runs can emit a `datetime.utcnow()` deprecation warning from `store.py`. That warning is expected noise from known gap #4, not a test failure.

See [Patterns and conventions](../patterns-and-conventions.md) and [Known gaps](background--known-gaps) before changing test setup.
