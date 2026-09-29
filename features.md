# Features

Active contributors: Killakhantuk

The service exposes three user-visible capabilities. One is the API surface for ticket operations; one acts on the SLA deadlines those tickets carry; the third is a bundled web page that drives the same API.

| Feature | What it does | Entry point |
| --- | --- | --- |
| [Ticket management](features--ticket-management) | Create, list, filter, fetch, partially update, and delete IT support tickets, each stamped at creation with a priority-based SLA deadline | `POST/GET/PATCH/DELETE /tickets` |
| [SLA auto-escalation](features--sla-escalation) | Scan the queue and move every critical, unowned, past-deadline ticket to the `escalated` status in one pass | `POST /tickets/escalate` |
| [Service desk dashboard](features--service-desk-dashboard) | A single-page UI served at `/` that lists, creates, edits, and deletes tickets, tracks SLA health, and triggers escalation | `GET /` |

Ticket management is the base layer: the other two capabilities read or write the same `Ticket` records held by `TicketStore` in `store.py`. Each ticket carries an SLA deadline computed once at creation from its priority — low 72 hours, medium 24, high 8, critical 4. SLA auto-escalation reads those deadlines and is the one automatic status transition in the service: critical, unassigned tickets whose deadline has passed become `escalated`. The dashboard is a client of the API — it calls the same REST endpoints through `fetch()`, including the escalation endpoint, rather than through any private interface.

State lives only in memory for the v1 POC. Restarting the process drops all tickets and runs startup initialization again, recreating the preconfigured operational records, one of which is backdated two hours past its deadline so the queue opens with a visible overdue record that is immediately escalation-eligible. Database persistence is planned for v2.

For the request and response shapes behind each capability, see [REST endpoints](api--rest-endpoints). For the domain object itself, see [Ticket](primitives--ticket).
