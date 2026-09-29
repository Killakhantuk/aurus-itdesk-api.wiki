# Aurus IT Helpdesk API

Aurus IT Helpdesk is an internal IT service management platform for Aurus Financial Group, implemented as a FastAPI service that manages the full ticket lifecycle. Every ticket gets an SLA deadline computed from its priority. The same process also serves a single-page service desk dashboard, written in vanilla JavaScript, at the root path.

The codebase is intentionally compact: one service, six source files, no build step. All state lives in a Python dict inside `store.py`, and startup initialization creates four preconfigured operational records on every startup. Storage is in-memory for the v1 POC, and database persistence is planned for v2.

## What the service does

- **Ticket CRUD**: create, list with status filter, get, partial update, and delete, exposed over five REST routes in `main.py`.
- **SLA auto-escalation**: a sixth route, `POST /tickets/escalate`, scans the queue and moves every critical, unowned, past-deadline ticket to `escalated` in one pass.
- **Priority-based SLA deadlines**: low 72h, medium 24h, high 8h, critical 4h, computed at creation time in `store.py`.
- **Service desk dashboard**: queue table, SLA metric tiles, status filters, client-side search, a ticket detail panel, a create-ticket modal, and a logo-triggered escalation control, all in `static/index.html`.

## What it is not

- **Not persistent.** Data is an in-process dict. A restart resets the queue to the startup initialization records. Storage is in-memory for the v1 POC; database persistence is planned for v2, and contributions should not introduce a database ahead of that plan.
- **Not authenticated.** Anyone who can reach the service can read and modify every ticket. That is acceptable for the internal v1 POC, not for production. See [Security](security).
- **Not hardened.** Eight known correctness considerations (ID collision risk, unvalidated filter param, no thread safety, and others) are deliberately left unaddressed in the v1 POC. The annotated list is in [Known gaps](background--known-gaps).

## Quick links

| Page | What it covers |
| --- | --- |
| [Architecture](overview--architecture) | The three layers, request lifecycle, SLA engine, dashboard wiring |
| [Getting started](overview--getting-started) | Install, run, test, and first API calls |
| [Glossary](overview--glossary) | Domain vocabulary: priorities, statuses, SLA deadlines |
| [Ticket management](features--ticket-management) | The create-to-close workflow end to end |
| [SLA auto-escalation](features--sla-escalation) | The automatic scan that escalates overdue critical tickets |
| [Service desk dashboard](features--service-desk-dashboard) | The bundled web UI and how it talks to the API |
| [REST endpoints](api--rest-endpoints) | Request/response reference for all six routes |
| [By the numbers](by-the-numbers) | Size, activity, and churn statistics |

## Repository layout

| File | Role |
| --- | --- |
| `main.py` | FastAPI app and all route handlers; HTTP concerns only |
| `models.py` | Pydantic contracts: `Ticket`, `CreateTicketRequest`, `UpdateTicketRequest` |
| `store.py` | `TicketStore`: in-memory data layer, IDs, SLA math, startup initialization, escalation scan |
| `static/index.html` | The entire dashboard: HTML, CSS, and JavaScript in one file |
| `tests/test_tickets.py` | API integration tests, one per endpoint plus 404, filter, and escalation cases |
| `tests/test_dashboard.py` | Guards that the dashboard is served, targets the real endpoints, and stays self-contained |
| `.github/workflows/droid.yml` | Runs Droid when mentioned with `@droid` in issues and pull requests |
| `.github/workflows/droid-review.yml` | Automatic Droid review and security review on pull requests |
| `AGENTS.md` | Coding conventions, commands, project layout, and binding rules |

## Current state

All 14 tests pass in about a quarter of a second. The project has one contributor and a two-day, ten-commit history (28-29 September 2026), covering the initial implementation, conventions, CI automation, the SLA auto-escalation feature, and the dashboard. The current branch is `main`, which carries the complete feature set: the six-route ticket API, priority-based SLA deadlines, automatic escalation of overdue critical tickets, and the service desk dashboard. See [Lore](lore) for the timeline.
