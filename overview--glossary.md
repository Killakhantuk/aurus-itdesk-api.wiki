# Glossary

Domain vocabulary for the helpdesk service. Each term points to where it is defined in code.

| Term | Meaning | Defined in |
| --- | --- | --- |
| Ticket | The core record: title, description, status, priority, optional assignee, timestamps, SLA deadline. Shape is the `Ticket` model. | `models.py` |
| Priority | One of `low`, `medium`, `high`, `critical`. Drives the SLA deadline at creation time. | `models.py`, `store.py` |
| Status | One of `open`, `in_progress`, `resolved`, `closed`, `escalated`. Set to `open` at creation; the other four are set via PATCH or the escalation engine. There is no enforced state machine: PATCH accepts any legal status from any current status. | `models.py` |
| Status lifecycle | The intended flow is open, then in progress, then resolved or closed. `escalated` is set only by the escalation engine, though PATCH can also set it manually. | [Ticket](primitives--ticket) |
| SLA deadline | `sla_deadline`, computed once at creation as `created_at + _SLA_HOURS[priority]`. Not recomputed when priority later changes (known gap #1). | `store.py` |
| SLA hours | The priority-to-hours table: low 72, medium 24, high 8, critical 4. Duplicated in the dashboard as `SLA_HOURS`. | `store.py`, `static/index.html` |
| Escalation | The automated act of moving a ticket to `escalated` status. | [SLA and escalation](features--sla-escalation) |
| Escalation criteria | A ticket qualifies only if all four hold: priority is critical, status is open, assignee is unset, and the SLA deadline is in the past. | `TicketStore.escalate_overdue` in `store.py` |
| Escalation candidate | The dashboard's client-side mirror of the criteria, used to highlight rows eligible for escalation before the trigger runs. | `isEscalationCandidate` in `static/index.html` |
| Seed data | The four demo tickets created on every startup, one of which is backdated to be overdue. | `_SEED_TICKETS` and `_seed` in `store.py` |
| Assignee | Optional owner email, for example `eng-support@aurus.com`. Assigned critical tickets are exempt from escalation. | `models.py` |
| Ignore-if-None PATCH | Convention that a `None` field in `UpdateTicketRequest` means "leave unchanged". Side effect: assignee cannot be cleared (known gap #3). | `store.py`, [Patterns and conventions](how-to-contribute--patterns-and-conventions) |
| RFC 7807 | The error shape used for 404s: a `detail` object with `type`, `title`, and `status`. | `main.py` |
| In-memory store | `TicketStore`, holding all tickets in a Python dict. No persistence; restart resets to seed data. | `store.py` |
| Known gaps | The eight documented correctness issues in `AGENTS.md`, deliberately left unfixed unless a task asks. | [Known gaps](background--known-gaps) |
| TestClient | FastAPI's `TestClient`, backed by `httpx`. All tests call the real ASGI app; no mocks. | `tests/test_tickets.py` |
| Droid Tag workflow | The GitHub Actions workflow that runs Factory Droid when `@droid` is mentioned in an issue, PR, or comment. | `.github/workflows/droid.yml` |
| Droid Auto Review | The GitHub Actions workflow that runs Droid review plus security review automatically on non-draft pull requests. | `.github/workflows/droid-review.yml` |
| Activity log | Session-scoped, per-ticket event list in the dashboard's detail panel. Starts from "Ticket created", records status and assignee changes and escalations made this session. Not persisted and not served by the API. | `static/index.html` |
| Escalation trigger | The Aurus logo in the dashboard header. Clicking it calls `POST /tickets/escalate`. | `static/index.html` |
