# Service desk dashboard

Active contributors: Killakhantuk

The service desk dashboard is the operator UI bundled with the helpdesk API: one HTML page that shows the ticket queue, tracks SLA health, and drives the ticket endpoints through `fetch()`. It is served at `GET /` by `main.py` and needs no framework, no build step, and no network beyond the API itself. Every interaction — creating, filtering, assigning, changing status, deleting, and triggering SLA escalation — goes through the same REST routes documented in [REST endpoints](api--rest-endpoints).

## One file, no build step

`static/index.html` is 1,514 lines, the largest file in the repo. It holds a `<style>` block of CSS, the page markup, and one inline `<script>` wrapped in an IIFE with `"use strict"`. There are no external assets. `tests/test_dashboard.py` enforces that: the page fails the suite if it contains `src="http`, `href="http`, `src="//"`, `@import`, or `cdn.`. Icons are inline `<svg>` elements, select arrows are `data:image/svg+xml` URIs, and the only other file the page loads is the logo `/static/aurus-logo-small.png`, served by the `app.mount("/static", ...)` call in `main.py`. How to run it is in [Getting started](overview--getting-started); how it sits on top of the three Python layers is in [Architecture](overview--architecture).

## Layout tour

### Header

A dark bar with the Aurus logo, brand text, a static "Live" environment chip, and a clock (`#clock`) that `tickClock` updates every second with local time. The logo `<img id="escalateBtn">` is a working control: clicking it calls `runEscalation`, which posts to `POST /tickets/escalate` and reports the outcome in a banner and toast (see [Escalation control](#escalation-control)). The page head below the header carries the remaining header controls: a Refresh button (calls `load()`) and a New Ticket button (opens the create modal).

### Metric tiles

Four tiles with colored left accent bars, filled by `renderStats`: Total (footer: "N critical · M in progress"), Open (footer: "N tickets awaiting triage"), Past SLA (footer: "N eligible for escalation", counted with `isEscalationCandidate`), and Escalated (footer: "N tickets breached SLA", counting tickets whose status is `escalated`). Values render as "—" until the first load completes. Tiles and chip counts always describe the full queue, never the filtered view.

### Filter chips and search

`renderChips` builds an "All" chip plus one per status in `STATUSES`, each with a live count, the active one marked `aria-pressed="true"`. Clicking a chip sets `state.filter` and re-renders. Filtering is entirely client-side in `visibleTickets` — the page never uses the `?status=` query param; it fetched the whole list once. The search box matches substrings case-insensitively against title, description, ID, and assignee, and its `input` event re-renders only the table.

### Queue table

Eight columns: ID, Ticket (title plus a clipped description), Priority badge, Status pill, Assignee select, SLA, Updated (with "created" beneath), and Actions. Each row carries `data-priority`, which colors a 3px left border using the `--p-*-bar` CSS variables. `queueMeta` reports "Showing X of Y". Empty states distinguish an empty queue from a filtered-out one. The table keeps a 940px minimum width and scrolls horizontally inside `.table-scroll`.

Each row has three inline controls: a status select built from `STATUSES` (including "Escalated", which a user can set manually here in addition to the automatic escalation triggered from the logo), an assignee select built from the fixed `ASSIGNEE_OPTIONS` list (Unassigned plus five `@aurus.com` addresses; an unrecognized current assignee is prepended so the select always reflects the ticket's real value), and a delete button with a trash icon that calls `deleteTicket`. All three are disabled while that row's request is in flight. Clicking a row opens the detail panel; clicks on selects, buttons, inputs, labels, and links are exempt via a `closest()` check in the delegated listener.

One caveat: "Unassigned" sends `assignee: null`, which PATCH treats as "leave unchanged", so the select snaps back on the next render — see [Ticket management](features--ticket-management).

### Ticket detail panel

A 480px panel slides in from the right (full-width below 560px), with a dark header showing the ticket ID, a close button, a click-away backdrop, and Escape support. The body shows title, description, priority badge, status pill, SLA deadline (with "Overdue by X" or "X remaining"), assignee, created, and updated — plus its own assignee and status selects, which reuse the same `changeAssignee` and `updateStatus` handlers as the table rows.

Below that sits the activity log. It is session-scoped, held in `state.activity`, and never persisted: every ticket starts with a "Ticket created · Open" entry stamped at `created_at`, and `logActivity` appends entries for status changes, shown newest-first with a "System" tag. Reloading the page clears it.

### Create ticket modal

An overlay dialog with Title (maxlength 160) and Description as required fields. Validation is client-side (`novalidate`): empty fields get an `.invalid` outline and an inline error message. The Priority select defaults to Medium and carries a live SLA hint from `updateSlaHint` ("Critical priority · SLA target 4 hours from creation."; 72 hours renders as "3 days"). Assignee is optional free text with the hint "Assigned tickets are excluded from escalation." Submitting POSTs `/tickets`, closes the modal, shows a toast, and calls `load()`. Escape closes the modal before the panel; Cancel and clicking the backdrop also close it.

### Banners and toasts

Banners sit under the page head in an `aria-live="polite"` slot, come in success, info, and error variants, and can carry a bullet list. `runEscalation` is the only writer: a run that escalates tickets shows the success variant with the affected ticket IDs and titles as bullets, a run that finds nothing eligible shows the info variant ("Automated SLA check — all tickets within threshold"), and a failure shows the error variant. Toasts stack bottom-right, auto-remove after 6 seconds, and carry feedback for nearly every action: load failures, status and assignee changes, deletes, creates, and escalation.

## Data flow

All UI state lives in one `state` object: `tickets`, `filter`, `query`, `busyIds`, `flashedIds`, `selectedId`, `activity`, plus `loading` and `escalating` flags (`flashToken` is declared but unused); an `el` map holds the DOM lookups. `API` is an empty string, so every request path is same-origin relative.

`request()` wraps `fetch()`: it JSON-serializes bodies (sending `Content-Type` only when a body exists), uses `cache: "no-store"`, returns `null` on 204 (the DELETE route), and parses the response text before JSON so non-JSON bodies don't throw. On failure it throws an `Error` whose message comes from `errorMessage()`: a string `detail` is used as-is, an object `detail` yields `detail.title` (the RFC 7807 shape every 404 uses), and an array yields "Validation error: " plus the first `.msg` (FastAPI's 422 body).

```mermaid
graph LR
    L[load] -->|GET /tickets| R[request]
    R -->|ticket array| S[state.tickets]
    S --> V[render]
    V --> C1[renderChips]
    V --> S1[renderStats]
    V --> T[renderTable]
    V --> P[renderPanel]
    T --> W[visibleTickets applies filter and search]
```

The markup ships with a "Loading tickets…" placeholder that `renderTable` replaces on the first render. If the initial load fails and there are no tickets, `load()` paints a "Could not load tickets" state and raises an error toast; with cached tickets it just toasts.

Single-ticket writes never repaint directly: they merge the server's response into `state.tickets` with `applyTicket()` and let `render()` rebuild the views from `innerHTML` strings. Per-row busy state is the optimistic part: `busyIds` plus `setRowBusy` disable a row's controls the instant a change starts, and the next render re-enables them — from the PATCH response on success, or with the select snapped back to the server value plus a failure toast on error. `deleteTicket` is the exception, calling `load()` because the ticket leaves the list. Since the server keeps no UI state beyond the store dict, this cycle is the whole contract — see [In-memory store](systems--in-memory-store).

```mermaid
sequenceDiagram
    participant U as Operator
    participant D as Dashboard
    participant A as Helpdesk API
    U->>D: changes the status select in a row
    D->>D: busyIds and setRowBusy disable the row
    D->>A: PATCH /tickets/id with the new status
    A-->>D: updated ticket as JSON
    D->>D: applyTicket merge, logActivity, render
    D-->>U: success toast
```

Boot is four calls: `updateSlaHint()`, `tickClock()`, the two intervals (1-second clock, 30-second stats refresh), and `load()`.

## Escalation control

The Aurus logo in the header is a working escalation trigger. Its `<img>` carries `id="escalateBtn"` and a click listener wired to `runEscalation`, which posts to `POST /tickets/escalate` through `request()`. The endpoint returns the list of tickets the server just moved to `escalated`; `runEscalation` merges each returned ticket into `state.tickets`, re-renders, and flashes the affected rows.

The user-visible result:

- Success: a success banner titled "Automated SLA enforcement" with a bullet per escalated ticket (`id — title`) and a count, plus a success toast.
- Empty result: an info banner ("Automated SLA check — all tickets within threshold") and a toast, confirming the queue is within SLA compliance.
- Failure: an error banner ("Escalation failed") and an error toast carrying the server message.

For each changed ticket the routine calls `logActivity(id, "Escalated automatically by system")`, sets `state.flashedIds[id]` so the row renders `is-escalated-now flash` with a "Just escalated" tag, and clears the flash after `FLASH_MS` (9 seconds). `state.escalating` blocks re-entry for the duration of the request, and the 30-second stats refresh is skipped while it is in flight. `setBusy` is invoked on the logo as well; since an `<img>` cannot hold child nodes, the spinner-markup path is inert, but the trigger, the request, and both result paths are fully wired.

`isEscalationCandidate` mirrors the server's eligibility rule client-side — critical priority, open status, empty assignee, deadline in the past — so the "Past SLA" tile footer shows "N eligible for escalation" and the SLA cell labels overdue rows "escalation eligible" without asking the server. The "Escalated" tile counts tickets whose status is `escalated`: those the scan has moved, plus any a user set through a status select. The create modal's assignee hint — "Assigned tickets are excluded from escalation." — matches the server rule that ownership removes a ticket from the scan. The rules and endpoint are documented in [SLA auto-escalation](features--sla-escalation).

The wiring is pinned by a test: `test_dashboard_targets_the_real_endpoints` in `tests/test_dashboard.py` asserts the literal string `/tickets/escalate` appears in the page, so it is also a guard that the trigger and the server route stay aligned. The status contract is in [Ticket](primitives--ticket).

## Datetime handling

The store mixes timestamp formats: `create` and `update` stamp naive `datetime.utcnow()` values, while startup initialization backdates the preconfigured critical record's deadline with a timezone-aware `datetime.now(timezone.utc)` value. `parseDate` normalizes both — any string not ending in `Z` or a `±HH:MM` offset gets `"Z"` appended, so naive values parse as UTC and aware ones pass through. `fmtWhen` renders local date-times, `fmtDuration` renders "3d 2h", "4h 12m", or "8m" with negatives clamped to zero, and `isClosedStatus` freezes the SLA display once a ticket is resolved or closed.

Two intervals keep time honest: the 1-second clock, and a 30-second `renderStats`-only re-render (skipped while a load or the escalation request is in flight) so "2h 14m remaining" counts down without rebuilding the table.

## Conventions

- `esc()` HTML-escapes every dynamic value before it lands in an `innerHTML` string, attributes included. All rendering is string concatenation with no template layer, so any new interpolation must go through `esc()`.
- `sr-only` labels pair with the search box and every select, so screen readers announce "Status for <title>" rather than a bare dropdown.
- Colors come from CSS custom properties in `:root`: `--p-*` for the four priorities, `--s-*` for the five statuses. Badges, status pills, and the priority border bars all reference them.
- Responsive behavior: below 720px the page padding tightens and the modal's two-column grid collapses; below 560px the detail panel goes full-width; the table always scrolls horizontally.
- Escape closes the create modal first, then the detail panel; backdrop clicks close both. Buttons and selects have `:focus-visible` outlines. The modal is `role="dialog" aria-modal="true"`, chips use `aria-pressed`, the panel toggles `aria-hidden`, and the banner and toast slots are `aria-live`.

## Key source files

| File | Role |
| --- | --- |
| `static/index.html` | The entire dashboard: CSS, markup, and the application script in one self-contained file |
| `main.py` | `GET /` serves the page via `FileResponse` (`DASHBOARD_PATH`); `app.mount("/static", ...)` serves the logo image |
| `tests/test_dashboard.py` | Guards: root serves HTML, `DASHBOARD_PATH` exists, the page contains `/tickets` and `/tickets/escalate`, no external assets |

## Where to make changes

- **Add a table column**: add a `<th>` to the thead string in `renderTable` and the matching cell to `rowHtml` (and `detailBodyHtml` if the panel needs it). Nothing else — the table is rebuilt from strings on every render.
- **Add a status**: add it to the `Literal` in `models.py` first, then to `STATUSES` and `STATUS_LABELS`, then add `--s-*` variables plus a `.status--<name>` rule. Chips, both selects, and pills pick it up automatically.
- **Wire a new endpoint**: call it through `request()`, merge a single-ticket response with `applyTicket()` plus `render()`, or call `load()` after collection-wide changes. `tests/test_dashboard.py` asserts the literal strings `"/tickets"` and `"/tickets/escalate"` appear in the page, so renaming an endpoint means updating that test too.
- **Keep constants in sync**: `SLA_HOURS` is duplicated in JavaScript from `_SLA_HOURS` in `store.py`, and `STATUSES` duplicates the status `Literal` in `models.py`. If either drifts, the create modal's SLA hint and the SLA cell show the wrong targets. `ASSIGNEE_OPTIONS` exists only in the dashboard.
- **Keep the no-external-assets test green**: new CSS and JS go inline, images go in `static/` and are referenced as `/static/...`, and no CDN, `@import`, or protocol-relative URL may appear. The reasoning behind this constraint is in [Design decisions](background--design-decisions).
