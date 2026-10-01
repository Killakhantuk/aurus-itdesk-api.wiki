# Cleanup opportunities

The repository is intentionally self-contained, but a few areas would benefit from cleanup. These are maintenance opportunities alongside the current implementation considerations tracked in [Known gaps](background--known-gaps).

## Complexity hotspot

`static/index.html` is 1,514 lines and about 62 KB. It contains the dashboard HTML, all CSS, and all JavaScript in one file, making it larger than every other file in the repository combined.

Splitting the dashboard is possible only into inline blocks or with a build step that preserves self-containment. The single-file choice is deliberate: `tests/test_dashboard.py` checks that the served page has no external assets. Any cleanup here should preserve that constraint.

## Dependency freshness

`requirements.txt` lists `fastapi`, `uvicorn[standard]`, `pydantic`, `httpx`, and `pytest` without version constraints. There is no lockfile, so fresh installs resolve to the latest releases. In the recently observed environment, that meant Python 3.14 ran the full test suite.

The GitHub Actions workflow uses `actions/checkout@v5` and `Factory-AI/droid-action@main`. The latter is a branch pin rather than a tag. The [dependency reference](reference--dependencies) records the direct and CI dependencies.

## Deprecation debt

`store.py` calls `datetime.utcnow()` in ticket creation and update paths. A full test run currently reports 17 warnings: 16 `datetime.utcnow()` `DeprecationWarning`s originating from `store.py` (4 from the startup creates at import time, 10 from ticket creates across the ticket tests, and 2 from the update path in `test_update_ticket_status` and `test_escalate_skips_tickets_not_open`), plus Starlette's deprecation notice about the `httpx`-backed `TestClient`. This is already recorded as an implementation consideration; see [Known gaps](background--known-gaps) rather than duplicating that issue here.

## Test isolation

The tests use a shared module-level store, so startup records and earlier tests can affect later tests. The escalation cases now create their own tickets through `_create_ticket` and backdate them through `_breach_sla`, but the shared store still makes this especially visible: the first call to `store.escalate_overdue_critical` also escalates the preconfigured backdated critical ticket, so that `escalated` record persists for the rest of the run. A cleanup would give each test a fresh store fixture while keeping the integration coverage; see [Known gaps](background--known-gaps) for the tracked issue.

## Tooling gaps

There is no configured linter, formatter, or type checker. The contributor tooling page describes the commands that exist today and is the natural place to add those checks if the project adopts them: [Tooling](how-to-contribute--tooling).

## Issue-marker scan

A repository search for `TODO`, `FIXME`, and `HACK` found zero matches. The [Known gaps](background--known-gaps) page is the project's current replacement for inline issue markers.

For the full correctness ledger, see [Known gaps](background--known-gaps). For repository size and composition, see [By the numbers](by-the-numbers).
