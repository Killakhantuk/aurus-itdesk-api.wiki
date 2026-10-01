# Ticket management

Active contributors: Killakhantuk

Ticket management is the create-to-delete workflow over the five REST routes that handle individual tickets. Route handlers in `main.py` stay thin: they parse input, call `TicketStore`, and map the result to a status code. All record logic — ID generation, defaults, SLA math, filtering, sorting — happens in `store.py`. The sixth route, `POST /tickets/escalate`, is a queue-wide scan rather than an operation on one ticket; it is covered on its own page, [SLA auto-escalation](features--sla-escalation).

## Sources of truth

| Layer | Piece | File |
| --- | --- | --- |
| Routes | `create_ticket`, `list_tickets`, `get_ticket`, `update_ticket`, `delete_ticket` | `main.py` |
| Models | `Ticket`, `CreateTicketRequest`, `UpdateTicketRequest` | `models.py` |
| Store | `TicketStore.create`, `.list`, `.get`, `.update`, `.delete` | `store.py` |
| Escalation | `escalate_tickets` route and `TicketStore.escalate_overdue_critical` | `main.py`, `store.py` |
| Tests | CRUD, 404, filter, and escalation cases | `tests/test_tickets.py` |

## Create

`POST /tickets` accepts a `CreateTicketRequest` (`models.py`) and returns `201` with the full `Ticket`. The request body carries only `title`, `description`, `priority` (default `"medium"`), and optional `assignee`.

`TicketStore.create` (`store.py`) fills in everything else:

- `id` — `str(uuid.uuid4())[:8]`, an 8-character hex string.
- `status` — always `"open"` at creation; callers cannot set an initial status.
- `created_at`, `updated_at` — both stamped from the same `now` value.
- `sla_deadline` — `now + timedelta(hours=_SLA_HOURS[req.priority])`, computed once here.

