# Lore

A short history for a young repository: ten commits, two calendar days, one author. Every date and time below comes from the commit history. Where the commits do not record a reason, the text says so instead of inventing one.

## The scaffold (28 September 2026, 23:49)

The repository opened with 867e032, "Initial scaffold: Aurus IT Helpdesk API", and the whole skeleton arrived in one commit: `main.py` with the routes, `models.py` with the Pydantic contracts, `store.py` with the in-memory `TicketStore`, the first test file, and `requirements.txt` — 225 lines inserted at once. The three-layer split (routes, models, store) was complete from the first minute, which suggests the design was settled before the repo existed rather than grown into shape. One detail backs that up: the scaffold's `models.py` already reserved an `"escalated"` value in its status `Literal`, less than forty minutes before any code existed that could put a ticket into that state.

The commit also tracked five compiled `.pyc` files by accident — the scaffold shipped with its own `__pycache__` inside.

## Conventions and hygiene (28 September 2026, 23:49–23:53)

Forty-four seconds later, 62b268b added `.gitignore` and evicted the bytecode from tracking. Four minutes after that, d63e495 added `AGENTS.md`, which made an unusual move for a brand-new project: alongside the coding conventions it lists eight known gaps up front, from SLA deadlines that are not recomputed on priority change to shared test state. It reads like a deliberate ledger for future work — fix only what a task explicitly asks for.

## CI automation (29 September 2026, 00:03–00:09)

At 00:03 the two Droid workflows arrived, seven seconds apart: c853c82 added `.github/workflows/droid.yml` (answering @droid mentions from comments, issues, and PRs), then c4f58b6 added `.github/workflows/droid-review.yml` (automatic review and security review on pull requests). Both came through the branch add-factory-workflows-1790654600 and were merged by pull request #2 at 00:09 — the first pull request in the history, merged within six minutes of the branch's last commit. The numeric suffix on the branch name looks machine-generated; the repo appears to have wired up its own automation tooling in its first quarter hour.

## The escalation feature (29 September 2026, 00:27–00:48)

The first feature in the app followed the same branch pattern: 79cdf33 on feat/sla-auto-escalation, merged through pull request #3 at 00:48, twenty minutes after the commit. It added `escalate_overdue` to `store.py` (escalating critical, unassigned tickets whose SLA deadline has passed into the `escalated` status), the `POST /tickets/escalate` route in `main.py`, and tests for who qualifies and who does not. Two firsts hide in this commit: it is the only commit in the history that carries a bot co-author trailer (factory-droid[bot] shares credit), and it is the code that finally gave the scaffold's reserved `"escalated"` status something to do.

## The dashboard era (29 September 2026, 01:04–01:44)

At 01:04, commit 073a3cd dropped a 1,123-line single-file dashboard into `static/index.html`, added a `GET /` route in `main.py` to serve it, adjusted `store.py`, and added `tests/test_dashboard.py` — 1,197 insertions, the largest commit in the history. The subject line records the motivation plainly: the dashboard and its overdue seed ticket were added "for demo". That seed ticket is a critical one with its SLA deadline set two hours in the past, so the dashboard opens with something urgent already on screen.

Forty minutes later, at 01:44, ba65e4d rounded the dashboard out: a detail panel, an assignee dropdown, the `/static` mount, the logo files, and the logo-click escalation trigger. The dashboard never received a third commit. In the space of one morning it went from nothing to about 82% of the codebase's non-blank lines; the proportions are laid out in [By the numbers](by-the-numbers).

## Longest-standing features

The three-layer split, the `_SLA_HOURS` table (low 72, medium 24, high 8, critical 4 hours), the seed data, and the shape of the test suite all date to 867e032 on 28 September 2026 and survive unchanged. Later work grew around them — escalation inside `store.py`, the dashboard beside them — rather than replacing them.

## Deprecated features

None. Nothing has ever been removed from this repository; growth has been purely additive. For a two-day-old, ten-commit project that is expected — the closest thing to a deletion is 62b268b evicting the accidentally committed bytecode.

## Major rewrites

None. The nearest candidate is the dashboard's own second commit, ba65e4d, which changed 469 lines inside the 1,123-line file it had just created — the deepest single-file churn in the history. Everything else landed as small additive patches.

## Growth trajectory

A solo project: ten commits, two calendar days (28–29 September 2026), and two pull requests, each merged minutes after its last branch commit — within six minutes for the workflow branch, twenty for the escalation branch. The feature-branch habit is visible from the first pull request onward, in the names add-factory-workflows-1790654600 and feat/sla-auto-escalation. The wall-clock story is tighter than the two dates suggest: the first commit is stamped 23:49:12 on 28 September and the last 01:44:43 on 29 September, so the whole history likely fits inside one continuous working session of just under two hours that happened to cross midnight.

For the proportions behind the timeline, see [By the numbers](by-the-numbers). For odder corners of the code, see [Fun facts](fun-facts).
