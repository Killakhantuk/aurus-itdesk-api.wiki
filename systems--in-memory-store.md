# In-memory ticket store

Active contributors: Killakhantuk

## Purpose

`TicketStore` in `store.py` is the data layer of the service. It exists because the v1 POC deliberately keeps storage in memory: no database dependency, no migrations, no connection pool. Database persistence is planned for v2. The class wraps a single `dict[str, Ticket]` and exposes the operations the routes need, so `main.py` never touches the dict and never computes a timestamp.

Three responsibilities are concentrated here, all of which the other layers depend on:

- **Identity and time.** IDs, `created_at`, `updated_at`, and `sla_deadline` are all produced by the store. Routes pass through request models and nothing else.
- **Queue semantics.** Newest-first ordering, exact-match status filtering, and the definition of what counts as an overdue ticket.
- **Lifecycle.** Creation, partial update, and deletion.

## Key abstractions

| Name | Location | What it is |
| --- | --- | --- |
| `TicketStore` | `store.py` | The class. Holds `self._tickets: dict[str, Ticket]` and every data operation. |
| `_SLA_HOURS` | `store.py` | Module-level map `{"low": 72, "medium": 24, "high": 8, "critical": 4}`. The only SLA policy constant. |
| `_as_aware_utc(dt)` | `store.py` | Module-level helper. Interprets a naive datetime as UTC and returns aware values unchanged, so mixed stored deadlines compare safely. Used by the escalation scan. |
| `_INITIAL_TICKETS` | `store.py` | List of four `(title, description, priority, assignee)` tuples used to populate the store at startup. |
| `TicketStore.create(req)` | `store.py` | Generates the ID and timestamps, computes the SLA deadline, inserts the ticket, returns it with `status="open"`. |
| `TicketStore.get(ticket_id)` | `store.py` | `dict.get` lookup. Returns `None` when missing, which the routes turn into an RFC 7807 404. |
| `TicketStore.list(status_filter=None)` | `store.py` | Returns all tickets sorted newest-first by `created_at`; applies an exact-match status filter when one is given. |
| `TicketStore.escalate_overdue_critical()` | `store.py` | Scans a snapshot of the dict, moves each critical, unowned, past-deadline `open` ticket to `escalated`, and returns the escalated tickets sorted newest-first by `created_at`. |
| `TicketStore.update(ticket_id, req)` | `store.py` | Ignore-if-`None` partial update via `model_copy`, stamps `updated_at`. Returns `None` for an unknown ID. |
| `TicketStore.delete(ticket_id)` | `store.py` | Removes the entry. Returns `False` instead of raising when the ID is unknown. |
| `TicketStore._load_initial_tickets()` | `store.py` | Runs once from `__init__`. Creates the four preconfigured operational records and backdates the critical one. |

## How it works

### Seeding

`TicketStore.__init__` creates an empty dict and calls `_load_initial_tickets()` immediately, so the store is never empty at import time. `_load_initial_tickets` loops over `_INITIAL_TICKETS` and calls `self.create(...)` for each tuple, which means startup records go through exactly the same code path as API-created ones and get real UUID-derived IDs and real SLA deadlines.

The last tuple is the critical authentication outage. After creating it, `_load_initial_tickets` compares the title against the literal string `"Critical: Authentication service down — all users locked out"` (note the em-dash, U+2014) and, on a match, overwrites that entry with `model_copy(update={"sla_deadline": datetime.now(timezone.utc) - timedelta(hours=2)})`. The result is one preconfigured ticket whose deadline is already in the past, so a fresh boot opens with a visibly overdue record in the dashboard's SLA column and "Past SLA" tile. The backdated value is also the one timezone-aware datetime in a fresh store: `create` and `update` write naive UTC values (implementation consideration #4), so the process holds a mix of naive and aware datetimes from the first boot.

The title comparison is a brittle string match against the startup list; changing the startup text without changing the check quietly skips the backdating step.

### ID generation

`create` builds `id=str(uuid.uuid4())[:8]`. Truncating a UUID4 to eight hex characters leaves about 32 bits of entropy, so collisions become plausible around 65,000 tickets. The insert is a plain `self._tickets[ticket.id] = ticket`, so a collision silently overwrites an existing ticket instead of failing. This is implementation consideration #2 in [Known gaps](background--known-gaps).

### SLA math

The deadline is computed once, at creation:

```python
sla_deadline=now + timedelta(hours=_SLA_HOURS[req.priority])
```

Nothing recomputes it afterwards. A later `PATCH` that changes priority leaves the original deadline in place, so raising a ticket to `critical` does not shorten its SLA. That is implementation consideration #1, and the deadline table is documented in [Ticket management](features--ticket-management).

### Listing

`list` copies the values into a list, optionally filters on an exact `status` match, and sorts by `created_at` descending. The sort key is the stored naive datetime, so ordering is consistent within a process. The filter compares against the raw string passed in: a query value that is not a legal status simply matches nothing and returns an empty list rather than raising.

### Escalation scan

`escalate_overdue_critical` is the store's only method that walks the whole queue and rewrites more than one ticket. It is called by the `POST /tickets/escalate` route (`escalate_tickets` in `main.py`).

