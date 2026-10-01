# Known gaps

This page records the current implementation considerations for the v1 POC: eight correctness issues that exist in the code today, documented so contributors understand current behavior.

`AGENTS.md` used to carry this list under a "Known gaps (do not fix unless explicitly asked)" heading. That section was dropped in the 30 Sep 2026 repo re-creation — it had already been removed on the demo baseline that became the new initial commit, so the re-created `AGENTS.md` never had it — which leaves this page as the only place the annotated list lives. The numbering below (1-8) is stable: other pages refer to "implementation consideration #N".

Nothing forbids fixing these. They are reachable behaviors that the current code exhibits, and several are pinned by tests, so a fix should update the tests that pin it (item #8 lists where that state lives) and mention the interaction in the PR description. A contributor should know them going in, and if a change interacts with one, say so in the PR. The full convention context is in [Patterns and conventions](how-to-contribute--patterns-and-conventions), and the general design rationale behind these pages is in [Design decisions](background--design-decisions).

| # | One line | Location |
| --- | --- | --- |
| 1 | SLA deadline not recomputed on priority change | `store.py` (`update`) |
| 2 | 8-char truncated UUID can collide and silently overwrite | `store.py` (`create`) |
| 3 | Assignee cannot be cleared through PATCH | `store.py` (`update`), `models.py` |
| 4 | Naive `datetime.utcnow()` in create/update | `store.py:63`, `store.py:95` |
| 5 | Unvalidated `status` query param returns 200 `[]` | `main.py` (`list_tickets`) |
| 6 | No thread safety on the shared dict | `store.py`, `main.py` |
| 7 | No length constraints on title/description | `models.py` |
| 8 | Shared test state, no fixture isolation | `tests/test_tickets.py` |

### 1. SLA deadlines are not recomputed on priority change

`TicketStore.create` (`store.py:62`) computes the deadline once, from the priority at creation time: `now + timedelta(hours=_SLA_HOURS[req.priority])` (`store.py:73`). Nothing recomputes it afterwards — `TicketStore.update` (`store.py:87`) changes `priority` and stamps `updated_at` but never touches `sla_deadline`.

What you see: raising a ticket to `critical` keeps the deadline computed for its original priority. A ticket created as `low` gets a 72-hour deadline; if it is patched to `critical` hours later, the 4-hour target never applies. The deadline stays far in the future, so the ticket may never show as breaching SLA even at critical priority — and the escalation scan, which reads the stored deadline, will not flag it either. The reverse also holds: because the scan reads the current `priority`, a ticket whose original deadline has already passed becomes escalation-eligible the moment it is set to `critical`.

Why it stays: the deadline-at-creation contract is the documented behavior for the v1 POC. A fix would touch `TicketStore.update`: recompute `sla_deadline` when `req.priority` is not `None`.

### 2. ID collision risk

`TicketStore.create` (`store.py:65`) truncates the UUID to `str(uuid.uuid4())[:8]` — eight hex characters, about 32 bits of entropy — and then inserts with a plain `self._tickets[ticket.id] = ticket` (`store.py:75`), which overwrites an existing key without checking.

What you see: by the birthday bound, collisions become likely around 65,000 tickets. At that scale a create can silently overwrite an existing ticket — the old ticket disappears, no error is raised, and the new one takes its place under the same ID.

Why it stays: POC scale never gets near the threshold, so the cheap ID stays cheap. A fix would touch `TicketStore.create`: use the full UUID, or check the key before inserting.

### 3. Assignee cannot be cleared

Because `None` means "no change" in the PATCH semantics, `TicketStore.update` (`store.py:92`) keeps the stored assignee whenever the request sends `null`: `req.assignee if req.assignee is not None else ticket.assignee`. `UpdateTicketRequest.assignee` in `models.py` (`models.py:27`) is `Optional[str] = None`, so there is no other way to express "unassign".

What you see: `PATCH {"assignee": null}` is indistinguishable from omitting the field — no request unassigns a ticket. The dashboard's "Unassigned" dropdown option sends exactly that `null`, the server ignores it, and the UI still shows a success toast while the row keeps its assignee. There is a follow-on effect: the escalation scan skips a ticket with a non-blank assignee, and the dashboard's escalation-eligibility flag mirrors that rule, so a wrongly-assigned critical ticket keeps its owner — and stays out of the escalation scan — until it is reassigned.

Why it stays: the convention chose one simple signal (`None` = no change) over a more complete merge protocol. A fix would touch `models.py` and `TicketStore.update`: introduce a sentinel value or an explicit clear flag for assignee.

### 4. `datetime.utcnow()` in existing code

`TicketStore.create` (`store.py:63`) and `TicketStore.update` (`store.py:95`) stamp time with `datetime.utcnow()`, which is deprecated (Python 3.12+) and produces naive datetimes. The timezone-aware values now come from three places: `TicketStore._load_initial_tickets` (`store.py:59`), which writes the backdated startup deadline with `datetime.now(timezone.utc)`; `TicketStore.escalate_overdue_critical`, which takes its scan time from `datetime.now(timezone.utc)` (`store.py:109`) and stamps the escalated `updated_at` with that same value (`store.py:121`); and the module-level `_as_aware_utc` helper (`store.py:10`), which the scan applies to each stored deadline before comparing it (`store.py:117`) and treats a naive value as UTC.

What you see: timestamps on the wire carry no offset, while the preconfigured critical record's `sla_deadline` and an escalated ticket's `updated_at` arrive with a `+00:00` offset — the same JSON field can carry both shapes depending on the ticket. The dashboard compensates — `parseDate` in `static/index.html` appends `Z` to any value lacking an offset — and any new comparison logic has to normalize first, because mixing naive and aware values in one store raises `TypeError`. `escalate_overdue_critical` already carries that normalization for its deadline comparison, and the escalation tests write aware deadlines through `_breach_sla`, so the store holds both shapes during a test run.

Why it stays: the convention applies to new code (`datetime.now(timezone.utc)`), and these two legacy call sites are simply the ones not converted yet. A fix would touch `store.py` only: replace both `utcnow()` calls with `datetime.now(timezone.utc)`. The scan already compares mixed shapes safely, so it keeps working once both sides are aware.

### 5. Unvalidated `status` query param

`def list_tickets(status: Optional[str] = None)` at `main.py:30` types the filter as a plain string rather than a `Literal`, so any value passes through to `TicketStore.list`, which does an exact-match filter over it.

What you see: `GET /tickets?status=anything` returns `200 []` instead of a 422. A typo like `?status=opne` returns an empty list that is indistinguishable from "no tickets of that status", hiding the mistake from scripts and callers instead of surfacing it.

Why it stays: the exact-match filter is the simple documented behavior, and the typed param was deferred. A fix would touch one line in `main.py:30`: type the param as `Optional[Literal["open", "in_progress", "resolved", "closed", "escalated"]]`.

### 6. No thread safety

Every handler in `main.py` is a sync `def`, so FastAPI runs them in a threadpool — dozens of threads against the single `self._tickets` dict in `store.py`, with no locking anywhere. `TicketStore.update` does a read-modify-write (`get` → `model_copy` → assign back, `store.py:88-97`), `escalate_overdue_critical` reads a `list()` snapshot (`store.py:111`) and writes each escalated ticket back (`store.py:123`), and `create` and `delete` mutate the same dict other threads may be reading.

What you see: under concurrent requests, changes can be lost. Two PATCHes to the same ticket race on read-modify-write, and last write wins on the whole object. Under single-user POC load it never shows.

Why it stays: the POC is effectively single-user, so the lock was never needed. A fix would touch `store.py`: wrap the mutating operations in a `threading.Lock`.

### 7. No field constraints

`title` and `description` in `CreateTicketRequest` (`models.py`) are bare `str` fields — no `min_length`, no `max_length`, no content constraints.

What you see: the API accepts `{"title": "", "description": ""}` with a 201, and there is no cap on length, so a multi-megabyte title is stored, sorted, and echoed back on every list response. The dashboard applies its own non-empty check in `submitCreate` (`static/index.html`), but that is client-side only and trivially bypassed.

Why it stays: POC inputs are well-behaved, and the models stay declaratively simple. A fix would touch `models.py` only: add `Field(min_length=1, max_length=...)` to both fields.

### 8. Shared test state

`tests/test_tickets.py` imports the module-level `store` from `main` (`tests/test_tickets.py:4`) and builds one `TestClient` at module scope (`tests/test_tickets.py:6`). Every test mutates that same store, and there are no fixtures. The escalation tests now set up their own tickets — `_create_ticket` (`tests/test_tickets.py:17`) creates one through the API, and `_breach_sla` (`tests/test_tickets.py:9`) moves its deadline into the past — so the six escalation tests no longer depend on shared deadlines. The store they touch is still shared, though: the first `POST /tickets/escalate` in a run also escalates the preconfigured backdated critical record, and that record stays `escalated` for the rest of the run. `test_list_tickets` (`tests/test_tickets.py:33`) asserts `len > 0` — true only because the startup records exist — and tickets created by one test leak into every later test's responses.

What you see: the 17-test suite (13 in `tests/test_tickets.py`, 4 in `tests/test_dashboard.py`) passes as written, in file order, but the ticket tests are order-dependent and startup-state-dependent. Run in a different order, or against a fresh store without the startup records, and assertions break — the failures would point at test isolation, not product code.

Why it stays: the module-level store keeps the suite minimal and makes the startup-record behavior observable without any fixture machinery. A fix would touch `tests/test_tickets.py` plus a `conftest.py`: build a fresh app and store per test.

---

For maintenance work that goes beyond these gaps, see [Cleanup opportunities](cleanup-opportunities). The store internals these gaps live in are documented in [In-memory ticket store](systems--in-memory-store), the affected endpoints in [REST endpoints](api--rest-endpoints), and how the test suite is organized in [Testing](how-to-contribute--testing).
