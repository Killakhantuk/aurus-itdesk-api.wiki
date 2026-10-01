# Development workflow

Use the repository root as the working directory for the development cycle.

## 1. Create a branch

Create a descriptive feature branch before editing. Names such as `feature/sla-auto-escalation` match the branch style used in the history. Keep unrelated cleanup out of the branch so the pull request stays easy to review.

## 2. Make the change

Keep the layer boundaries intact:

- Put HTTP parsing, status codes, and response mapping in `main.py`.
- Put request and response contracts in `models.py`.
- Put IDs, SLA calculations, filtering, sorting, and ticket mutations in `store.py`.

For dashboard work, update the bundled files under `static/`. The dashboard is served by the API, so it is useful to check the browser behavior while the server is running.

## 3. Run the service and inspect the dashboard

Install the requirements once, then start the development server:

```text
pip install -r requirements.txt
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000/` to exercise the dashboard. Check the create-ticket modal, the inline status and assignee selects, and the ticket detail panel when changing ticket behavior. The interactive API documentation is at `http://127.0.0.1:8000/docs`.

## 4. Run tests

In a second terminal, run:

```text
pytest
```

Run the relevant test while iterating, then run the complete suite before opening the pull request. Tests use the real ASGI application, so route and store changes should be checked through the API where possible.

## 5. Open and review the pull request

When a pull request is opened, marked ready for review, or reopened while not a draft, `.github/workflows/droid-review.yml` runs an automatic Droid review and security review. Read the resulting findings and update the branch as needed. The separate `.github/workflows/droid.yml` workflow supports an on-demand `@droid` invocation from issues, pull requests, and comments.

## 6. Merge to `develop`

After required checks and review findings are resolved, merge the pull request into `develop`, the trunk branch. Keep the branch history focused on the completed task and verify that the merged application still passes `pytest`.