`test_create_ticket` pins the `201` status and the `"open"` default. The SLA side of creation is documented in [SLA deadlines](#sla-deadlines) below.

## SLA deadlines

Every ticket is stamped with a deadline at creation, derived from its priority. `_SLA_HOURS` at `store.py:7` is the whole policy:

| Priority | Hours | Window |
| --- | --- | --- |
| `low` | 72 | 3 days |
| `medium` | 24 | 1 day |
| `high` | 8 | 8 hours |
| `critical` | 4 | 4 hours |

`TicketStore.create` computes `sla_deadline = now + timedelta(hours=_SLA_HOURS[req.priority])` and never recomputes it afterwards. `update` does not touch the field, so a `low` ticket later promoted to `critical` keeps its 72-hour deadline. That is implementation consideration #1 in [Known gaps](background--known-gaps): the deadline reflects the priority the ticket had when it was filed, not the priority it holds now.

The column is nullable in the model (`sla_deadline: Optional[datetime] = None` in `models.py`), but `create` always sets it. One startup record differs in shape as well as age: startup initialization backdates the preconfigured critical outage's deadline two hours into the past with a timezone-aware `datetime.now(timezone.utc)` value, while `create` writes naive UTC timestamps (implementation consideration #4). The dashboard mirrors the same table in JavaScript (`SLA_HOURS` in `static/index.html`) for the create modal's SLA hint and the per-row remaining/overdue labels; see [Service desk dashboard](features--service-desk-dashboard).

The stored deadline is also the input to the escalation scan: `POST /tickets/escalate` escalates a critical, unowned ticket exactly when this value is strictly in the past. Because the deadline is fixed at creation, a ticket promoted to `critical` afterwards keeps its original, longer deadline and therefore does not become escalation-eligible any earlier. The eligibility rules and the scan itself are on the [SLA auto-escalation](features--sla-escalation) page.

## List

`GET /tickets` returns every ticket sorted newest-first. `TicketStore.list` (`store.py`) sorts by `created_at` with `reverse=True`, so the most recent ticket is first. The optional `status` query parameter applies an exact string match against `ticket.status`.

That parameter is declared as a plain `Optional[str]` in `main.py`, so `GET /tickets?status=anything` returns `200 []` rather than a `422`. This is implementation consideration #5 in [Known gaps](background--known-gaps); the accepted values are not validated at the HTTP layer. `test_list_tickets` and `test_filter_by_status` cover the normal cases.

## Get

`GET /tickets/{ticket_id}` looks the ticket up by ID. When the store returns a falsy result, the handler raises:

```python
raise HTTPException(
    status_code=404,
    detail={"type": "about:blank", "title": "Ticket not found", "status": 404},
)
```

The body is the RFC 7807 shape used by every 404 in the service. `test_get_ticket` covers the hit path and `test_get_ticket_not_found` covers the miss.

## Partial update

`PATCH /tickets/{ticket_id}` takes an `UpdateTicketRequest` and applies "ignore if `None`" semantics, implemented in the store rather than in the model. `TicketStore.update` (`store.py`) rebuilds the record with `model_copy(update={...})`, taking each field from the request when it is not `None` and keeping the current value otherwise, then stamps `updated_at`.

The request model exposes exactly three mutable fields: `status`, `assignee`, and `priority`. Everything else is fixed after creation.

- **Any legal status can be set.** `UpdateTicketRequest.status` is a `Literal` over the same five values as `Ticket.status`, but nothing enforces an ordering between them. A ticket can go straight from `open` to `closed` and back.
- **`assignee` can be set or changed, but never cleared.** Sending `{"assignee": null}` or omitting the field both mean "leave unchanged". There is no sentinel for "unassign", so a ticket handed to the wrong person can only be reassigned, not returned to the unowned pool. This matters for escalation, which only acts on unowned tickets: both the escalation scan and the dashboard's matching eligibility flag skip a ticket that still has an assignee. Implementation consideration #3 in [Known gaps](background--known-gaps).
- **Changing `priority` does not recompute `sla_deadline`.** The deadline is set once in `create` and `update` never touches it, so raising a ticket to `critical` keeps the original, longer deadline. Implementation consideration #1; see [SLA deadlines](#sla-deadlines).
- `title` and `description` are absent from `UpdateTicketRequest`, so they cannot be edited at all once a ticket exists.

`test_update_ticket_status` pins the `200` response and the new status value.

## Delete

`DELETE /tickets/{ticket_id}` returns `204` with no body on success and `404` when the ID is unknown. `TicketStore.delete` returns a boolean; the handler converts `False` into the same RFC 7807 error used elsewhere. `test_delete_ticket` asserts the `204`, then confirms a follow-up `GET` returns `404`.

## Lifecycle

There is no enforced state machine. The `status` field is a `Literal`, so only the five listed values are accepted, but transitions are unrestricted.

```mermaid
stateDiagram-v2
    [*] --> open: POST /tickets
    open --> in_progress: PATCH status
    open --> resolved: PATCH status
    open --> closed: PATCH status
    open --> escalated: POST /tickets/escalate (automatic)
    open --> escalated: PATCH status
    in_progress --> resolved: PATCH status
    in_progress --> closed: PATCH status
    in_progress --> open: PATCH status
    resolved --> closed: PATCH status
    closed --> open: PATCH status
    escalated --> in_progress: PATCH status
    escalated --> resolved: PATCH status
    open --> [*]: DELETE
    closed --> [*]: DELETE
    escalated --> [*]: DELETE
```

Solid arrows are the common paths; in practice every status can move to every other status through `PATCH`, and any ticket can be deleted from any state. One transition is automatic: `POST /tickets/escalate` moves an eligible `open` ticket to `escalated` without a client naming the ticket or the status. Every other transition, including leaving `escalated`, is client-initiated through `PATCH`. The eligibility rules for the automatic path are in [SLA auto-escalation](features--sla-escalation).

## Where the behavior is pinned

| Behavior | Test | File |
| --- | --- | --- |
| Create returns 201 with status `open` | `test_create_ticket` | `tests/test_tickets.py` |
| List returns at least one ticket | `test_list_tickets` | `tests/test_tickets.py` |
| Get by ID returns the same ID | `test_get_ticket` | `tests/test_tickets.py` |
| Unknown ID returns 404 | `test_get_ticket_not_found` | `tests/test_tickets.py` |
| PATCH status applies and persists | `test_update_ticket_status` | `tests/test_tickets.py` |
| Delete returns 204, ticket then 404s | `test_delete_ticket` | `tests/test_tickets.py` |
| Status filter returns only matching tickets | `test_filter_by_status` | `tests/test_tickets.py` |
| Overdue critical unassigned ticket escalates and the status persists | `test_escalate_overdue_unassigned_critical_ticket` | `tests/test_tickets.py` |
| Only critical, unowned, overdue open tickets escalate | `test_escalate_skips_non_critical_priority`, `test_escalate_skips_assigned_tickets`, `test_escalate_skips_tickets_not_yet_overdue`, `test_escalate_skips_tickets_not_open` | `tests/test_tickets.py` |
| Escalation is idempotent; a second call does not re-escalate the ticket | `test_escalation_is_idempotent` | `tests/test_tickets.py` |

The tests share one module-level store with no fixture isolation (implementation consideration #8), so they run against the startup records plus leftovers from earlier tests in the same process.

## Related pages

- [SLA auto-escalation](features--sla-escalation) — the automatic `open` to `escalated` transition and its eligibility rules.
- [Service desk dashboard](features--service-desk-dashboard) — the UI that drives these routes, including the escalation trigger.
- [REST endpoints](api--rest-endpoints) — full request and response reference.
- [Ticket](primitives--ticket) — the domain object field by field.
- [Known gaps](background--known-gaps) — the implementation considerations referenced above.
