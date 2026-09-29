# By the numbers

Data collected on 2026-09-29.

## Size

The dominant number here is 1,370: the non-blank lines of HTML, CSS, and JavaScript in `static/index.html`. Against 179 non-blank lines of core Python (`main.py`, `models.py`, `store.py`) and 126 lines of test Python, the dashboard alone is about 82% of the code. For every line of Python that serves an API request, roughly eight lines of dashboard render its output.

Non-blank lines by area:

```mermaid
xychart-beta horizontal
    title "Non-blank lines by area"
    x-axis "Non-blank lines" 0 --> 1500
    y-axis ["Dashboard (HTML/CSS/JS)", "Python core", "Python tests", "Config and CI"]
    bar [1370, 179, 126, 115]
```

Shares of the 1,675 non-blank code lines:

| Area | Files | Non-blank lines | Share |
|---|---|---|---|
| HTML/CSS/JS | `static/index.html` | 1,370 | ~82% |
| Python core | `main.py`, `models.py`, `store.py` | 179 | ~11% |
| Python tests | `tests/test_tickets.py`, `tests/test_dashboard.py` | 126 | ~8% |

Config and CI add another 115 non-blank lines on top of the code: `AGENTS.md` (39), `.github/workflows/droid.yml` (36), `.github/workflows/droid-review.yml` (28), `requirements.txt` (5), and `.gitignore` (7).

File inventory. Line counts exclude binaries; `tests/__init__.py` is empty and counted as a file with zero lines:

| Category | Count | Files | Non-blank lines |
|---|---|---|---|
| Source | 4 | `main.py`, `models.py`, `store.py`, `static/index.html` | 1,549 |
| Tests | 3 | `tests/test_tickets.py`, `tests/test_dashboard.py`, `tests/__init__.py` | 126 |
| Config and CI | 5 | `AGENTS.md`, `.github/workflows/droid.yml`, `.github/workflows/droid-review.yml`, `requirements.txt`, `.gitignore` | 115 |

Two binary logo files under `static/` are excluded from the line counts: `aurus-logo-small.png` (78,546 bytes) and `aurus-logo.jpg` (405,281 bytes).

## Activity

Ten commits, all from a single author, across two calendar days: 3 on 2026-09-28 and 7 on 2026-09-29. The calendar flatters the timeline. The first day lasted four minutes (23:49 to 23:53), and the second runs 00:03 to 01:44: the first nine commits fit inside one continuous session of just under two hours that crossed midnight, and the tenth — the final dashboard commit — followed about forty minutes later.

| Day | Commits | Window (UTC-4) |
|---|---|---|
| 2026-09-28 | 3 | 23:49–23:53 |
| 2026-09-29 | 7 | 00:03–01:44 |

The biggest commits by insertions:

| Commit | When | Subject | Insertions |
|---|---|---|---|
| 073a3cd | 2026-09-29 01:04 | Add UI dashboard and overdue seed ticket for demo | +1,197 |
| ba65e4d | 2026-09-29 01:44 | Add logo trigger, detail panel, static mount, assignee dropdown | +433 |
| 867e032 | 2026-09-28 23:49 | Initial scaffold: Aurus IT Helpdesk API | +225 |
| 79cdf33 | 2026-09-29 00:27 | feat: Add SLA auto-escalation for critical unassigned tickets | +96 |
| d63e495 | 2026-09-28 23:53 | Add AGENTS.md with project conventions and known gaps | +72 |

Across the ten commits, 2,097 lines were inserted and 46 deleted. Two of the ten are merge commits (9b11485 and fdb1821) with no file changes of their own.

The churn hotspot is unambiguous: `static/index.html` was touched by two commits, with roughly 1,592 lines added or removed across them (1,123 inserted by 073a3cd, then 430 more inserted and 39 removed by ba65e4d). The runner-up, `tests/test_tickets.py`, saw about 145 lines change across its three commits: 56 inserted at creation, then +23/−2 with the dashboard, then +62/−2 with the escalation tests. `store.py` changed three times for +127/−2: 87 lines at creation, +11/−1 with the dashboard, and +29/−1 with the escalation scan. `main.py` changed four times for +68/−1.

## Bot-attributed commits

One commit in ten carries a bot co-authorship trailer: 79cdf33 ("feat: Add SLA auto-escalation for critical unassigned tickets"), the feature commit that shares credit with factory-droid[bot]. The other nine carry no bot attribution at all.

Treat that 10% as a lower bound on AI-assisted work, not a measure of it. The repo runs Droid automation in CI — `.github/workflows/droid.yml` answers @droid mentions, and `.github/workflows/droid-review.yml` opens review and security review on every pull request — but reviewers leave comments, not commits, so most of the automation is invisible in `git log`. The setup order tells the same story from the other side: `AGENTS.md`, the instruction file for coding agents, was committed four minutes after the first line of code, and both Droid workflows were in place within the repo's first quarter hour.

## Complexity

Largest file: `static/index.html`, at 1,514 lines and about 62 KB. Measured in non-blank lines it is about four and a half times all the Python in the repo combined (1,370 vs 305).

Densest logic: `store.py`. Its 109 non-blank lines hold every piece of data logic in the service — ID generation, SLA deadline math, startup ticket initialization, status filtering, newest-first sorting, updates, the escalation scan, and deletion.

Import depth: shallow and acyclic. `main.py` imports `models` and `store`; `store.py` imports `models`; `models.py` imports nothing from the project. Nothing sits more than two layers deep and there are no cycles. What each layer owns is described in [Architecture](overview--architecture).

Test-to-source ratio: 126 non-blank test lines against 179 lines of core Python, about 0.7 test lines per core line. There are 14 tests (10 in `tests/test_tickets.py`, 4 in `tests/test_dashboard.py`), which works out to one test per 13 lines of core code.

Where these numbers become work — the 1,370-line single-file dashboard, the unpinned `requirements.txt`, the shared test store — is collected in [Cleanup opportunities](cleanup-opportunities).
