# Aurus IT Helpdesk API

Aurus IT Helpdesk API is a FastAPI service for managing IT support tickets. Every ticket gets an SLA deadline computed from its priority, and critical tickets that breach SLA while unassigned are escalated automatically. The same process also serves a single-page service desk dashboard, written in vanilla JavaScript, at the root path.

The repo is small on purpose: one service, five source files, no database, no build step. All state lives in a Python dict inside `store.py`, seeded with four demo tickets on every startup.

## What the service does

- **Ticket CRUD**: create, list with status filter, get, partial update, and delete, exposed over six REST routes in `main.py`.
- **Priority-based SLA deadlines**: low 72h, medium 24h, high 8h, critical 4h, computed at creation time in `store.py`.
- **Auto-escalation**: `POST /tickets/escalate` flips any critical, open, unassigned ticket whose deadline has passed to `escalated` status.
- **Service desk dashboard**: queue table, SLA metric tiles, status filters, client-side search, a ticket detail panel, and a create-ticket modal, all in `static/index.html`.

## What it is not

- **Not persistent.** Data is an in-process dict. A restart wipes everything and reseeds the demo tickets. There is no database dependency, and `AGENTS.md` explicitly forbids adding one.
- **Not authenticated.** Anyone who can reach the service can read and modify every ticket. That is acceptable for a local demo, not for production. See [Security](security).
- **Not hardened.** `AGENTS.md` documents eight known correctness gaps (ID collision risk, unvalidated filter param, no thread safety, and others) that are deliberately left unfixed. The full list is in [Known gaps](background--known-gaps).

## Quick links

| Page | What it covers |
| --- | --- |
| [Architecture](overview--architecture) | The three layers, request lifecycle, SLA engine, dashboard wiring |
| [Getting started](overview--getting-started) | Install, run, test, and first API calls |
| [Glossary](overview--glossary) | Domain vocabulary: priorities, statuses, SLA, escalation criteria |
| [Ticket management](features--ticket-management) | The create-to-close workflow end to end |
| [SLA and escalation](features--sla-escalation) | How deadlines are set and breaches are escalated |
| [Service desk dashboard](features--service-desk-dashboard) | The bundled web UI and how it talks to the API |
| [REST endpoints](api--rest-endpoints) | Request/response reference for all six routes |
| [By the numbers](by-the-numbers) | Size, activity, and churn statistics |

## Repository layout

| File | Role |
| --- | --- |
| `main.py` | FastAPI app and all route handlers; HTTP concerns only |
| `models.py` | Pydantic contracts: `Ticket`, `CreateTicketRequest`, `UpdateTicketRequest` |
| `store.py` | `TicketStore`: in-memory data layer, IDs, SLA math, seed data, escalation |
| `static/index.html` | The entire dashboard: HTML, CSS, and JavaScript in one file |
| `tests/test_tickets.py` | API integration tests, one per endpoint plus filter and escalation cases |
| `tests/test_dashboard.py` | Guards that the dashboard is served and stays self-contained |
| `.github/workflows/droid.yml` | Runs Droid when mentioned with `@droid` in issues and pull requests |
| `.github/workflows/droid-review.yml` | Automatic Droid review and security review on pull requests |
| `AGENTS.md` | Coding conventions, binding rules, and the list of known gaps |

## Current state

All 14 tests pass in about a quarter of a second. The project has one contributor and a two-day history (28-29 September 2026), covering the initial scaffold, conventions, CI automation, the SLA auto-escalation feature, and the dashboard. See [Lore](lore) for the timeline.
