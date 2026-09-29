# In-memory ticket store

Active contributors: Killakhantuk

## Purpose

`TicketStore` in `store.py` is the data layer of the service. It exists because the project deliberately keeps storage in memory: no database dependency, no migrations, no connection pool. The class wraps a single `dict[str, Ticket]` and exposes the operations the routes need, so `main.py` never touches the dict and never computes a timestamp.

Three responsibilities are concentrated here, all of which the other layers depend on:

- **Identity and time.** IDs, `created_at`, `updated_at`, and `sla_deadline` are all produced by the store. Routes pass through request models and nothing else.
- **Queue semantics.** Newest-first ordering, exact-match status filtering, and the definition of what counts as an overdue ticket.
- **Lifecycle.** Creation, partial update, deletion, and the escalation write.

## Key abstractions

| Name | Location | What it is |
| --- | --- | --- |
| `TicketStore` | `store.py` | The class. Holds `self._tickets: dict[str, Ticket]` and every data operation. |
| `_SLA_HOURS` | `store.py` | Module-level map `{"low": 72, "medium": 24, "high": 8, "critical": 4}`. The only SLA policy constant. |
| `_SEED_TICKETS` | `store.py` | List of four `(title, description, priority, assignee)` tuples used to populate the store at startup. |
| `TicketStore.create(req)` | `store.py` | Generates the ID and timestamps, computes the SLA deadline, inserts the ticket, returns it with `status="open"`. |
| `TicketStore.get(ticket_id)` | `store.py` | `dict.get` lookup. Returns `None` when missing, which the routes turn into an RFC 7807 404. |
| `TicketStore.list(status_filter=None)` | `store.py` | Returns all tickets sorted newest-first by `created_at`; applies an exact-match status filter when one is given. |
| `TicketStore.update(ticket_id, req)` | `store.py` | Ignore-if-`None` partial update via `model_copy`, stamps `updated_at`. Returns `None` for an unknown ID. |
| `TicketStore.delete(ticket_id)` | `store.py` | Removes the entry. Returns `False` instead of raising when the ID is unknown. |
| `TicketStore.escalate_overdue()` | `store.py` | Scans for critical, open, unassigned, past-deadline tickets, sets `status="escalated"`, returns the list it changed. |
| `TicketStore._seed()` | `store.py` | Runs once from `__init__`. Creates the four demo tickets and force-dates the critical one. |

## How it works

### Seeding

`TicketStore.__init__` creates an empty dict and calls `_seed()` immediately, so the store is never empty at import time. `_seed` loops over `_SEED_TICKETS` and calls `self.create(...)` for each tuple, which means seed tickets go through exactly the same code path as API-created ones and get real UUID-derived IDs and real SLA deadlines.

The last tuple is the critical authentication outage. After creating it, `_seed` compares the title against the literal string `"Critical: Authentication service down — all users locked out"` (note the em-dash, U+2014) and, on a match, overwrites that entry with `model_copy(update={"sla_deadline": datetime.now(timezone.utc) - timedelta(hours=2)})`. The result is one seeded ticket whose deadline is already in the past, so `POST /tickets/escalate` has something to escalate on a fresh boot. The title comparison is a brittle string match against the seed list; changing the seed text without changing the check leaves the escalation demo quietly broken.

### ID generation

`create` builds `id=str(uuid.uuid4())[:8]`. Truncating a UUID4 to eight hex characters leaves about 32 bits of entropy, so collisions become plausible around 65,000 tickets. The insert is a plain `self._tickets[ticket.id] = ticket`, so a collision silently overwrites an existing ticket instead of failing. This is known gap #2 in [Known gaps](background--known-gaps).

### SLA math

The deadline is computed once, at creation:

```python
sla_deadline=now + timedelta(hours=_SLA_HOURS[req.priority])
```

Nothing recomputes it afterwards. A later `PATCH` that changes priority leaves the original deadline in place, so escalating a ticket to `critical` does not shorten its SLA. That is known gap #1, and the mechanism is described in [SLA escalation](features--sla-escalation).

### Listing

`list` copies the values into a list, optionally filters on an exact `status` match, and sorts by `created_at` descending. The sort key is the stored naive datetime, so ordering is consistent within a process. The filter compares against the raw string passed in: a query value that is not a legal status simply matches nothing and returns an empty list rather than raising.

### Update semantics

`update` reads the current ticket, then builds a replacement with `model_copy(update={...})`, choosing each field with an explicit `if req is not None` fallback to the stored value. Then it stamps `updated_at` with `datetime.utcnow()` and writes the new object back under the same ID. Models are never mutated in place, which keeps the stored object and any reference a caller is holding independent.

