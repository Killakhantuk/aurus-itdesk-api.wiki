# Tooling

The project uses a small set of direct tools and does not currently have a larger linting or build configuration.

## Available tools

- `uvicorn main:app --reload` runs the FastAPI development server and reloads it after source changes.
- `pip install -r requirements.txt` installs the packages listed in `requirements.txt`. The requirements are unpinned, and the repository has no dependency lockfile.
- `pytest` runs the API and dashboard tests.
- FastAPI generates interactive OpenAPI documentation at `/docs`. The route `response_model` declarations in `main.py` drive the documented response schemas.
- `.github/workflows/droid.yml` runs the Factory Droid action when `@droid` is invoked from issues, pull requests, or supported comments. It grants contents read, pull-request write, issue write, ID-token write, and actions read permissions, and uses the `FACTORY_API_KEY` secret.
- `.github/workflows/droid-review.yml` runs automatic Droid review and security review for opened, ready-for-review, and reopened pull requests that are not drafts. Its concurrency group cancels an in-progress run for the same pull request. It checks out with `actions/checkout@v5` and uses `Factory-AI/droid-action@main`.

## Missing configuration

There is no configured linter, formatter, type checker, or dependency-locking tool. No `pyproject.toml`, lockfile, or equivalent configuration should be assumed to exist. Run the server and tests directly, and document any new development tool as part of the task that introduces it.

See [Dependencies](reference--dependencies) for the current package list and [Development workflow](how-to-contribute--development-workflow) for the day-to-day commands.
