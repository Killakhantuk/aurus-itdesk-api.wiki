# Architecture

The service is a single FastAPI application with three Python layers and a static frontend. Requests enter through route handlers in `main.py`, are validated against Pydantic models in `models.py`, and all data logic lives in `TicketStore` in `store.py`. The store is a plain Python dict populated by startup initialization; storage is in-memory for the v1 POC, with database persistence planned for v2.

## The three layers

Dependencies flow strictly downward. Route handlers never touch the ticket dict directly, and the store knows nothing about HTTP.

| Layer | File | Responsibility |
| --- | --- | --- |
| Routes | `main.py` | Parse input, call the store, map results to status codes, raise RFC 7807 404s |
| Models | `models.py` | The contract between routes and store: request bodies in, `Ticket` out |
| Store | `store.py` | ID generation, SLA computation, filtering, sorting, startup initialization, escalation scan |

```mermaid
graph TD
    subgraph Clients
        D[Dashboard<br/>static/index.html]
        C[API consumers<br/>curl, scripts]
    end
    subgraph main.py
        R[Route handlers]
        FR[GET / serves dashboard]
        ST[ /static mount]
    end
    M[Pydantic models<br/>models.py]
    subgraph store.py
        TS[TicketStore]
        MEM[(In-memory dict)]
    end
    C -->|JSON| R
    D -->|fetch, same REST API| R
    D -->|HTML| FR
    R -->|request models| M
    R -->|create / update / escalate calls| TS
    TS --> MEM
    TS -->|Ticket responses| R
```

## Request lifecycle

A write request moves through all three layers. For example, `PATCH /tickets/{id}` with `{"status": "in_progress"}`:

1. FastAPI parses the body into `UpdateTicketRequest` (`models.py`). Fields left out of the JSON stay `None`, which means "leave unchanged".
2. `update_ticket` in `main.py` calls `store.update(ticket_id, req)`.
3. `TicketStore.update` in `store.py` builds the replacement ticket with `model_copy(update={...})`, applying each field only when it is not `None`, and stamps `updated_at`.
4. The updated `Ticket` travels back up and FastAPI serializes it using the `response_model=Ticket` declared on the route.

Read requests are simpler: `store.list()` returns all tickets sorted newest-first by `created_at`, with an optional exact-match status filter.

## SLA deadlines

`store.py` owns all time logic:

- `_SLA_HOURS` maps priority to hours: low 72, medium 24, high 8, critical 4. The deadline is computed once, at creation: `sla_deadline = now + timedelta(hours=_SLA_HOURS[priority])`. A later priority change does not recompute it.
- `_load_initial_tickets` runs the startup initialization, creating four preconfigured operational records on every boot and force-dating the critical one two hours into the past, so the queue opens with a visible overdue record.

The same deadline drives two downstream readers. The dashboard mirrors the SLA table in JavaScript (`SLA_HOURS` in `static/index.html`) to show an SLA hint in the create modal and remaining/overdue times per row. `POST /tickets/escalate` consumes it server-side: `TicketStore.escalate_overdue_critical` escalates a critical, unowned, `open` ticket when its stored deadline is in the past, normalizing mixed naive and aware deadlines through the `_as_aware_utc` helper before comparing. The rules are detailed in [SLA auto-escalation](features--sla-escalation).

## The dashboard

`GET /` returns `static/index.html` as a `FileResponse`, and `app.mount("/static", ...)` serves the logos. The dashboard is one self-contained file with no framework, no build step, and no external assets. `tests/test_dashboard.py` enforces that self-containment: it fails if the page references a CDN or imports remote styles, and it asserts the page contains the API path strings `/tickets` and `/tickets/escalate`, so the dashboard's escalation trigger stays aligned with the server route.

All dashboard interactions go through the same REST API via `fetch()`: listing, creating, patching status and assignee, deleting, and triggering escalation from the Aurus logo. There is no server-side rendering and no state on the server beyond the ticket dict. See [Service desk dashboard](features--service-desk-dashboard).

## Threading model

Every route handler is a plain synchronous function, so FastAPI runs each request in a threadpool against the shared dict in `TicketStore`. There is no locking. Concurrent read-modify-write operations can race; this is a documented engineering consideration, covered in [Known gaps](background--known-gaps).

## Language mix

Measured in non-blank lines, the dashboard dominates: `static/index.html` holds about 1,370 of roughly 1,671 source lines (82%). The Python core (`main.py`, `models.py`, `store.py`) is about 186 lines (11%), and the two test files add about 115 (7%). So most of this codebase is frontend, and most of that file is CSS. The full breakdown, including churn and commit activity, is in [By the numbers](by-the-numbers).
