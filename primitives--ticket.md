# Ticket

Active contributors: Killakhantuk

## Purpose

A ticket is the domain object of the Aurus IT Helpdesk API. It represents one IT support request and carries everything the service knows about it: what the problem is, how urgent it is, whether anyone owns it, where it is in the support process, and when it must be handled by.

It is a primitive because every layer is built around it rather than beside it. `models.py` defines the shape, `store.py` constructs and rewrites instances, `main.py` returns them as the `response_model` of four routes, and `static/index.html` draws one table row per ticket. This page covers what the object means in the system; field types, constraints, and JSON serialization detail live in [Data models](reference--data-models).

## Fields

From `Ticket` in `models.py`:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `str` | Server-generated identifier. First eight hex characters of a UUID4, assigned in `store.py`. Not client-settable. |
| `title` | `str` | Short summary of the request. No length limit or non-empty check. |
| `description` | `str` | Free-text detail of the problem. Same absence of constraints. |
| `status` | `Literal["open", "in_progress", "resolved", "closed", "escalated"]` | Where the ticket is in the support process. New tickets are always `open`. |
| `priority` | `Literal["low", "medium", "high", "critical"]` | Urgency. Decides the SLA window at creation time. Defaults to `medium` when omitted from a create request. |
| `assignee` | `Optional[str]` | Who owns the ticket. Optional, free-form string (the seed uses email addresses). An assigned ticket is exempt from escalation. |
| `created_at` | `datetime` | Set once by `create`. Never modified afterwards. Also the sort key for listings. |
| `updated_at` | `datetime` | Rewritten on every successful `update` and on every escalation. |
| `sla_deadline` | `Optional[datetime]` | Deadline computed at creation from priority. Optional in the model, but `create` always sets it. |

## Priority and SLA

Priority is the field with real semantics attached. It maps to a support window through `_SLA_HOURS` in `store.py`:

| Priority | SLA window | When it matters |
| --- | --- | --- |
| `low` | 72 hours | Routine requests. |
| `medium` | 24 hours | The default when a create request omits priority. |
| `high` | 8 hours | One working day. |
| `critical` | 4 hours | The only priority the escalation engine acts on. |

The deadline is written once, at creation: `sla_deadline = created_at + timedelta(hours=_SLA_HOURS[priority])`. A later priority change does not recompute it, so a low-priority ticket escalated to `critical` keeps its 72-hour deadline. That is known gap #1, documented in [Known gaps](background--known-gaps) and explained in [SLA escalation](features--sla-escalation).

## Status and lifecycle

Five statuses are legal, and they describe an intended flow:

- `open` — created, unowned or freshly reported. The only status the escalation engine will act on.
- `in_progress` — someone is working on it.
- `resolved` — the fix is in place, not yet confirmed closed.
- `closed` — finished.
- `escalated` — written by the escalation engine, not by a user. Means a critical, unassigned ticket passed its deadline.

```mermaid
stateDiagram-v2
    [*] --> open: create
    open --> in_progress: PATCH status
    in_progress --> resolved: PATCH status
    resolved --> closed: PATCH status
    open --> escalated: escalate_overdue<br/>critical + unassigned + past deadline
    open --> closed: PATCH status (allowed)
    escalated --> open: PATCH status (allowed)
    resolved --> open: PATCH status (allowed)
```

**No state machine is enforced.** `UpdateTicketRequest` constrains status to the five legal strings, and that is the only restriction. `PATCH /tickets/{id}` accepts any legal status from any current status: a `closed` ticket can jump back to `open`, an `escalated` ticket can be set to `resolved`, and a ticket can go straight from `open` to `closed`. The arrows in the diagram above show the intended path, not a guaranteed one. Transition rules would have to be added in the store layer, since the models are purely declarative.

One asymmetry is worth noting: escalation is a status write that no client performs. `POST /tickets/escalate` triggers the scan, and the resulting `escalated` value is indistinguishable in the model from one a client sent via PATCH.

