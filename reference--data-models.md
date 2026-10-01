# Data models

`models.py` defines the three Pydantic v2 contracts used by the API. This page describes the wire shape. The domain concept and lifecycle are covered in [Ticket](primitives--ticket).

## Literal values

`status` accepts only:

- `open`
- `in_progress`
- `resolved`
- `closed`
- `escalated`

`priority` accepts only:

- `low`
- `medium`
- `high`
- `critical`

Invalid values are rejected by Pydantic request validation.

## Ticket

`Ticket` is the response resource returned by ticket operations.

| Field | Type | Required in the response | Set or changed by |
| --- | --- | --- | --- |
| `id` | `str` | Yes | `store.py` generates it when `create` runs, including for the startup records. |
| `title` | `str` | Yes | `CreateTicketRequest` and `store.py` on creation. It is not changed by `PATCH`. |
| `description` | `str` | Yes | `CreateTicketRequest` and `store.py` on creation. It is not changed by `PATCH`. |
| `status` | `Literal["open", "in_progress", "resolved", "closed", "escalated"]` | Yes | Creation sets `open`; the escalation scan sets `escalated` for eligible tickets; `PATCH` can set any of the five values, including `escalated`. |
| `priority` | `Literal["low", "medium", "high", "critical"]` | Yes | Creation uses the request value; `PATCH` can change it. |
| `assignee` | `Optional[str]` | No; defaults to `null` | Creation copies the optional request value; `PATCH` changes it only when the request value is not `None`. |
| `created_at` | `datetime` | Yes | Set on creation and retained for the ticket’s lifetime. |
| `updated_at` | `datetime` | Yes | Set on creation, refreshed by `PATCH`, and refreshed again when the escalation scan escalates the ticket. |
| `sla_deadline` | `Optional[datetime]` | No; defaults to `null` | Creation computes it from priority; startup initialization can override it for preconfigured records. Later updates and escalations retain the existing value. |

No `Ticket` field has a length constraint. In particular, `title` and `description` are plain strings; see [Known gaps](background--known-gaps) for implementation consideration 7.

## CreateTicketRequest

`CreateTicketRequest` is the body for `POST /tickets`.

| Field | Type | Required in the request | Default and behavior |
| --- | --- | --- | --- |
| `title` | `str` | Yes | Copied to the new ticket. |
| `description` | `str` | Yes | Copied to the new ticket. |
| `priority` | `Literal["low", "medium", "high", "critical"]` | No | Defaults to `medium`; controls the initial SLA deadline. |
| `assignee` | `Optional[str]` | No | Defaults to `None`, producing an unassigned ticket. |

The request does not accept `id`, `status`, timestamps, or `sla_deadline`; the store supplies those fields.

## UpdateTicketRequest

`UpdateTicketRequest` is the body for `PATCH /tickets/{ticket_id}`. All three fields are optional. A field with value `None` means “leave unchanged,” so an omitted field and an explicit JSON `null` have the same effect.

| Field | Type | Required in the request | Default and behavior |
| --- | --- | --- | --- |
| `status` | `Optional[Literal["open", "in_progress", "resolved", "closed", "escalated"]]` | No | Defaults to `None`; retains the current status when absent or null. |
| `assignee` | `Optional[str]` | No | Defaults to `None`; retains the current assignee when absent or null. |
| `priority` | `Optional[Literal["low", "medium", "high", "critical"]]` | No | Defaults to `None`; retains the current priority when absent or null. |

This PATCH convention means the current contract cannot clear an assignee with `null`.

## Serialization and OpenAPI

Pydantic serializes `datetime` values as ISO 8601 strings. Normal creation and update paths still use naive UTC datetimes from `datetime.utcnow()` for `created_at` and `updated_at` (`store.py:63` and `store.py:95`). The timezone-aware values are the preconfigured critical record's `sla_deadline`, which startup initialization backdates with `datetime.now(timezone.utc)`, and the `updated_at` stamped by the `escalate_overdue_critical` scan, which uses `datetime.now(timezone.utc)` as well. Before comparing, that scan normalizes each stored deadline through the module-level `_as_aware_utc` helper, which treats a naive value as UTC. The mixed representation is documented as implementation consideration 4 in [Known gaps](background--known-gaps).

The ticket-returning routes declare `response_model=Ticket` or `response_model=list[Ticket]`, so FastAPI generates their response schemas in the OpenAPI document at `/docs`. The dashboard root returns HTML and the delete route returns `204 No Content`, so those two routes do not return a `Ticket` model.

## Example

```json
{
  "id": "a1b2c3d4",
  "title": "VPN access not working for new hire",
  "description": "New employee cannot connect to corporate VPN after onboarding.",
  "status": "open",
  "priority": "high",
  "assignee": "eng-support@aurus.com",
  "created_at": "2026-09-29T08:15:00",
  "updated_at": "2026-09-29T08:15:00",
  "sla_deadline": "2026-09-29T16:15:00"
}
```
