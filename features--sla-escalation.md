# SLA auto-escalation

Active contributors: Killakhantuk

SLA auto-escalation is the service's one automatic status transition. A single `POST /tickets/escalate` request scans the whole queue and moves every critical, unowned, past-deadline ticket to the `escalated` status in one pass. Nothing runs on a timer: the scan is invoked on demand, from `curl`, a script, or the dashboard's logo trigger.

## Purpose

Priority-based SLA deadlines tell the service how long a ticket may wait; auto-escalation is what acts on that deadline. It gives the queue a safety net for the highest-urgency requests: a `critical` ticket that has breached its four-hour window and still has no owner is surfaced to the desk as `escalated` rather than left to age quietly. The transition is executed inside the store (`store.py`), so it depends on no background worker, no scheduler, and no client remembering to act.

Escalation records that a deadline was breached; it does not change the deadline itself and it does not reassign the ticket. It is a status write, and the returned list is the service's report of exactly which tickets it touched.

## Eligibility rules

A ticket is escalated only when every condition below holds. The rules live in `TicketStore.escalate_overdue` (`store.py:80`).

| Condition | Rule | Rationale |
| --- | --- | --- |
| Priority | `priority == "critical"` | Only the tightest SLA window (four hours) is auto-escalated. Lower priorities stay manual. |
| Status | `status == "open"` | A ticket already in progress, resolved, or closed is out of scope. |
| Ownership | `assignee` is `None`, empty, or whitespace-only | An owned ticket already has a person accountable. |
| Deadline present | `sla_deadline is not None` | A ticket with no deadline cannot be late. |
| Overdue | the deadline, coerced to UTC when naive, satisfies `deadline <= now` | The breach has already happened; future deadlines are ignored. |

Tickets that fail any single condition are skipped and left untouched. The scan evaluates tickets in the store's default newest-first order and returns only the tickets it changed.

## Flow

```mermaid
sequenceDiagram
    participant C as Caller (curl, script, dashboard)
    participant R as POST /tickets/escalate (main.py)
    participant S as TicketStore.escalate_overdue (store.py)
    C->>R: POST /tickets/escalate
    R->>S: escalate_overdue()
    loop each ticket, newest-first
        S->>S: skip unless critical AND open AND unassigned AND overdue
    end
    S->>S: model_copy(status="escalated", updated_at=now)
    S-->>R: list[Ticket] of escalated tickets
    R-->>C: 200 OK with the escalated tickets
```

## What a scan changes

For each qualifying ticket the store replaces the record with `model_copy(update={"status": "escalated", "updated_at": now})` and writes it back under the same ID, following the same copy-not-mutate convention as every other write. Only `status` and `updated_at` move. `priority`, `assignee`, `created_at`, and `sla_deadline` are preserved, so a downstream reader can still see which deadline was missed and when.

The response is the list of escalated tickets. A scan that finds nothing eligible returns an empty list with `200 OK` — a normal result meaning "the queue is within threshold", not an error.

## Example

The preconfigured records make the scan runnable the moment the server starts: the critical authentication outage is seeded with its SLA deadline two hours in the past and no assignee, so it is eligible immediately (see [In-memory store](systems--in-memory-store)).

```bash
# Run the escalation scan
curl -X POST http://127.0.0.1:8000/tickets/escalate
```

Example response (`200 OK`) with one escalated ticket:

```json
[
  {
    "id": "3f9c1a2b",
    "title": "Critical: Authentication service down — all users locked out",
    "description": "SSO provider returning 503. No engineers can access internal tools. Escalation required immediately.",
    "status": "escalated",
    "priority": "critical",
    "assignee": null,
    "created_at": "2026-09-29T04:15:00",
    "updated_at": "2026-09-29T06:16:00+00:00",
    "sla_deadline": "2026-09-29T02:15:00+00:00"
  }
]
```

A second scan immediately afterwards returns `[]`, because the outage is no longer `open` and therefore no longer eligible. Lifting a ticket out of scope afterwards is a normal `PATCH`: setting the ticket to `in_progress` or resolving it takes it out of the next scan.

## How callers reach it

- **Directly**, with `POST /tickets/escalate`. This is the only endpoint that triggers the scan. See [REST endpoints](api--rest-endpoints#escalate-overdue-tickets).
- **From the dashboard**, whose Aurus logo (`id="escalateBtn"`) is wired to `runEscalation`, which posts to the endpoint and reports the result in a banner and toast. See [Service desk dashboard](features--service-desk-dashboard).
- **Never automatically.** There is no interval timer and no startup call: the scan runs only in response to a request.

## Key source files

| File | Role |
| --- | --- |
| `store.py` | `TicketStore.escalate_overdue` owns the eligibility rules and performs the status write; `_SLA_HOURS` defines the deadlines it checks against |
| `main.py` | `escalate_tickets` at `POST /tickets/escalate` calls the store and returns `list[Ticket]` |
| `models.py` | `Ticket.status` and `UpdateTicketRequest.status` include the `"escalated"` literal the scan writes |
| `static/index.html` | `runEscalation` is the dashboard trigger; `isEscalationCandidate` mirrors the eligibility rule client-side for highlighting |
| `tests/test_tickets.py` | `test_seed_critical_ticket_escalates_immediately`, `test_escalate_overdue_critical_unassigned_ticket`, and `test_escalate_skips_non_qualifying_tickets` pin the behavior; the `_set_sla_deadline` helper sets up deadlines |

## Where the behavior is pinned

| Behavior | Test | File |
| --- | --- | --- |
| The seeded critical outage escalates on the first scan | `test_seed_critical_ticket_escalates_immediately` | `tests/test_tickets.py` |
| An overdue critical unassigned ticket escalates | `test_escalate_overdue_critical_unassigned_ticket` | `tests/test_tickets.py` |
| Non-critical, assigned, and not-yet-overdue tickets are skipped | `test_escalate_skips_non_qualifying_tickets` | `tests/test_tickets.py` |

## Related pages

- [Ticket management](features--ticket-management) — the CRUD workflow and the SLA deadline policy the scan reads.
- [Service desk dashboard](features--service-desk-dashboard) — the logo trigger and client-side eligibility highlighting.
- [In-memory store](systems--in-memory-store) — `escalate_overdue` alongside the rest of the store's methods.
- [REST endpoints](api--rest-endpoints) — the request and response reference for `POST /tickets/escalate`.
- [Ticket](primitives--ticket) — the `escalated` status in the domain object.
- [Glossary](overview--glossary) — definitions of escalation and an escalation candidate.
