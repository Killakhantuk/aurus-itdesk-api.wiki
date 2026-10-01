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

One consequence to know before designing around it: because `None` means "no change", there is no way to unassign a ticket through the API. That is a documented limitation, covered in [Known gaps](background--known-gaps).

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

New code must use `datetime.now(timezone.utc)`. Do not use `datetime.utcnow()`: it is deprecated (Python 3.12+) and produces naive datetimes. The timezone-aware call sites in the store are `TicketStore._load_initial_tickets`, which backdates the preconfigured critical record's deadline, and `TicketStore.escalate_overdue_critical`, which stamps its scan time and the escalated `updated_at`. Deadline comparisons go through the module-level `_as_aware_utc` helper in `store.py`, which treats a naive datetime as UTC so mixed stored values compare safely.

Legacy `datetime.utcnow()` calls remain in `store.py`, in `create` (`store.py:63`) and `update` (`store.py:95`); they are a documented limitation. Do not copy them into new code. The dashboard compensates client-side: `parseDate` in `static/index.html` appends `Z` to any timestamp lacking an offset so naive UTC values render correctly.

## Hard rules

- **Never log PII**: no user emails, employee IDs, or personal data in logs.
- **Every new endpoint must declare a `response_model`.**
- **Tests are required before any task is considered complete.**
- **Storage stays in-memory.** The v1 POC keeps all state in memory; database persistence is planned for v2.

## Dashboard conventions

- **Vanilla only.** `static/index.html` has no framework, no build step, and no external assets. `tests/test_dashboard.py` fails the build if a CDN reference, remote script, or `@import` appears, so keep it self-contained.
- **Escape everything.** All dynamic values interpolated into HTML go through `esc()` in `static/index.html`. Do not concatenate raw API data into markup.
- **Constants are duplicated between layers.** The SLA hours table exists in `store.py` (`_SLA_HOURS`) and in `static/index.html` (`SLA_HOURS`), and the dashboard's `isEscalationCandidate` re-implements the eligibility rule that `TicketStore.escalate_overdue_critical` applies server-side. If you change one, change both, and update the tests that pin them.
- **The logo is a control.** The Aurus logo image carries `id="escalateBtn"` and a click listener wired to `runEscalation`, which posts to `POST /tickets/escalate` and reports the result in a banner and toast. Treat it as an interactive element when touching the header, and change the wiring deliberately rather than by accident.

## Known gaps

Eight implementation considerations (SLA not recomputed on priority change, ID truncation, unclearable assignee, naive datetimes, unvalidated `status` query param, no thread safety, no field constraints, shared test state) are current, reachable behavior rather than accidents. `AGENTS.md` carried this list as a do-not-fix section until the repository was re-created on 30 September 2026; the annotated list now lives in [Known gaps](background--known-gaps). Treat them as facts of the v1 POC: several are pinned by tests, so a change that touches one should update the tests that pin it and mention the interaction in the PR description.
