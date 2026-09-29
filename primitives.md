# Primitives

Active contributors: Killakhantuk

Most of this codebase is plumbing around one object. A ticket is the unit of work the service tracks: it carries a title, a description, a priority that decides an SLA deadline, a status that records where it is in the queue, and an optional assignee. It is the only domain object in the repo.

The same shape appears in all three layers, which is why it is a primitive rather than a feature. `models.py` defines it as a Pydantic model, `store.py` stores and rewrites it, `main.py` returns it, and `static/index.html` renders it as a table row.

Read [Ticket](primitives--ticket) for the field list, the priority-to-SLA mapping, the status lifecycle, and the two semantics that surprise people: timestamps are naive, and an assignee can be set but never cleared.

Related: [In-memory ticket store](systems--in-memory-store) for the class that owns them, [Ticket management](features--ticket-management) for the CRUD flow.
