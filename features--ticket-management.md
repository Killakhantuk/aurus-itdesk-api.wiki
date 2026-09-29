# Ticket management

Active contributors: Killakhantuk

Ticket management is the create-to-delete workflow over the five REST routes that handle individual tickets. Route handlers in `main.py` stay thin: they parse input, call `TicketStore`, and map the result to a status code. All record logic — ID generation, defaults, SLA math, filtering, sorting — happens in `store.py`.

## Sources of truth

| Layer | Piece | File |
| --- | --- | --- |
| Routes | `create_ticket`, `list_tickets`, `get_ticket`, `update_ticket`, `delete_ticket` | `main.py` |
| Models | `Ticket`, `CreateTicketRequest`, `UpdateTicketRequest` | `models.py` |
| Store | `TicketStore.create`, `.list`, `.get`, `.update`, `.delete` | `store.py` |
| Tests | CRUD, 404, and filter cases | `tests/test_tickets.py` |

## Create

`POST /tickets` accepts a `CreateTicketRequest` (`models.py`) and returns `201` with the full `Ticket`. The request body carries only `title`, `description`, `priority` (default `"medium"`), and optional `assignee`.

`TicketStore.create` (`store.py`) fills in everything else:

- `id` — `str(uuid.uuid4())[:8]`, an 8-character hex string.
- `status` — always `"open"` at creation; callers cannot set an initial status.
- `created_at`, `updated_at` — both stamped from the same `now` value.
- `sla_deadline` — `now + timedelta(hours=_SLA_HOURS[req.priority])`, computed once here.

`test_create_ticket` pins the `201` status and the `"open"` default. The SLA side of creation is documented in [SLA and escalation](features--sla-escalation).

## List

`GET /tickets` returns every ticket sorted newest-first. `TicketStore.list` (`store.py`) sorts by `created_at` with `reverse=True`, so the most recent ticket is first. The optional `status` query parameter applies an exact string match against `ticket.status`.

That parameter is declared as a plain `Optional[str]` in `main.py`, so `GET /tickets?status=anything` returns `200 []` rather than a `422`. This is known gap #5 in [Known gaps](background--known-gaps); the accepted values are not validated at the HTTP layer. `test_list_tickets` and `test_filter_by_status` cover the normal cases.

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
- **`assignee` can be set or changed, but never cleared.** Sending `{"assignee": null}` or omitting the field both mean "leave unchanged". There is no sentinel for "unassign", so a ticket handed to the wrong person can only be reassigned, not returned to the unowned pool. This matters for escalation, which only considers unassigned tickets. Known gap #3 in [Known gaps](background--known-gaps).
- **Changing `priority` does not recompute `sla_deadline`.** The deadline is set once in `create` and `update` never touches it, so escalating a ticket to `critical` keeps the original, longer deadline. Known gap #1; see [SLA and escalation](features--sla-escalation).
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
    open --> escalated: POST /tickets/escalate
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

Solid arrows are the common paths; in practice every status can move to every other status through `PATCH`, and any ticket can be deleted from any state. The only transition the API performs on its own is `open → escalated`, driven by the escalation scan.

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

The tests share one module-level store with no fixture isolation (known gap #8), so they run against seed data plus leftovers from earlier tests in the same process.

## Related pages

- [SLA and escalation](features--sla-escalation) — deadline computation and the scan that flips tickets to `escalated`.
- [Service desk dashboard](features--service-desk-dashboard) — the UI that drives these routes.
- [REST endpoints](api--rest-endpoints) — full request and response reference.
- [Ticket](primitives--ticket) — the domain object field by field.
- [Known gaps](background--known-gaps) — the documented gaps referenced above.
