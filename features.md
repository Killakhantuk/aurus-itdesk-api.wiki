# Features

Active contributors: Killakhantuk

The service exposes three user-visible capabilities. Two are API-only; the third is a bundled web page that drives the same API.

| Feature | What it does | Entry point |
| --- | --- | --- |
| [Ticket management](features--ticket-management) | Create, list, filter, fetch, partially update, and delete IT support tickets | `POST/GET/PATCH/DELETE /tickets` |
| [SLA and escalation](features--sla-escalation) | Stamp each ticket with a priority-based deadline, then escalate overdue unowned critical tickets | `POST /tickets/escalate` |
| [Service desk dashboard](features--service-desk-dashboard) | A single-page UI served at `/` that lists, creates, edits, and escalates tickets | `GET /` |

Ticket management is the base layer: every other capability reads or writes the same `Ticket` records held by `TicketStore` in `store.py`. SLA and escalation adds time logic on top of those records. The dashboard is a client of the first two — it calls the same REST endpoints through `fetch()` rather than through any private interface.

State lives only in memory. Restarting the process drops all tickets and re-seeds the four demo records, one of which is deliberately overdue so escalation can be demonstrated immediately.

For the request and response shapes behind each capability, see [REST endpoints](api--rest-endpoints). For the domain object itself, see [Ticket](primitives--ticket).
