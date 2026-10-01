# REST endpoints

This page is the complete HTTP reference for the six ticket endpoints. The
API accepts and returns JSON except for the no-content response from delete.
Routes are implemented in `main.py`, request and response contracts are in
`models.py`, and ticket data and SLA logic live in `store.py`.
The [ticket primitive](primitives--ticket) and
[data model reference](reference--data-models) provide the parallel
field-level model descriptions. See [Ticket management](features--ticket-management)
for the end-to-end workflow and the SLA deadline policy, and
[SLA auto-escalation](features--sla-escalation) for the eligibility rules
behind the escalation route.

## Common response shape

Successful ticket responses use the `Ticket` object:

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Generated eight-character ticket identifier |
| `title` | `string` | Ticket title |
| `description` | `string` | Ticket description |
| `status` | `"open" \| "in_progress" \| "resolved" \| "closed" \| "escalated"` | Current workflow status |
| `priority` | `"low" \| "medium" \| "high" \| "critical"` | SLA priority |
| `assignee` | `string \| null` | Assigned person, when one exists |
| `created_at` | `datetime` | Creation time |
| `updated_at` | `datetime` | Most recent update time |
| `sla_deadline` | `datetime \| null` | Deadline calculated from priority |

All response datetimes are serialized as ISO 8601 strings. **Datetime note:**
`created_at` and `updated_at` produced by creation or update are naive UTC
values. The aware values in a fresh store are the preconfigured critical
record's `sla_deadline`, which startup initialization backdates with
`datetime.now(timezone.utc)`, and the `updated_at` written by an escalation
scan, which also uses `datetime.now(timezone.utc)`. This is the current
datetime caveat documented as implementation consideration #4 in
[Known gaps](background--known-gaps).

## Create a ticket

`POST /tickets`

Creates a ticket with status `open`, generates its ID, and calculates its SLA
deadline from priority.

### Request

JSON body:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `title` | `string` | Required | No minimum or maximum length |
| `description` | `string` | Required | No minimum or maximum length |
| `priority` | `"low" \| "medium" \| "high" \| "critical"` | Optional; default `"medium"` | Must be one of the four literal values |
| `assignee` | `string \| null` | Optional; default `null` | No length constraint |

Example request:

```json
{
  "title": "Replace failed laptop",
  "description": "Laptop LT-1042 will not boot.",
  "priority": "high",
  "assignee": "alex.chen"
}
```

### Response

Returns one `Ticket` object. The SLA windows are 72 hours for `low`, 24 hours
for `medium`, 8 hours for `high`, and 4 hours for `critical`.

Example response (`201 Created`):

```json
{
  "id": "a1b2c3d4",
  "title": "Replace failed laptop",
  "description": "Laptop LT-1042 will not boot.",
  "status": "open",
  "priority": "high",
  "assignee": "alex.chen",
  "created_at": "2026-01-15T09:30:00",
  "updated_at": "2026-01-15T09:30:00",
  "sla_deadline": "2026-01-15T17:30:00"
}
```

### Status codes

| Status | Meaning |
| --- | --- |
| `201` | Ticket created |
| `422` | Request body is missing a required field or contains an invalid value |

## List tickets

`GET /tickets`

Returns tickets sorted newest-first by `created_at`.

### Request

Query parameters:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `status` | `string` | Optional; default omitted | Exact-match filter on the ticket status; the value is not validated |

Without `status`, the response includes every ticket. With `status`, only
tickets whose status exactly matches the supplied string are returned.

Example request:

```text
GET /tickets?status=open
```

### Response

Returns an array of `Ticket` objects.

Example response (`200 OK`):

```json
[
  {
    "id": "a1b2c3d4",
    "title": "Replace failed laptop",
    "description": "Laptop LT-1042 will not boot.",
    "status": "open",
    "priority": "high",
    "assignee": "alex.chen",
    "created_at": "2026-01-15T09:30:00",
    "updated_at": "2026-01-15T09:30:00",
    "sla_deadline": "2026-01-15T17:30:00"
  }
]
```

### Status codes

| Status | Meaning |
| --- | --- |
| `200` | Ticket list returned, including an empty list |

## Escalate overdue tickets

`POST /tickets/escalate`

Runs the queue-wide SLA escalation scan. The handler calls
`TicketStore.escalate_overdue_critical()` in `store.py`. It takes no request
body and no path or query parameters. A ticket is escalated when it satisfies
every eligibility condition: `priority` is `critical`, `status` is `open`,
`assignee` is `null` or blank, `sla_deadline` is set, and the deadline is in
the past. The scan reads the deadline as UTC when it is naive, through the
module-level `_as_aware_utc` helper in `store.py`, so the comparison holds
across the mixed naive and aware values in the store. Each qualifying ticket
is rewritten with `status` set to `escalated` and `updated_at` set to the scan
time; its `priority`, `assignee`, `created_at`, and `sla_deadline` are
unchanged.

### Request

No body. Example request:

```text
POST /tickets/escalate
```

### Response

Returns an array of the tickets the scan escalated, newest-first by
`created_at`. Tickets that were skipped are not included, so an empty array
means nothing was eligible. The response uses the same `Ticket` object shape
as the other ticket routes.

