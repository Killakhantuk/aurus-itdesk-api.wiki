# By the numbers

Data collected on 2026-09-30.

## Size

The dominant number here is still 1,370: the non-blank lines of HTML, CSS, and JavaScript in `static/index.html`. Against 186 non-blank lines of core Python (`main.py`, `models.py`, `store.py`) and 115 lines of test Python, the dashboard alone is about 82% of the code. For every line of Python that serves an API request, roughly seven lines of dashboard render its output.

Non-blank lines by area:

```mermaid
xychart-beta horizontal
    title "Non-blank lines by area"
    x-axis "Non-blank lines" 0 --> 1500
    y-axis ["Dashboard (HTML/CSS/JS)", "Python core", "Python tests", "Config, docs, and CI"]
    bar [1370, 186, 115, 157]
```

Shares of the 1,671 non-blank code lines:

| Area | Files | Non-blank lines | Share |
|---|---|---|---|
| HTML/CSS/JS | `static/index.html` | 1,370 | ~82% |
| Python core | `main.py`, `models.py`, `store.py` | 186 | ~11% |
| Python tests | `tests/test_tickets.py`, `tests/test_dashboard.py` | 115 | ~7% |

Config, docs, and CI add another 157 non-blank lines on top of the code: `README.md` (42), `AGENTS.md` (39), `.github/workflows/droid.yml` (36), `.github/workflows/droid-review.yml` (28), `requirements.txt` (5), and `.gitignore` (7). All five `requirements.txt` entries are unpinned; the inventory is in [Dependencies](reference--dependencies).

File inventory. Line counts exclude binaries; `tests/__init__.py` is empty and counted as a file with zero lines:

| Category | Count | Files | Non-blank lines |
|---|---|---|---|
| Source | 4 | `main.py`, `models.py`, `store.py`, `static/index.html` | 1,556 |
| Tests | 3 | `tests/test_tickets.py`, `tests/test_dashboard.py`, `tests/__init__.py` | 115 |
| Config, docs, and CI | 6 | `README.md`, `AGENTS.md`, `.github/workflows/droid.yml`, `.github/workflows/droid-review.yml`, `requirements.txt`, `.gitignore` | 157 |

Two binary logo files under `static/` are excluded from the line counts: `static/aurus-logo-small.png` (78,546 bytes) and `static/aurus-logo.jpg` (405,281 bytes).

## Activity

Two commits, one day: 2026-09-30 holds the entire visible history. The initial commit b5d2963 was authored at 23:16 and amended at 23:37, and 34a7697 followed at 23:45. Both land in the same week and the same month, so a per-week or per-month trend is a single bar of height two.

One caveat before reading anything into that. The visible history was re-created on 30 Sep 2026. The pre-reset history, about ten commits across 28–29 September, survives only in `git reflog`; the re-creation shows up there too, as the initial commit being amended and the escalation work re-committed on a renamed branch. The activity numbers here describe the two-commit history that replaced it, not the project's real age. The full timeline, reset included, is in [Lore](lore).

| Day | Commits | Window (UTC-4) |
|---|---|---|
| 2026-09-30 | 2 | 23:37–23:45 |

The commits, both from a single author:

| Commit | When | Subject | Insertions |
|---|---|---|---|
| b5d2963 | 2026-09-30 23:37 | Initial commit: Aurus IT Helpdesk v1 | +1,985 |
| 34a7697 | 2026-09-30 23:45 | Add SLA auto-escalation for unassigned critical tickets | +110 |

Across the two commits, 2,095 lines were inserted and none deleted. The initial commit lands 15 files in one shot, including the 1,514-line dashboard. The escalation commit touches three files: `tests/test_tickets.py` (+71), `store.py` (+34), and `main.py` (+5).

With only two commits, most-changed files means the files touched twice. Three qualify: `store.py` (97 lines at creation plus 34 with escalation, 131 total), `tests/test_tickets.py` (56 then 71, total 127), and `main.py` (62 then 5, total 67). `static/index.html` appears once, at 1,514 lines. Only two branches exist, locally or on origin (`develop` and the current `feature/sla-auto-escalation`), and neither reaches any pre-reset commit.

## Bot-attributed commits

One commit in two carries a bot co-authorship trailer: 34a7697 ("Add SLA auto-escalation for unassigned critical tickets"), which closes issue #1 and shares credit with factory-droid[bot]. The initial commit b5d2963 is a single-line subject with no trailer at all.

Fifty percent of a two-commit history is too small a number to carry much weight, and it is a lower bound on AI-assisted work, not a measure of it. This counts trailers only: inline AI assistance leaves no trace in the commit message. The automation around the repo is bigger than the trailer count suggests and mostly invisible to `git log`. Both Droid workflows were in place from the initial commit, with `.github/workflows/droid.yml` answering mentions and comments on issues and pull requests and `.github/workflows/droid-review.yml` opening review on every new pull request. Reviewers leave comments, not commits.

## Complexity

Average file size by directory: the root holds three core Python files averaging 62 non-blank lines each (`main.py` 48, `models.py` 22, `store.py` 116) plus six config and doc files averaging 26; `tests/` holds three files averaging 38 (`tests/test_tickets.py` 95, `tests/test_dashboard.py` 20, `tests/__init__.py` 0); `static/` holds a single text file of 1,370.

Largest file: `static/index.html`, at 1,514 lines and about 62 KB. Measured in non-blank lines it is about four and a half times all the Python in the repo combined (1,370 vs 305).

Densest logic: `store.py`. Its 116 non-blank lines hold every piece of data logic in the service: ID generation, SLA deadline math, startup ticket initialization, status filtering, newest-first sorting, updates, the escalation scan, and deletion, plus the `_as_aware_utc` helper that keeps deadline math timezone-safe.

Import depth: shallow and acyclic. `main.py` imports `models` and `store`; `store.py` imports `models`; `models.py` imports nothing from the project. The longest chain, `main.py` → `store.py` → `models.py`, is two hops, and there are no cycles. What each layer owns is described in [Architecture](overview--architecture).

Exported symbols per module: `models.py` defines 3 classes (`Ticket`, `CreateTicketRequest`, `UpdateTicketRequest`); `store.py` defines 1 class, `TicketStore`, with 8 methods, plus the private `_as_aware_utc` helper; `main.py` defines 7 top-level functions, one per route handler (`dashboard`, `create_ticket`, `list_tickets`, `escalate_tickets`, `get_ticket`, `update_ticket`, `delete_ticket`).

Test-to-source ratio: 115 non-blank test lines against 186 lines of core Python, about 0.6 test lines per core line. There are 17 tests (13 in `tests/test_tickets.py`, 4 in `tests/test_dashboard.py`), which works out to one test per 11 lines of core code.

Where these numbers become work, the 1,370-line single-file dashboard and the five unpinned entries in `requirements.txt` among them, is collected in [Cleanup opportunities](cleanup-opportunities).
