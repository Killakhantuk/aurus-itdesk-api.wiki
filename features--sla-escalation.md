# SLA and escalation

Active contributors: Killakhantuk

SLA handling has two halves. Every ticket gets a deadline at creation, derived from its priority. Separately, `POST /tickets/escalate` scans the queue and flips a narrow class of overdue tickets to `escalated`. Both live in `store.py`; the route in `main.py` only calls into the store.

## Deadlines are set once, at creation

`_SLA_HOURS` at `store.py:7` is the whole policy:

| Priority | Hours | Example deadline |
| --- | --- | --- |
| `low` | 72 | 3 days |
| `medium` | 24 | 1 day |
| `high` | 8 | 8 hours |
| `critical` | 4 | 4 hours |

`TicketStore.create` computes `sla_deadline = now + timedelta(hours=_SLA_HOURS[req.priority])` and never recomputes it afterwards. `update` (`store.py`) does not touch the field, so a `low` ticket later promoted to `critical` keeps its 72-hour deadline. That is known gap #1 in [Known gaps](background--known-gaps): the deadline reflects the priority the ticket had when it was filed, not the priority it holds now.

The column is nullable (`sla_deadline: Optional[datetime] = None` in `models.py`), and the escalation scan skips tickets whose deadline is `None`.

## The four escalation criteria

`escalate_overdue` escalates a ticket only when all four conditions hold:

1. `priority == "critical"`
2. `status == "open"` — a ticket already `in_progress`, `resolved`, `closed`, or `escalated` is skipped
3. no assignee — an engineer already owns it
4. `sla_deadline` is in the past

The assignee check is `ticket.assignee is not None and ticket.assignee.strip()`, so an empty or whitespace-only assignee string counts as unassigned.

```mermaid
flowchart TD
    A[Start scan over store.list] --> B{priority == critical?}
    B -- no --> S[skip]
    B -- yes --> C{status == open?}
    C -- no --> S
    C -- yes --> D{assignee empty or whitespace?}
    D -- no --> S
    D -- yes --> E{sla_deadline is None?}
    E -- yes --> S
    E -- no --> F["deadline.tzinfo is None?<br/>repair to UTC"]
    F --> G{deadline past now?}
    G -- no --> S
    G -- yes --> H["model_copy: status = escalated,<br/>updated_at = now"]
    H --> I[append to result list]
    S --> J{more tickets?}
    I --> J
    J -- yes --> B
    J -- no --> K[return escalated tickets]
```

## The naive-deadline repair

Tickets created by `create` carry naive timestamps, because the store still uses the deprecated `datetime.utcnow()` (known gap #4). The escalation scan is the one timezone-aware path in the store: it takes `now = datetime.now(timezone.utc)` and, before comparing, converts any naive deadline with `deadline.replace(tzinfo=timezone.utc)`. Without that step the comparison would raise `TypeError` on the mix of naive and aware datetimes. Seeded and force-dated deadlines are written as aware datetimes, so both shapes occur in the same dict.

The scan walks `self.list()`, which is newest-first, so the returned list is ordered by `created_at` descending rather than by how far past deadline each ticket is.

## The route

`POST /tickets/escalate` in `main.py` has no request body:

```python
@app.post("/tickets/escalate", response_model=list[Ticket])
def escalate_tickets():
    return store.escalate_overdue()
```

It always returns `200` with a list — empty when nothing qualified. Escalation is idempotent in effect: a ticket that already flipped to `escalated` no longer satisfies `status == "open"`, so a second call returns an empty list unless new tickets have become overdue.

## The seeded overdue ticket

`TicketStore._seed` creates four demo tickets on startup and then force-backdates one of them:

```python
if title == "Critical: Authentication service down — all users locked out":
    self._tickets[ticket.id] = ticket.model_copy(update={
        "sla_deadline": datetime.now(timezone.utc) - timedelta(hours=2),
    })
```

That ticket is `critical` with no assignee and a deadline two hours in the past, so it satisfies all four criteria the moment the process starts. The first call to `POST /tickets/escalate` picks it up. Seed data is covered in [In-memory store](systems--in-memory-store).

## Dashboard trigger

Clicking the Aurus logo in the dashboard header (element `escalateBtn`) runs the escalation routine, which calls `POST /tickets/escalate` and then refreshes the table; the page also mirrors the four-criteria rule in its own `isEscalationCandidate` function to mark eligible rows and count them in the summary stats. See [Service desk dashboard](features--service-desk-dashboard) for that flow in detail.

## What the tests pin

| Behavior | Test |
| --- | --- |
| Seeded critical unassigned ticket is already past deadline and escalates on the first call | `test_seed_critical_ticket_escalates_immediately` |
| A critical unassigned ticket with a past deadline is escalated | `test_escalate_overdue_critical_unassigned_ticket` |
| Non-critical, assigned, and not-yet-overdue tickets are all skipped | `test_escalate_skips_non_qualifying_tickets` |

The escalation tests share the module-level store and use the `_set_sla_deadline` helper in `tests/test_tickets.py`, which reaches into `store._tickets` to force a deadline. That helper exists because there is no API path to set `sla_deadline` directly. Shared state and the lack of fixture isolation are known gap #8; see [Testing](how-to-contribute--testing).

## Related pages

- [In-memory store](systems--in-memory-store) — storage, IDs, and the seed data.
- [Ticket management](features--ticket-management) — the CRUD routes and PATCH semantics.
- [Service desk dashboard](features--service-desk-dashboard) — the UI trigger and candidate highlighting.
- [Known gaps](background--known-gaps) — gaps #1 and #4 referenced above.
- [Testing](how-to-contribute--testing) — how the escalation cases are exercised.
