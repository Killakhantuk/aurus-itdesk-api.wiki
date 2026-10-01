# Getting started

The service is a single Python process with no environment variables and no external services. Storage is in-memory for the v1 POC, with database persistence planned for v2, so there is no database to provision. Install, run, and test in three commands.

## Prerequisites

- Python 3.10 or newer. The code uses `dict[str, Ticket]` generics, Pydantic v2, and `Literal` types. The reference environment runs Python 3.14.
- `pip` for dependencies. That is all; there is no message queue or external service, and no database until the planned v2 persistence layer.

## Install

```bash
pip install -r requirements.txt
```

`requirements.txt` lists `fastapi`, `uvicorn[standard]`, `pydantic`, `httpx` (needed by `TestClient`), and `pytest`. Versions are unpinned.

## Run

```bash
uvicorn main:app --reload
```

Then open:

- `http://127.0.0.1:8000/` — the service desk dashboard
- `http://127.0.0.1:8000/docs` — interactive OpenAPI docs
- `http://127.0.0.1:8000/tickets` — the ticket list as JSON

Startup initialization creates four preconfigured operational records on every boot. One of them, "Critical: Authentication service down", is deliberately backdated two hours past its SLA deadline, so the dashboard opens with a visibly overdue record: a nonzero "Past SLA" tile and an overdue entry in the queue's SLA column.

## Test

```bash
pytest
```

All 17 tests run through FastAPI's `TestClient` against the real app object and pass in about a quarter of a second. You will see `DeprecationWarning` messages about `datetime.utcnow()` coming from `store.py`, plus Starlette's deprecation notice about the `httpx`-backed `TestClient`; those are documented legacy paths, expected, and unrelated to your install. Details on the suite and its patterns are in [Testing](how-to-contribute--testing).

## Try the API

```bash
# Create a ticket (SLA deadline is computed from priority)
curl -X POST http://127.0.0.1:8000/tickets \
  -H "Content-Type: application/json" \
  -d '{"title": "Printer offline", "description": "4th floor printer", "priority": "low"}'

# List all tickets (newest first), or filter by status
curl http://127.0.0.1:8000/tickets
curl "http://127.0.0.1:8000/tickets?status=open"

# Partial update: only the fields you send change
curl -X PATCH http://127.0.0.1:8000/tickets/<id> \
  -H "Content-Type: application/json" \
  -d '{"status": "in_progress"}'

# Run the SLA escalation scan and see which tickets were escalated
curl -X POST http://127.0.0.1:8000/tickets/escalate

# Delete a ticket
curl -X DELETE http://127.0.0.1:8000/tickets/<id>
```

Unknown IDs return 404 with an RFC 7807 body: `{"type": "about:blank", "title": "Ticket not found", "status": 404}`. The escalation scan returns `200` with the list of tickets it escalated (an empty list when nothing qualified). The complete route reference, including status codes and response shapes, is in [REST endpoints](api--rest-endpoints).

## Project layout

| Path | Purpose |
| --- | --- |
| `main.py` | FastAPI app, six routes, static mount, dashboard handler |
| `models.py` | Pydantic request/response models with `Literal` status and priority |
| `store.py` | `TicketStore`: dict storage, IDs, SLA math, startup initialization, escalation scan |
| `static/index.html` | The dashboard (HTML + CSS + JavaScript, one file) |
| `tests/` | Integration tests for the API and dashboard guards |
| `README.md` | Project overview, quick start, and API summary |
| `.github/workflows/` | Droid tag-triggered exec and automatic review workflows |

Before writing code, read [Patterns and conventions](how-to-contribute--patterns-and-conventions); `AGENTS.md` rules are binding for this repo.
