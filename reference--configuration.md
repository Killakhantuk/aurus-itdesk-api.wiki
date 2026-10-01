# Configuration

The configuration surface is intentionally tiny. The service has no settings module, configuration file, or environment-variable loader. Most behavior is defined directly beside the code that uses it.

## Application settings

The FastAPI application is created in `main.py` with:

- title: `Aurus IT Helpdesk API`
- version: `1.0.0`

These values appear in the generated OpenAPI metadata and the interactive documentation at `/docs`.

## Dashboard and static files

`main.py` defines `DASHBOARD_PATH` as:

```python
Path(__file__).resolve().parent / "static" / "index.html"
```

The root route serves that file. The same module mounts the `static` directory at `/static` with `StaticFiles(directory="static")`. The dashboard therefore uses `/static` for its bundled image asset while its HTML, CSS, and JavaScript remain in `static/index.html`.

## Server command options

Uvicorn options are supplied on the command line, not read from application configuration. The documented development command is:

```text
uvicorn main:app --reload
```

Use Uvicorn’s command-line `--host`, `--port`, and `--reload` flags when a different bind address, port, or reload behavior is needed.

## Store tables

`store.py` contains the service’s de facto configuration tables:

- `_SLA_HOURS` maps priorities to hours: `low` 72, `medium` 24, `high` 8, and `critical` 4.
- `_INITIAL_TICKETS` contains the preconfigured operational records loaded by `TicketStore._load_initial_tickets()` when `TicketStore` is constructed.

The dashboard has a separate `SLA_HOURS` object in `static/index.html` for its priority hint text. Changing an SLA target requires editing `_SLA_HOURS` in `store.py` and the duplicated `SLA_HOURS` object in `static/index.html`.

`static/index.html` also defines `ASSIGNEE_OPTIONS`, the fixed option list used by the dashboard’s assignee dropdowns. The backend accepts an assignee string; this list is a dashboard choice, not a server-side settings registry.

## Environment variables

There is no `.env` support. `.gitignore` lists `.env`, and it also ignores `.factory/` and `droid-wiki/`, but no code reads `.env`. No environment variables are used for the application title, server settings, SLA values, startup records, static directory, or assignee options.

See [Data models](reference--data-models) for the wire contracts and [Design decisions](background--design-decisions) for the rationale behind the in-memory configuration.
