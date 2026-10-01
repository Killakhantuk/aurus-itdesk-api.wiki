# Glossary

Domain vocabulary for the helpdesk service. Each term points to where it is defined in code.

| Term | Meaning | Defined in |
| --- | --- | --- |
| Ticket | The core record: title, description, status, priority, optional assignee, timestamps, SLA deadline. Shape is the `Ticket` model. | `models.py` |
| Priority | One of `low`, `medium`, `high`, `critical`. Drives the SLA deadline at creation time. | `models.py`, `store.py` |
| Status | One of `open`, `in_progress`, `resolved`, `closed`, `escalated`. Set to `open` at creation; `escalated` is also set automatically by the escalation scan, and the remaining values are set via PATCH. There is no enforced state machine: PATCH accepts any legal status from any current status. | `models.py` |
| Status lifecycle | The intended flow is open, then in progress, then resolved or closed. `escalated` is reached automatically for overdue critical tickets through `POST /tickets/escalate`, or manually through PATCH. | [Ticket](primitives--ticket) |
| SLA deadline | `sla_deadline`, computed once at creation as `created_at + _SLA_HOURS[priority]`. Not recomputed when priority later changes (a documented limitation). | `store.py` |
| SLA hours | The priority-to-hours table: low 72, medium 24, high 8, critical 4. Duplicated in the dashboard as `SLA_HOURS`. | `store.py`, `static/index.html` |
| Escalation | Moving a ticket to the `escalated` status. It happens automatically for eligible tickets when `POST /tickets/escalate` runs, or manually through PATCH. | [SLA auto-escalation](features--sla-escalation) |
| Escalation candidate | The dashboard's client-side flag for overdue rows: priority is critical, status is open, assignee is unset, and the SLA deadline is in the past. It mirrors the server's escalation criteria, which the escalation scan applies. | `isEscalationCandidate` in `static/index.html` |
| Aware UTC normalization | `_as_aware_utc`, the store helper that treats a naive datetime as UTC so mixed stored values compare safely. Used by the escalation scan before deadline comparisons. | `store.py` |
| Startup initialization | The four preconfigured operational records created on every startup, one of which is backdated to be overdue. | `_INITIAL_TICKETS` and `_load_initial_tickets` in `store.py` |
| Assignee | Optional owner email, for example `eng-support@aurus.com`. Assigned tickets are skipped by the escalation scan and by the dashboard's matching escalation-eligibility flag. | `models.py` |
| Ignore-if-None PATCH | Convention that a `None` field in `UpdateTicketRequest` means "leave unchanged". Side effect: assignee cannot be cleared (a documented limitation). | `store.py`, [Patterns and conventions](how-to-contribute--patterns-and-conventions) |
| RFC 7807 | The error shape used for 404s: a `detail` object with `type`, `title`, and `status`. | `main.py` |
| In-memory store | `TicketStore`, holding all tickets in a Python dict. No persistence in v1; a restart resets to the startup initialization records. Database persistence is planned for v2. | `store.py` |
| Known gaps | The eight correctness considerations currently unaddressed in the v1 POC, tracked on this wiki rather than in `AGENTS.md`. | [Known gaps](background--known-gaps) |
| TestClient | FastAPI's `TestClient`, backed by `httpx`. All tests call the real ASGI app; no mocks. | `tests/test_tickets.py` |
| Droid Tag workflow | The GitHub Actions workflow that runs Factory Droid when `@droid` is mentioned in an issue, PR, or comment. | `.github/workflows/droid.yml` |
| Droid Auto Review | The GitHub Actions workflow that runs Droid review plus security review automatically on non-draft pull requests. | `.github/workflows/droid-review.yml` |
| Activity log | Session-scoped, per-ticket event list in the dashboard's detail panel. Starts from "Ticket created", records status changes made this session. Not persisted and not served by the API. | `static/index.html` |
| Escalation trigger | The Aurus logo in the dashboard header, wired to `runEscalation`, which posts to `POST /tickets/escalate` and reports the result in a banner and toast. | `static/index.html` |
