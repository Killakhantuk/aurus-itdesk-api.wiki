# Architecture

The service is a single FastAPI application with three Python layers and a static frontend. Requests enter through route handlers in `main.py`, are validated against Pydantic models in `models.py`, and all data logic lives in `TicketStore` in `store.py`. Nothing is persisted; the store is a plain Python dict seeded with demo tickets at startup.

## The three layers

Dependencies flow strictly downward. Route handlers never touch the ticket dict directly, and the store knows nothing about HTTP.

| Layer | File | Responsibility |
| --- | --- | --- |
| Routes | `main.py` | Parse input, call the store, map results to status codes, raise RFC 7807 404s |
| Models | `models.py` | The contract between routes and store: request bodies in, `Ticket` out |
| Store | `store.py` | ID generation, SLA computation, filtering, sorting, seed data, escalation |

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
    R -->|create / update calls| TS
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

## SLA and escalation engine

`store.py` owns all time logic:

- `_SLA_HOURS` maps priority to hours: low 72, medium 24, high 8, critical 4. The deadline is computed once, at creation: `sla_deadline = now + timedelta(hours=_SLA_HOURS[priority])`.
- `escalate_overdue` scans the queue and escalates tickets that are simultaneously critical priority, open status, unassigned, and past deadline. It writes `status="escalated"` and a fresh `updated_at`. The one timezone-aware code path in the store lives here; it also repairs naive deadlines before comparing.
- `_seed` creates four demo tickets on every startup and force-dates the critical one two hours into the past, so escalation is demonstrable immediately after boot.

The dashboard mirrors the same SLA table in JavaScript (`SLA_HOURS` in `static/index.html`) to show an SLA hint in the create modal, and mirrors the escalation rule in `isEscalationCandidate` to highlight eligible rows.

## The dashboard

`GET /` returns `static/index.html` as a `FileResponse`, and `app.mount("/static", ...)` serves the logos. The dashboard is one self-contained file with no framework, no build step, and no external assets. `tests/test_dashboard.py` enforces that self-containment: it fails if the page references a CDN or imports remote styles, and it verifies the page targets the real API paths (`/tickets`, `/tickets/escalate`).

All dashboard interactions go through the same REST API via `fetch()`: listing, creating, patching status and assignee, deleting, and triggering escalation. There is no server-side rendering and no state on the server beyond the ticket dict.

## Threading model

Every route handler is a plain synchronous function, so FastAPI runs each request in a threadpool against the shared dict in `TicketStore`. There is no locking. Concurrent read-modify-write operations can race; this is documented as known gap #6 in [Known gaps](background--known-gaps).

## Language mix

Measured in non-blank lines, the dashboard dominates: `static/index.html` holds about 1,370 of roughly 1,675 source lines (82%). The Python core (`main.py`, `models.py`, `store.py`) is about 180 lines (11%), and the two test files add about 125 (7%). So most of this codebase is frontend, and most of that file is CSS. The full breakdown, including churn and commit activity, is in [By the numbers](by-the-numbers).
