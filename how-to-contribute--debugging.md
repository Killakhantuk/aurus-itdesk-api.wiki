# Debugging

Use this runbook to narrow down common API, SLA, and dashboard failures without changing the service's contracts accidentally.

## API responses

- A missing ticket returns a 404 with an RFC 7807-shaped body. Inspect `detail.title` in the JSON response for the human-readable reason.
- An invalid `status` or `priority` value in a request body is rejected by FastAPI with status 422. The response is an array of validation errors; inspect the first element's `msg`.
- An unknown `?status=` query value is different: the current endpoint accepts it and returns `200 []`. Check the spelling of the filter before treating an empty list as missing data. This is a documented limitation.

## SLA behavior

If an SLA number looks wrong, compare the tables in both `store.py` (`_SLA_HOURS`) and `static/index.html` (`SLA_HOURS`). The API and dashboard each carry a copy, so change both when the task calls for a new value. Also remember the deadline is computed once at creation: a ticket patched to a higher priority keeps its original, longer deadline.

If clicking the Aurus logo in the dashboard header reports "Escalation failed", the scan request itself did not succeed — check that the server is reachable and that `POST /tickets/escalate` returns `200`. A successful scan that finds nothing eligible shows an info banner ("all tickets within threshold") rather than an error, so an empty result is not a failure.

If a ticket an operator expects to escalate is not escalated, walk the eligibility rules in order: it must be `critical` priority, still `open`, have no assignee (or a blank/whitespace one), carry a non-null `sla_deadline`, and have that deadline strictly in the past. The usual causes are a non-critical priority, an existing assignee, or a deadline that has not passed yet — remember the deadline is computed once at creation, so patching a ticket to `critical` does not move its deadline earlier. You can force a breach for investigation through the `_breach_sla` helper the tests use, which backdates a ticket's deadline, or inspect the stored value directly. Moving a ticket to `escalated` by hand is also possible with `PATCH` — the dashboard's status selects offer "Escalated". The full rule set is in [SLA auto-escalation](features--sla-escalation).

If a timestamp renders an hour or day off, check whether it came from the existing naive `datetime.utcnow()` path or from a timezone-aware value. The dashboard's `parseDate` appends `Z`, treating a timestamp as UTC. This interaction is part of the legacy datetime behavior tracked in [Known gaps](background--known-gaps); the dashboard's rendering depends on it, so normalize it as a deliberate change that moves the code, the tests, and the dashboard together rather than silently.

## Dashboard failures

If the dashboard is blank or unstyled, verify that `static/` is next to `main.py` and that the expected HTML file is present. The static mount serves assets from that directory, while `GET /` serves the file selected by `DASHBOARD_PATH` in `main.py`. Check the browser network panel for failed asset requests and the Uvicorn access log for the request status.

## Test-only failures

If a test passes by itself but fails when the whole suite runs, suspect shared state pollution. The tests use one module-level store populated by startup initialization, with no fixture isolation. Run the full suite in order, inspect which earlier test created or changed the ticket, and preserve the existing caveat rather than adding a database or broad reset.

## Inspection and logging

The application has no application logging. Use Uvicorn access logs, a debugger, or print-free inspection of non-sensitive values while diagnosing a problem. Never log user emails, employee IDs, or other PII.

See [Known gaps](background--known-gaps) for the current behaviors the suite pins; check that page before changing pinned behavior.
