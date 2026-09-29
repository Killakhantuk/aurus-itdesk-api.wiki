# Patterns and conventions

`AGENTS.md` is the binding source of truth for this repo. This page summarizes the enforced patterns with code references, so you can match them without re-deriving them from the source.

## Layering

Three layers, dependencies flowing downward, no exceptions:

1. **Routes** (`main.py`) do HTTP only: parse input, call the store, map results to status codes. Handlers never touch the ticket dict directly.
2. **Models** (`models.py`) are the contract: request bodies in, `Ticket` out.
3. **Store** (`store.py`) holds all data logic: ID generation, SLA computation, filtering, sorting. The store never imports anything from FastAPI.

A quick test for a new change: if the store would need to know about status codes or JSON, or a route would need to know about SLA math, the layering is wrong.

## Pydantic v2 idioms

- Use `Literal` types for enum-like fields, not Python `Enum`s. Status and priority in `models.py` are the reference.
- Build updates with `model_copy(update={...})`, never by mutating a model in place. See `TicketStore.update` in `store.py`.
- Optional fields are `Optional[X] = None`.

## PATCH semantics: ignore if `None`

A `None` field in `UpdateTicketRequest` means "leave unchanged". The convention is implemented in the store layer (`store.py`), keeping request models purely declarative:

```python
updated = ticket.model_copy(update={
    "status": req.status if req.status is not None else ticket.status,
    "assignee": req.assignee if req.assignee is not None else ticket.assignee,
    ...
})
```

One consequence to know before designing around it: because `None` means "no change", there is no way to unassign a ticket through the API. That is known gap #3, documented in [Known gaps](background--known-gaps).

## Error responses

Errors follow the RFC 7807 shape with `type`/`title`/`status` fields, raised from the route layer:

```python
raise HTTPException(
    status_code=404,
    detail={"type": "about:blank", "title": "Ticket not found", "status": 404},
)
```

All three 404-raising handlers in `main.py` use this exact dict.

## Datetimes

New code must use `datetime.now(timezone.utc)`. Do not use `datetime.utcnow()`: it is deprecated (Python 3.12+) and produces naive datetimes. The reference implementation is `TicketStore.escalate_overdue` in `store.py`, which also repairs naive deadlines defensively.

Legacy `datetime.utcnow()` calls remain in `store.py` `create` and `update` (known gap #4). Do not copy them into new code. The dashboard compensates client-side: `parseDate` in `static/index.html` appends `Z` to any timestamp lacking an offset so naive UTC values render correctly.

## Hard rules

- **Never log PII**: no user emails, employee IDs, or personal data in logs.
- **Every new endpoint must declare a `response_model`.**
- **Tests are required before any task is considered complete.**
- **Do not introduce a database dependency.** Storage stays in-memory.

## Dashboard conventions

- **Vanilla only.** `static/index.html` has no framework, no build step, and no external assets. `tests/test_dashboard.py` fails the build if a CDN reference, remote script, or `@import` appears, so keep it self-contained.
- **Escape everything.** All dynamic values interpolated into HTML go through `esc()` in `static/index.html`. Do not concatenate raw API data into markup.
- **Constants are duplicated between layers.** The SLA hours table exists in `store.py` (`_SLA_HOURS`) and in `static/index.html` (`SLA_HOURS`), and the escalation rule exists in both. If you change one, change both, and update the tests that pin them.
- **The logo is a control.** The Aurus logo image is the escalation button (`id="escalateBtn"`). Keep that wiring intact when touching the header.

## Known gaps are load-bearing

The eight issues listed in `AGENTS.md` (SLA not recomputed on priority change, ID truncation, unclearable assignee, naive datetimes, unvalidated `status` query param, no thread safety, no field constraints, shared test state) are documented deliberately. **Leave them alone unless the task explicitly asks for them.** If your change interacts with one, mention the interaction in your PR description. The annotated list lives in [Known gaps](background--known-gaps).