The scan walks a `list(self._tickets.values())` snapshot of the dict directly rather than going through `list()`, and escalates a ticket only when it is critical, `open`, unowned, has a deadline, and that deadline is strictly in the past:

```python
now = datetime.now(timezone.utc)
for ticket in list(self._tickets.values()):
    if (
        ticket.priority == "critical"
        and ticket.status == "open"
        and not (ticket.assignee and ticket.assignee.strip())
        and ticket.sla_deadline is not None
        and _as_aware_utc(ticket.sla_deadline) < now
    ):
```

Normalization lives in the module-level `_as_aware_utc` helper rather than inline in the method: it interprets a naive datetime as UTC and returns aware values unchanged. The helper is needed because the store mixes naive and aware datetimes (implementation consideration #4): a freshly created ticket carries a naive `sla_deadline`, while the backdated startup record carries an aware one, and comparing the two directly would raise `TypeError`. Routing each deadline through the helper lets the scan compare both kinds in one pass.

Each qualifying ticket is replaced with `model_copy(update={"status": "escalated", "updated_at": now})` and written back under its own ID; the scan collects the replacements and returns them sorted newest-first by `created_at`. `now` is the timezone-aware `datetime.now(timezone.utc)` taken at the start of the scan, so escalated tickets get aware `updated_at` stamps. Because the scan only touches tickets that are still `open`, it is idempotent within a run: once a ticket is `escalated`, a second scan skips it. The eligibility table and examples are in [SLA auto-escalation](features--sla-escalation).

### Update semantics

`update` reads the current ticket, then builds a replacement with `model_copy(update={...})`, choosing each field with an explicit `if req is not None` fallback to the stored value. Then it stamps `updated_at` with `datetime.utcnow()` and writes the new object back under the same ID. Models are never mutated in place, which keeps the stored object and any reference a caller is holding independent.

Because `None` means "no change", there is no way to clear `assignee`. Sending `{"assignee": null}` is indistinguishable from omitting the field. Implementation consideration #3.

### Dict lifecycle

```mermaid
graph LR
    A["__init__ -> _load_initial_tickets()<br/>4 tickets"] --> B[(dict of tickets)]
    B --> C["create()<br/>new id, open, SLA set"]
    C --> B
    B --> D["update()<br/>model_copy, updated_at"]
    D --> B
    B --> E["escalate_overdue_critical()<br/>scan, status -> escalated"]
    E --> B
    B --> F["delete()<br/>del dict[id]"]
    F --> G[(ticket gone)]
```

## Integration points

Callers, in order of how much they depend on the store:

- `main.py` creates the single module-level instance (`store = TicketStore()`) and calls one method per route: `create`, `list`, `get`, `update`, `delete`, and `escalate_overdue_critical` for `POST /tickets/escalate`. The route handlers translate `None` returns into 404s and otherwise return the model straight through the declared `response_model`.
- `static/index.html` never touches the store directly, but every dashboard action ends in one of those routes, including the logo-triggered escalation scan.
- `tests/test_tickets.py` imports the app and drives the ticket routes through FastAPI's `TestClient`. The escalation tests create their own tickets through the `_create_ticket` helper, which POSTs a default ticket and returns its ID, and then push a deadline into the past with `_breach_sla`, which rewrites the entry via `model_copy` so the scan runs against a controlled breached value. Tests share the one module-level store instance with no fixture isolation, so state leaks between them (implementation consideration #8).

There is no second consumer of the store and no dependency injection layer; swapping the store for a different implementation means changing how `main.py` obtains it.

## Thread-safety caveat

Every route handler is a synchronous `def`, so FastAPI runs it in a threadpool. All of those threads share one `TicketStore` and one dict, and the class contains no lock. Read-modify-write sequences — `update` in particular — are not atomic, so two concurrent `PATCH` requests to the same ticket can interleave and silently drop one change; concurrent creates can also collide on the truncated ID (implementation consideration #2).

This is implementation consideration #6. Nothing in the current code guards against it, and any fix has to decide whether to serialize at the store, at the route, or by moving the handlers off the threadpool. `escalate_overdue_critical` widens the same window: it reads a `list(self._tickets.values())` snapshot and then writes each escalated ticket back, so a concurrent `PATCH` or a second simultaneous scan can interleave with it. See [Known gaps](background--known-gaps).

## Entry points for modification

- **SLA policy changes** go in `_SLA_HOURS` in `store.py`. The dashboard holds a copy of the same table in `static/index.html`, and `tests/test_dashboard.py` guards the frontend; changing one without the other leaves the UI hint wrong.
- **New fields on a ticket** start in `models.py`, then need handling in `create` (defaults) and `update` (the ignore-if-`None` branch), and finally a column in the dashboard table.
- **New query behavior** (sort order, pagination, additional filters) belongs in `list`, keeping the HTTP layer free of data logic.
- **Replacing storage** means writing a class with the same method surface and changing the instantiation in `main.py`. The routes and models do not need to change.
- **Any change here needs tests.** The project requires tests before a task is complete, and [Testing](how-to-contribute--testing) describes the current suite and its shared-state limitation.

Related: [Ticket](primitives--ticket) for the object being stored, [Ticket management](features--ticket-management) for the route-level workflow and SLA deadline policy.