Because `None` means "no change", there is no way to clear `assignee`. Sending `{"assignee": null}` is indistinguishable from omitting the field. Known gap #3.

### Escalation scan

`escalate_overdue` is the only method with timezone-aware logic. It walks `self.list()` and skips any ticket that fails one of four conditions: priority must be `critical`, status must be `open`, the assignee must be absent or blank (`ticket.assignee is not None and ticket.assignee.strip()` is treated as assigned), and the deadline must exist. Tickets created through `create` have naive deadlines from `datetime.utcnow()`, while the comparison target `now` is `datetime.now(timezone.utc)`, so the scan repairs the stored value before comparing:

```python
if deadline.tzinfo is None:
    deadline = deadline.replace(tzinfo=timezone.utc)
```

That repair assumes the naive value was meant as UTC, which holds for deadlines written by `create`. After the comparison, matching tickets are rewritten with `status="escalated"` and a fresh timezone-aware `updated_at`, and collected into the return list. Because the store's own timestamps are naive (known gap #4), a process can hold a mix of naive and aware datetimes at the same time.

### Dict lifecycle

```mermaid
graph LR
    A["__init__ -> _seed()<br/>4 tickets"] --> B[(dict of tickets)]
    B --> C["create()<br/>new id, open, SLA set"]
    C --> B
    B --> D["update()<br/>model_copy, updated_at"]
    D --> B
    B --> E["escalate_overdue()<br/>critical + open + unassigned<br/>+ past deadline -> escalated"]
    E --> B
    B --> F["delete()<br/>del dict[id]"]
    F --> G[(ticket gone)]
```

## Integration points

Callers, in order of how much they depend on the store:

- `main.py` creates the single module-level instance (`store = TicketStore()`) and calls one method per route: `create`, `list`, `get`, `update`, `delete`, `escalate_overdue`. The route handlers translate `None` returns into 404s and otherwise return the model straight through the declared `response_model`.
- `static/index.html` never touches the store directly, but every dashboard action ends in one of those routes.
- `tests/test_tickets.py` imports the app and the store, then bypasses the API to force deadlines: `_set_sla_deadline` calls `store.get(...)` and writes `store._tickets[ticket_id] = ticket.model_copy(update={"sla_deadline": deadline})`. That reaches into the private dict because no public method sets a deadline after creation. Tests share this one store instance with no fixture isolation, so state leaks between them (known gap #8).

There is no second consumer of the store and no dependency injection layer; swapping the store for a different implementation means changing how `main.py` obtains it.

## Thread-safety caveat

Every route handler is a synchronous `def`, so FastAPI runs it in a threadpool. All of those threads share one `TicketStore` and one dict, and the class contains no lock. Read-modify-write sequences — `update`, `escalate_overdue`, `_seed` — are not atomic, so two concurrent requests can interleave: a lost update in `update`, or double escalation of the same ticket. `escalate_overdue` is the widest race because it iterates the whole collection and writes back per item.

This is known gap #6. Nothing in the current code guards against it, and any fix has to decide whether to serialize at the store, at the route, or by moving the handlers off the threadpool. See [Known gaps](background--known-gaps).

## Entry points for modification

- **SLA policy changes** go in `_SLA_HOURS` in `store.py`. The dashboard holds a copy of the same table in `static/index.html`, and `tests/test_dashboard.py` guards the frontend; changing one without the other leaves the UI hint wrong.
- **New fields on a ticket** start in `models.py`, then need handling in `create` (defaults) and `update` (the ignore-if-`None` branch), and finally a column in the dashboard table.
- **New query behavior** (sort order, pagination, additional filters) belongs in `list`, keeping the HTTP layer free of data logic.
- **Changing the escalation rule** means editing the skip conditions in `escalate_overdue`. The dashboard mirrors the same rule in `isEscalationCandidate`, so both sides need updating; the tests in `tests/test_tickets.py` assert the four conditions.
- **Replacing storage** means writing a class with the same method surface and changing the instantiation in `main.py`. The routes and models do not need to change.
- **Any change here needs tests.** The project requires tests before a task is complete, and [Testing](how-to-contribute--testing) describes the current suite and its shared-state limitation.

Related: [Ticket](primitives--ticket) for the object being stored, [Ticket management](features--ticket-management) for the route-level workflow, [SLA escalation](features--sla-escalation) for the deadline and scan rules in context.