Example response (`200 OK`) after one ticket is escalated:

```json
[
  {
    "id": "a1b2c3d4",
    "title": "Critical: Authentication service down — all users locked out",
    "description": "SSO provider returning 503. No engineers can access internal tools.",
    "status": "escalated",
    "priority": "critical",
    "assignee": null,
    "created_at": "2026-01-15T05:30:00",
    "updated_at": "2026-01-15T07:30:00+00:00",
    "sla_deadline": "2026-01-15T03:30:00+00:00"
  }
]
```

Example response (`200 OK`) when nothing qualifies:

```json
[]
```

### Status codes

| Status | Meaning |
| --- | --- |
| `200` | Scan completed; the array is the set of escalated tickets (possibly empty) |

The endpoint returns `200` even when it changes nothing; an empty result is a
successful "queue within threshold" outcome rather than an error. The
eligibility rules and the store implementation are described in
[SLA auto-escalation](features--sla-escalation).

## Get a ticket

`GET /tickets/{ticket_id}`

### Request

Path parameters:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `ticket_id` | `string` | Required | Must identify a ticket in the in-memory store |

Example request:

```text
GET /tickets/a1b2c3d4
```

### Response

Returns one `Ticket` object.

Example response (`200 OK`):

```json
{
  "id": "a1b2c3d4",
  "title": "Replace failed laptop",
  "description": "Laptop LT-1042 will not boot.",
  "status": "open",
  "priority": "high",
  "assignee": "alex.chen",
  "created_at": "2026-01-15T09:30:00",
  "updated_at": "2026-01-15T09:30:00",
  "sla_deadline": "2026-01-15T17:30:00"
}
```

If the ID is not found, the response body follows the API's RFC 7807-style
error shape:

```json
{
  "detail": {
    "type": "about:blank",
    "title": "Ticket not found",
    "status": 404
  }
}
```

### Status codes

| Status | Meaning |
| --- | --- |
| `200` | Ticket returned |
| `404` | No ticket has the requested ID |

## Update a ticket

`PATCH /tickets/{ticket_id}`

Partially updates a ticket. The store uses `model_copy` to create the updated
model.

### Request

Path parameter:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `ticket_id` | `string` | Required | Must identify a ticket in the in-memory store |

JSON body:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `status` | `"open" \| "in_progress" \| "resolved" \| "closed" \| "escalated" \| null` | Optional; default `null` | If non-null, must be a listed status |
| `assignee` | `string \| null` | Optional; default `null` | If non-null, replaces the assignee; no length constraint |
| `priority` | `"low" \| "medium" \| "high" \| "critical" \| null` | Optional; default `null` | If non-null, must be a listed priority |

`None` means “leave unchanged.” This applies both when a field is omitted and
when it is explicitly sent as `null`. Consequently, this request cannot clear
an existing assignee.

Example request that changes only the status:

```json
{
  "status": "in_progress",
  "assignee": null,
  "priority": null
}
```

### Response

Returns the updated `Ticket` object.

Example response (`200 OK`):

```json
{
  "id": "a1b2c3d4",
  "title": "Replace failed laptop",
  "description": "Laptop LT-1042 will not boot.",
  "status": "in_progress",
  "priority": "high",
  "assignee": "alex.chen",
  "created_at": "2026-01-15T09:30:00",
  "updated_at": "2026-01-15T10:05:00",
  "sla_deadline": "2026-01-15T17:30:00"
}
```

Changing `priority` does not recalculate `sla_deadline`; the existing deadline
remains in the returned object. This is a current implementation consideration, not a way to extend or
shorten an active SLA.

If the ID is not found, the response is:

```json
{
  "detail": {
    "type": "about:blank",
    "title": "Ticket not found",
    "status": 404
  }
}
```

### Status codes

| Status | Meaning |
| --- | --- |
| `200` | Ticket updated |
| `404` | No ticket has the requested ID |
| `422` | Request body contains an invalid literal value |

## Delete a ticket

`DELETE /tickets/{ticket_id}`

### Request

Path parameters:

| Field | Type | Required/default | Constraints |
| --- | --- | --- | --- |
| `ticket_id` | `string` | Required | Must identify a ticket in the in-memory store |

The request has no JSON body.

Example request:

```text
DELETE /tickets/a1b2c3d4
```

### Response

On success, the response has no body:

```text
HTTP/1.1 204 No Content
```

If the ID is not found, the response body is:

```json
{
  "detail": {
    "type": "about:blank",
    "title": "Ticket not found",
    "status": 404
  }
}
```

### Status codes

| Status | Meaning |
| --- | --- |
| `204` | Ticket deleted; no response body |
| `404` | No ticket has the requested ID |

## Validation behavior

FastAPI and Pydantic validate request bodies. Missing required fields and
invalid `Literal` values produce `422 Unprocessable Entity` with FastAPI's
standard array of errors containing `loc`, `msg`, and `type`; these errors do
not use the RFC 7807 ticket-not-found shape. The `status` query parameter is a
plain, unvalidated string: an unknown value returns `200 OK` with `[]` rather
than `422`.
