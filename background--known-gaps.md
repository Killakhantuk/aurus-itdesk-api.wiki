# Known gaps

`AGENTS.md` lists eight correctness issues under the heading "Known gaps (do not fix unless explicitly asked)" and states the rule plainly: "These correctness issues exist in the current code. Leave them alone unless the task explicitly asks for them."

So these are deliberate. They appear to be teaching and demo anchors: each is a real, reachable defect that demonstrates a specific failure mode without threatening the demo. A contributor's job is to know them, not fix them; if a change interacts with one, say so in the PR description. The full convention context is in [Patterns and conventions](how-to-contribute--patterns-and-conventions), and the general design rationale behind these pages is in [Design decisions](background--design-decisions).

| # | One line | Location |
| --- | --- | --- |
| 1 | SLA deadline not recomputed on priority change | `store.py` (`update`) |
| 2 | 8-char truncated UUID can collide and silently overwrite | `store.py` (`create`) |
| 3 | Assignee cannot be cleared through PATCH | `store.py` (`update`), `models.py` |
| 4 | Naive `datetime.utcnow()` in create/update | `store.py:56`, `store.py:116` |
| 5 | Unvalidated `status` query param returns 200 `[]` | `main.py` (`list_tickets`) |
| 6 | No thread safety on the shared dict | `store.py`, `main.py` |
| 7 | No length constraints on title/description | `models.py` |
| 8 | Shared test state, no fixture isolation | `tests/test_tickets.py` |

### 1. SLA deadlines are not recomputed on priority change

`TicketStore.create` (`store.py:66`) computes the deadline once, from the priority at creation time: `now + timedelta(hours=_SLA_HOURS[req.priority])`. Nothing recomputes it afterwards — `TicketStore.update` (`store.py:108`) changes `priority` and stamps `updated_at` but never touches `sla_deadline`.

What you see: escalating a ticket to `critical` keeps the deadline computed for its original priority. A ticket created as `low` gets a 72-hour deadline; if it is patched to `critical` hours later, the 4-hour target never applies. The deadline stays far in the future, so the ticket may never breach SLA and auto-escalation may never fire for it.

Why it stays: the deadline-at-creation contract is the documented behavior, and `AGENTS.md` pins the gap explicitly. A fix would touch `TicketStore.update`: recompute `sla_deadline` when `req.priority` is not `None`.

### 2. ID collision risk

`TicketStore.create` (`store.py:58`) truncates the UUID to `str(uuid.uuid4())[:8]` — eight hex characters, about 32 bits of entropy — and then inserts with a plain `self._tickets[ticket.id] = ticket` (`store.py:68`), which overwrites an existing key without checking.

What you see: by the birthday bound, collisions become likely around 65,000 tickets. At that scale a create can silently overwrite an existing ticket — the old ticket disappears, no error is raised, and the new one takes its place under the same ID.

Why it stays: demo scale never gets near the threshold, so the cheap ID stays cheap. A fix would touch `TicketStore.create`: use the full UUID, or check the key before inserting.

### 3. Assignee cannot be cleared

Because `None` means "no change" in the PATCH semantics, `TicketStore.update` (`store.py:114`) keeps the stored assignee whenever the request sends `null`: `req.assignee if req.assignee is not None else ticket.assignee`. `UpdateTicketRequest.assignee` in `models.py` is `Optional[str] = None`, so there is no other way to express "unassign".

What you see: `PATCH {"assignee": null}` is indistinguishable from omitting the field — no request unassigns a ticket. The dashboard's "Unassigned" dropdown option sends exactly that `null`, the server ignores it, and the UI still shows a success toast while the row keeps its assignee. There is a follow-on effect: assigned tickets are excluded from escalation, so a wrongly-assigned critical ticket can neither auto-escalate nor be unassigned.

Why it stays: the convention deliberately chose one simple signal (`None` = no change) over a more complete merge protocol. A fix would touch `models.py` and `TicketStore.update`: introduce a sentinel value or an explicit clear flag for assignee.

### 4. `datetime.utcnow()` in existing code

