# Dependencies

The service has five direct Python dependencies in `requirements.txt`.

| Package | Why it is there | Where it is used |
| --- | --- | --- |
| `fastapi` | Web framework, routing, response models, and the test client entry point. | `main.py` defines the app and routes; tests import `fastapi.testclient.TestClient`. |
| `uvicorn[standard]` | ASGI development server. | Runs `uvicorn main:app --reload`. |
| `pydantic` | Pydantic v2 models and request validation. It is installed transitively with FastAPI but listed explicitly. | `models.py` defines `Ticket`, `CreateTicketRequest`, and `UpdateTicketRequest`. |
| `httpx` | HTTP client used underneath FastAPI’s `TestClient`. | Integration tests send requests through the ASGI app. |
| `pytest` | Test runner. | Collects and runs `tests/test_tickets.py` and `tests/test_dashboard.py`. |

## Resolution and CI notes

`requirements.txt` is unpinned and the repository has no lockfile. Fresh installs therefore resolve current releases; [Cleanup opportunities](cleanup-opportunities) records the resulting reproducibility concern.

Starlette is installed through FastAPI rather than listed as a direct dependency. The observed Python 3.14 test run also emits a deprecation warning around the `httpx`/`TestClient` integration; Starlette recommends the httpx 2-style client/transport API. This is environment noise observed during the run, not a repository defect.

The GitHub Actions workflow uses `actions/checkout@v5` and `Factory-AI/droid-action@main`. The Factory action is pinned to a branch rather than a tag.

See [Configuration](reference--configuration) for the application’s small set of code-level knobs.
