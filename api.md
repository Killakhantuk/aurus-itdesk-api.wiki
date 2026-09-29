# API

The Aurus IT Helpdesk API is a six-endpoint JSON REST API for managing
support tickets. It has no authentication layer. The same process serves the
API and the dashboard. FastAPI generates the OpenAPI schema from the route
declarations and `response_model` contracts; view it at `/docs`.

For the complete request and response reference, see
[REST endpoints](api--rest-endpoints). The ticket workflow is described in
[Ticket management](features--ticket-management), and the queue-wide scan
behind the escalation route is described in
[SLA auto-escalation](features--sla-escalation).

## Endpoints

| Method | Path | Purpose | Success status |
| --- | --- | --- | --- |
| `POST` | [`/tickets`](api--rest-endpoints#create-a-ticket) | Create a ticket | `201 Created` |
| `GET` | [`/tickets`](api--rest-endpoints#list-tickets) | List tickets, optionally filtered by status | `200 OK` |
| `POST` | [`/tickets/escalate`](api--rest-endpoints#escalate-overdue-tickets) | Escalate eligible overdue tickets | `200 OK` |
| `GET` | [`/tickets/{ticket_id}`](api--rest-endpoints#get-a-ticket) | Retrieve one ticket | `200 OK` |
| `PATCH` | [`/tickets/{ticket_id}`](api--rest-endpoints#update-a-ticket) | Partially update one ticket | `200 OK` |
| `DELETE` | [`/tickets/{ticket_id}`](api--rest-endpoints#delete-a-ticket) | Delete one ticket | `204 No Content` |

Five of the routes operate on individual tickets. `POST /tickets/escalate` is
collection-wide: it takes no body, scans every ticket, and returns the subset
it moved to the `escalated` status.

## Non-schema routes

`GET /` serves the dashboard's `static/index.html` and is excluded from the
OpenAPI schema. The `/static` mount serves dashboard assets. These routes are
not part of the ticket API.
