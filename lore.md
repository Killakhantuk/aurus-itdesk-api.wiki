# Lore

A short history for a young repository: ten commits on the `main` branch, two calendar days, one author. Every date and time below comes from the commit history. Where the commits do not record a reason, the text says so instead of inventing one. The repository also carries a separate experimental branch, `demo-baseline`, described at the end; `main` is the branch of record and includes the escalation feature.

## Initial architecture (28 September 2026, 23:49)

The repository opened with 867e032, "Initial scaffold: Aurus IT Helpdesk API", and the complete service foundation arrived in one commit: `main.py` with the routes, `models.py` with the Pydantic contracts, `store.py` with the in-memory `TicketStore`, the first test file, and `requirements.txt` — 225 lines inserted at once. The three-layer split (routes, models, store) was complete from the first minute, which suggests the design was settled before the repo existed rather than grown into shape. One detail backs that up: the initial `models.py` already reserved an `"escalated"` value in its status `Literal`, less than forty minutes before any code existed that could put a ticket into that state.

The commit also tracked five compiled `.pyc` files by accident — the initial commit shipped with its own `__pycache__` inside.

## Conventions and hygiene (28 September 2026, 23:49–23:53)

Forty-four seconds later, 62b268b added `.gitignore` and evicted the bytecode from tracking. Four minutes after that, d63e495 added `AGENTS.md` with the coding conventions that still govern the repository (its subject reads "Add AGENTS.md with project conventions and known gaps"; the current `AGENTS.md` carries the conventions and rules, and the implementation considerations live in this wiki's [Known gaps](background--known-gaps) page). The project established its contributor rules before the feature surface expanded.

## CI automation (29 September 2026, 00:03–00:09)

At 00:03 the two Droid workflows arrived, seven seconds apart: c853c82 added `.github/workflows/droid.yml` (answering @droid mentions from comments, issues, and PRs), then c4f58b6 added `.github/workflows/droid-review.yml` (automatic review and security review on pull requests). Both came through the branch add-factory-workflows-1790654600 and were merged by pull request #2 at 00:09 — the first pull request in the history, merged within six minutes of the branch's last commit. The numeric suffix on the branch name looks machine-generated; the repo appears to have wired up its own automation tooling in its first quarter hour.

## The escalation feature (29 September 2026, 00:27–00:48)

The first feature in the app followed the same branch pattern: 79cdf33 on feat/sla-auto-escalation, merged through pull request #3 at 00:48, twenty minutes after the commit. It added `escalate_overdue` to `store.py` (escalating critical, unowned tickets whose SLA deadline has passed into the `escalated` status), the `POST /tickets/escalate` route in `main.py`, and tests for who qualifies and who does not. Two firsts hide in this commit: it is the only commit in `main`'s history that carries a bot co-author trailer (factory-droid[bot] shares credit), and it is the code that finally gave the initial model's reserved `"escalated"` status something to write.

The feature is a live part of the current solution. `POST /tickets/escalate`, `TicketStore.escalate_overdue`, and their three tests are all present on `main` today; the endpoint and its rules are documented in [SLA auto-escalation](features--sla-escalation).

## The dashboard era (29 September 2026, 01:04–01:44)

At 01:04, commit 073a3cd dropped a 1,123-line single-file dashboard into `static/index.html`, added a `GET /` route in `main.py` to serve it, adjusted `store.py`, and added `tests/test_dashboard.py` — 1,197 insertions, the largest commit in the history. The dashboard includes a preconfigured critical ticket with its SLA deadline set two hours in the past, so the service desk opens with an immediately actionable overdue record that the escalation scan can act on.

Forty minutes later, at 01:44, ba65e4d rounded the dashboard out: a detail panel, an assignee dropdown, the `/static` mount, the logo files, and the logo-click escalation trigger. That is the current tip of `main`. In the space of one morning the dashboard went from nothing to about 82% of the codebase's non-blank lines — the proportions are laid out in [By the numbers](by-the-numbers).

## The experimental `demo-baseline` branch (29 September 2026, 03:08)

A separate branch, `demo-baseline`, carries one extra commit, 2ad44f5 — subject "demo-baseline: full UI without escalation feature". It branched from the same ba65e4d tip and, in 114 deleted lines and no insertions, removed the entire server-side escalation capability added the same morning: the `POST /tickets/escalate` route from `main.py` (−5), `TicketStore.escalate_overdue` from `store.py` (−28), and the three escalation tests plus the `_set_sla_deadline` helper from `tests/test_tickets.py` (−81), bringing that branch's suite to 11 tests. Its commit message records the intent plainly: that branch ships the full dashboard UI without the auto-escalation capability, leaving the backdated critical ticket rendering as overdue with no way to act on it. Like 79cdf33, it carries a factory-droid[bot] co-author trailer.

This branch is not part of `main`'s history and was never merged into it. It is preserved as a separate exploration of the same code with escalation removed; nothing else in the tree changed on it, so the logo trigger, the eligibility highlighting, and the `"escalated"` value in the status `Literal` all stayed in place as unused client-side code. The current solution is `main`, where escalation is present and live.

## Longest-standing features

The three-layer split, the `_SLA_HOURS` table (low 72, medium 24, high 8, critical 4 hours), and the startup ticket initialization all date to 867e032 on 28 September 2026 and survive unchanged. The test suite kept its one-test-per-behavior shape as it grew to 14 tests on `main`, adding the escalation cases at 79cdf33. Later work grew around the originals — the escalation feature, then the dashboard — rather than replacing them.

## Major rewrites

None. The deepest single-file churn is the dashboard's own second commit, ba65e4d, which changed 469 lines inside the 1,123-line file it had just created. Everything else landed as small additive patches.

## Growth trajectory

A solo project: ten commits on `main`, two calendar days (28–29 September 2026), and two pull requests, each merged minutes after its last branch commit — within six minutes for the workflow branch, twenty for the escalation branch. The feature-branch habit is visible from the first pull request onward, in the names add-factory-workflows-1790654600 and feat/sla-auto-escalation. The wall-clock story is tighter than the two dates suggest: the first commit is stamped 23:49:12 on 28 September and the dashboard work wrapped at 01:44:43 on 29 September, so the first nine commits likely fit inside one continuous working session of just under two hours that happened to cross midnight, with the final dashboard commit following about forty minutes later.

For the proportions behind the timeline, see [By the numbers](by-the-numbers). For odder corners of the code, see [Fun facts](fun-facts).
