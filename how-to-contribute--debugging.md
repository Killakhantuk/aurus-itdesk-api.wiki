# Debugging

Use this runbook to narrow down common API, SLA, and dashboard failures without changing the service's contracts accidentally.

## API responses

- A missing ticket returns a 404 with an RFC 7807-shaped body. Inspect `detail.title` in the JSON response for the human-readable reason.
- An invalid `status` or `priority` value in a request body is rejected by FastAPI with status 422. The response is an array of validation errors; inspect the first element's `msg`.
- An unknown `?status=` query value is different: the current endpoint accepts it and returns `200 []`. Check the spelling of the filter before treating an empty list as missing data. This is known gap #5.

## SLA and escalation behavior

If an SLA number looks wrong, compare the tables in both `store.py` (`_SLA_HOURS`) and `static/index.html` (`SLA_HOURS`). The API and dashboard each carry a copy, so change both when the task calls for a new value.

If escalation did nothing, check all four conditions: the ticket must be `critical`, `open`, unassigned, and past its deadline. A ticket that fails any one condition is intentionally skipped. See [SLA escalation](features--sla-escalation).

If a timestamp renders an hour or day off, check whether it came from the existing naive `datetime.utcnow()` path or from a timezone-aware value. The dashboard's `parseDate` appends `Z`, treating a timestamp as UTC. This interaction is part of known gap #4; do not silently normalize existing behavior unless the task asks for it.

## Dashboard failures

If the dashboard is blank or unstyled, verify that `static/` is next to `main.py` and that the expected HTML file is present. The static mount serves assets from that directory, while `GET /` serves the file selected by `DASHBOARD_PATH` in `main.py`. Check the browser network panel for failed asset requests and the Uvicorn access log for the request status.

## Test-only failures

If a test passes by itself but fails when the whole suite runs, suspect shared state pollution. The tests use one module-level store with seed data and no fixture isolation. Run the full suite in order, inspect which earlier test created or changed the ticket, and preserve the existing caveat rather than adding a database or broad reset.

## Inspection and logging

The application has no application logging. Use Uvicorn access logs, a debugger, or print-free inspection of non-sensitive values while diagnosing a problem. Never log user emails, employee IDs, or other PII.

See [Known gaps](background--known-gaps) for the documented behavior that should not be changed without an explicit task.