`TicketStore.create` (`store.py:56`) and `TicketStore.update` (`store.py:116`) stamp time with `datetime.utcnow()`, which is deprecated (Python 3.12+) and produces naive datetimes. Meanwhile `TicketStore.escalate_overdue` (`store.py:80`) is fully timezone-aware and even repairs naive stored deadlines defensively (`if deadline.tzinfo is None: deadline = deadline.replace(tzinfo=timezone.utc)`).

What you see: timestamps on the wire carry no offset. The dashboard compensates — `parseDate` in `static/index.html` appends `Z` to any value lacking an offset — and escalation keeps working only because of the explicit `tzinfo` repair. Mixing naive and aware values in one store would otherwise break comparisons.

Why it stays: `AGENTS.md` pins the rule to new code (`datetime.now(timezone.utc)`) and explicitly lists the legacy call sites as a known gap; the boundary appears deliberate. A fix would touch `store.py` only: replace both `utcnow()` calls with `datetime.now(timezone.utc)`.

### 5. Unvalidated `status` query param

`def list_tickets(status: Optional[str] = None)` at `main.py:30` types the filter as a plain string rather than a `Literal`, so any value passes through to `TicketStore.list`, which does an exact-match filter over it.

What you see: `GET /tickets?status=anything` returns `200 []` instead of a 422. A typo like `?status=opne` returns an empty list that is indistinguishable from "no tickets of that status", hiding the mistake from scripts and callers instead of surfacing it.

Why it stays: the exact-match filter is the simple documented behavior, and the typed param was deferred. A fix would touch one line in `main.py:30`: type the param as `Optional[Literal["open", "in_progress", "resolved", "closed", "escalated"]]`.

### 6. No thread safety

Every handler in `main.py` is a sync `def`, so FastAPI runs them in a threadpool — dozens of threads against the single `self._tickets` dict in `store.py`, with no locking anywhere. `TicketStore.update` does a read-modify-write (`get` → `model_copy` → assign back, `store.py:108`), and `escalate_overdue` (`store.py:80`) iterates while it writes.

What you see: under concurrent requests, changes can be lost. Two PATCHes to the same ticket race on read-modify-write, and last write wins on the whole object; an escalation can overwrite a status change another thread just committed. Under single-user demo load it never shows.

Why it stays: the demo is effectively single-user, so the lock was never needed. A fix would touch `store.py`: wrap the mutating operations in a `threading.Lock`.

### 7. No field constraints

`title` and `description` in `CreateTicketRequest` (`models.py`) are bare `str` fields — no `min_length`, no `max_length`, no content constraints.

What you see: the API accepts `{"title": "", "description": ""}` with a 201, and there is no cap on length, so a multi-megabyte title is stored, sorted, and echoed back on every list response. The dashboard applies its own non-empty check in `submitCreate` (`static/index.html`), but that is client-side only and trivially bypassed.

Why it stays: demo inputs are well-behaved, and the models stay declaratively simple. A fix would touch `models.py` only: add `Field(min_length=1, max_length=...)` to both fields.

### 8. Shared test state

`tests/test_tickets.py` imports the module-level `store` from `main` and builds one `TestClient` at module scope. Every test mutates that same store, and there are no fixtures. `test_list_tickets` asserts `len > 0` — true only because seed data exists; the seed escalation test requires the seeded critical ticket to still be `open` when it runs; tickets created by one test leak into every later test's responses; and `_set_sla_deadline` reaches directly into `store._tickets`.

What you see: the suite passes as written, in file order, but the tests are order-dependent and seed-dependent. Run in a different order, or against a fresh store without seeds, and assertions break — the failures would point at test isolation, not product code.

Why it stays: the module-level store keeps the suite minimal and makes the seed-data tests possible without any fixture machinery. A fix would touch `tests/test_tickets.py` plus a `conftest.py`: build a fresh app and store per test.

---

For maintenance work that goes beyond these gaps, see [Cleanup opportunities](cleanup-opportunities). The store internals these gaps live in are documented in [In-memory ticket store](systems--in-memory-store), the affected endpoints in [REST endpoints](api--rest-endpoints), and how the test suite is organized in [Testing](how-to-contribute--testing).
