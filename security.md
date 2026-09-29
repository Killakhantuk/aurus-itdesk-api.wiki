# Security

This is an internal enterprise proof-of-concept service and its security posture reflects that stage: everything below describes what is actually in the code, not what a production deployment would need. The honest summary is that the API is wide open by design, the dashboard is careful about XSS, and the interesting risks are documented implementation considerations rather than surprises.

## Authentication and authorization

There is none. Every handler in `main.py` is a plain function with no dependencies — no API keys, no auth middleware, no user concept anywhere in the codebase. Anyone who can reach the server can read every ticket, change any status, priority, or assignee, delete any ticket through `DELETE /tickets/{id}`, and trigger the queue-wide escalation scan through `POST /tickets/escalate`. There is no rate limiting either.

For a local, internal POC this is acceptable. Exposed to a network, every endpoint becomes a public read/write/delete interface over the full dataset. If this service ever fronts real users, authentication is the first thing to add, before any of the considerations below matter.

## Input validation

Validation lives in the Pydantic request models in `models.py`. The `Literal` constraints on `status` and `priority` reject values outside the allowed sets with a 422 before any store code runs, and missing required fields in a create body are also rejected. This is the main enforced boundary.

Two known holes:

- **No length or content constraints** (implementation consideration #7): `title` and `description` in `CreateTicketRequest` are bare `str` fields — no `min_length`, no `max_length`. The API accepts empty strings and multi-megabyte titles, storing and echoing them back. The dashboard applies its own non-empty check in `submitCreate` (`static/index.html`), but that is client-side only; `curl` bypasses it.
- **Unvalidated `status` query param** (implementation consideration #5): `def list_tickets(status: Optional[str] = None)` at `main.py:30` is a plain string, so `GET /tickets?status=anything` returns `200 []` instead of a 422.

## XSS in the dashboard

The dashboard builds HTML by string concatenation, so escaping discipline is the entire XSS story — and the discipline holds. Every dynamic value interpolated into markup goes through `esc()` in `static/index.html`, which escapes `&`, `<`, `>`, `"`, and `'`. Row rendering (`rowHtml`), the detail panel (`detailBodyHtml`), toasts, banners, filter chips, and `<option>` lists all pass API data through `esc()` before insertion. Ticket IDs interpolated into `data-id` attributes are escaped, and the corresponding `querySelector` lookups use `CSS.escape`. The only `innerHTML` writes that skip `esc()` contain hardcoded spinner and SVG markup defined in the script itself, never API data.

Second layer: `test_dashboard_has_no_external_assets` in `tests/test_dashboard.py` fails the build if a remote `src`/`href`, a protocol-relative URL, an `@import`, or a `cdn.` reference appears in the dashboard. That closes the "inject a CDN script as a dependency" route. The one external image, `/static/aurus-logo-small.png`, is served from the same origin by the `/static` mount in `main.py`.

## CORS and same-origin

`main.py` registers no `CORSMiddleware`, so the API sends no CORS headers. Browsers therefore refuse cross-origin JavaScript access to API responses, and the dashboard never needs it — it is served from the same origin (`GET /` plus the `/static` mount) and calls relative paths.

Note what this does and does not buy: it blocks another site's scripts from *reading* ticket data in a browser, but with no authentication there are no credentials to forge either, so classic CSRF concerns collapse into "the API is already fully open to direct requests."

## Logging and PII

There are no log statements anywhere in the app — no `logging` module, no `print` calls in `main.py`, `store.py`, or `models.py`. That means there is no log-based PII leak surface today, and also no audit trail: nothing records who changed what, and there is no "who" to record since there are no users.

Two things to keep in mind if logging is ever added:

- The PII is real. `assignee` fields hold email addresses (`eng-support@aurus.com` and similar in the startup records) and are returned unredacted by every list and get response. `AGENTS.md` forbids logging them: never log user emails or employee IDs.
- The gap between "no logs" and "logs" is where PII leaks usually enter. The rule from `AGENTS.md` applies from the first log line.

## Thread safety

Implementation consideration #6, and it is a data-integrity risk rather than a confidentiality one (all data is already world-readable). Every handler is `def`, not `async def`, so FastAPI runs them in a threadpool — dozens of threads against the single shared dict inside `TicketStore` in `store.py`, with no locking. `update` does a read-modify-write (`get` → `model_copy` → assign back), so two concurrent `PATCH` requests to the same ticket can silently drop one change, and concurrent creates can collide on the truncated ID. Under light POC load this never shows; under concurrent writes it can lose data.

## CI trust boundaries

Both workflows, `.github/workflows/droid.yml` and `.github/workflows/droid-review.yml`, hand significant permissions to a third-party action:

- **Permissions.** `droid-review.yml` grants `contents: write`, `pull-requests: write`, `issues: write`, `actions: read`, and `id-token: write`. `droid.yml` grants the same set except `contents` is read instead of write. The `id-token: write` grant is the broadest: it lets the job mint OIDC tokens. Treat these as deliberate grants to the Droid agent, and think twice before widening them.
- **The secret.** Both workflows pass `secrets.FACTORY_API_KEY` to `Factory-AI/droid-action`. The action's code runs with those tokens, so it is a supply-chain trust point like any marketplace action. Fork PRs opened as `pull_request` events do not receive secrets, which limits that path; the mention triggers in `droid.yml` (`issue_comment` and friends) run in the base-repo context and do see the secret, so anyone who can comment can summon an agent with write-scoped tokens. That appears to be the accepted tradeoff for a mention-driven agent.
- **Pinning.** Both workflows reference `Factory-AI/droid-action@main` — a moving branch, not a tag or commit SHA. Every run picks up whatever the action's `main` branch contains at that moment. A tag or SHA pin would make runs reproducible and narrow the supply-chain window; this setup appears to trade that for always-current behavior.

## Summary

| Surface | Status | Where |
| --- | --- | --- |
| Authentication / authorization | Open by design — none exists | `main.py` |
| Request body validation (status, priority) | Mitigated — `Literal` types return 422 | `models.py` |
| Field length / content constraints | Documented gap #7 | `models.py` |
| `status` query param validation | Documented gap #5 | `main.py:30` |
| XSS in the dashboard | Mitigated — `esc()` everywhere plus the no-external-assets test | `static/index.html`, `tests/test_dashboard.py` |
| Cross-origin access | Same-origin only — no CORS configuration | `main.py` |
| Log-based PII leaks | No logs exist; PII rule binds any future logs | `AGENTS.md` |
| Concurrent write integrity | Documented gap #6 | `store.py` |
| CI supply chain | Documented tradeoff — `@main` pin, broad permissions, org secret | `.github/workflows/droid.yml`, `.github/workflows/droid-review.yml` |

For the full endpoint inventory, see [REST endpoints](api--rest-endpoints). The eight deliberate implementation considerations are annotated in [Known gaps](background--known-gaps), and the enforced conventions behind the mitigations are in [Patterns and conventions](how-to-contribute--patterns-and-conventions).