## Timestamps

Two fields record time, and they are produced by different conventions in the same process:

- `create` and `update` in `store.py` use `datetime.utcnow()`, which is deprecated in Python 3.12+ and returns a **naive** datetime.
- `escalate_overdue` uses `datetime.now(timezone.utc)`, which is **timezone-aware**.

`AGENTS.md` states the aware form as the convention for new code. The current mix means the store can hold both kinds at once, and comparisons between them raise `TypeError` unless the naive side is repaired first — which is exactly what `escalate_overdue` does with `deadline.replace(tzinfo=timezone.utc)` before comparing. Any new time-based logic has to account for both. This is known gap #4.

## Assignee semantics

`assignee` is `Optional[str] = None`. Three behaviors follow:

1. It is optional on create. The seed includes both assigned and unassigned tickets.
2. An assigned ticket is exempt from escalation. `escalate_overdue` skips a ticket when the field is a non-blank string, so assigning a critical overdue ticket is an effective way to keep it out of the engine's reach.
3. **It cannot be cleared.** `PATCH` uses ignore-if-`None` semantics: `None` means "leave unchanged", so `{"assignee": null}` and omitting the field are identical. There is no way to unassign a ticket through the API. Known gap #3.

The value is a free-form string with no validation; the seed and tests use `eng-support@aurus.com`, `helpdesk@aurus.com`, and `engineer@aurus.com`.

## How it flows

```mermaid
graph LR
    A["models.py<br/>Ticket"] --> C["store.py<br/>create() builds instance<br/>id, timestamps, SLA"]
    C --> D[(dict in TicketStore)]
    D --> E["main.py<br/>response_model=Ticket"]
    E --> F["static/index.html<br/>table row, status + assignee controls"]
    E --> G["API consumers<br/>curl, scripts"]
    D --> H["store.py<br/>update() / escalate_overdue()<br/>model_copy -> new instance"]
    H --> D
```

A ticket is created in the store, not in the routes. `create_ticket` in `main.py` passes the `CreateTicketRequest` straight to `store.create`, which is the only place the ID, timestamps, and deadline are set; the request model has no `id`, `status`, or `sla_deadline` field, so a client cannot supply them. From then on the object is replaced rather than mutated: `update` and `escalate_overdue` both call `model_copy(update={...})` and write the new instance back under the same ID.

Storage is a plain dict in memory, so a ticket lives only as long as the process. `DELETE` removes it permanently, restarting the server brings back the four seed tickets and drops everything else, and there is no history, audit trail, or soft-delete flag.

## Integration points

- **Created by** `TicketStore.create` in `store.py`; `_seed` calls the same method for the four demo tickets.
- **Returned by** `main.py` on `POST /tickets` (201), `GET /tickets` (list), `GET /tickets/{id}`, `PATCH /tickets/{id}`, and `POST /tickets/escalate`. Each route declares `response_model=Ticket`, which is what shapes the JSON. Removing the annotation changes the response without changing behavior — and the project rule requires endpoints to keep one.
- **Transformed by** `TicketStore.update` (status, assignee, priority) and `TicketStore.escalate_overdue` (status to `escalated`, `updated_at`).
- **Consumed by** `static/index.html`, which lists tickets, creates them, patches status and assignee, deletes them, and calls the escalate route. Nothing in the dashboard computes a ticket's fields except the mirrored SLA table used for a create-form hint.
- **Inspected by** `tests/test_tickets.py`, which reads attributes directly off returned models and, in `_set_sla_deadline`, writes into `store._tickets` to force an overdue deadline.

Related: [In-memory store](systems--in-memory-store) for the class that owns tickets, [Ticket management](features--ticket-management) for the CRUD workflow, [REST endpoints](api--rest-endpoints) for the route reference, [Data models](reference--data-models) for field-level schema detail.
