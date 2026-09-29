# Systems

Active contributors: Killakhantuk

The HTTP layer is not the whole system. Behind the routes in `main.py` sits one internal component that owns the state of the service: `TicketStore` in `store.py`.

It is a single class holding a `dict[str, Ticket]`. It hands out IDs, computes SLA deadlines, filters and sorts listings, initializes four preconfigured operational records on startup, applies partial updates, runs the SLA escalation scan, and deletes tickets. Every route handler is a thin translation of one store call into an HTTP response, so almost any question about behavior lands in that file.

Two things are worth knowing before reading the detail page. First, the store is the only holder of shared mutable state in the process; there is no external database or cache and no second copy of the ticket data anywhere in the v1 POC, with database persistence planned for v2. Second, restarting the process discards everything and runs startup initialization again.

Read [In-memory ticket store](systems--in-memory-store) for the class internals, its known thread-safety gap, and the places to touch when changing it.

Related: [Architecture](overview--architecture) for how the layers connect, [Ticket](primitives--ticket) for the domain object the store holds.
