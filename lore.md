# Lore

A short history for a young repository with two lineages. The visible one is two commits long, both made on 30 September 2026, on `develop` and `feature/sla-auto-escalation`. The older one held ten commits across 28 and 29 September 2026, including a `main` branch, a `demo-baseline` branch, and two pull requests; it was rewritten out of the branch structure on 30 September and now survives only in the reflog, still readable by commit hash. Every date and time below comes from the commit history or from `git reflog --date=iso`. Where the commits do not record a reason, the text says so instead of inventing one.

## Initial architecture (28 September 2026, 23:49)

The repository opened with 867e032, "Initial scaffold: Aurus IT Helpdesk API", and the complete service foundation arrived in one commit: `main.py` with the routes, `models.py` with the Pydantic contracts, `store.py` with the in-memory `TicketStore`, the first test file, and `requirements.txt` — 225 lines inserted at once. The three-layer split (routes, models, store) was complete from the first minute, which suggests the design was settled before the repo existed rather than grown into shape. One detail backs that up: the initial `models.py` already reserved an `"escalated"` value in its status `Literal`, less than forty minutes before any code existed that could put a ticket into that state.

The commit also tracked five compiled `.pyc` files by accident — the initial commit shipped with its own `__pycache__` inside.

## Conventions and hygiene (28 September 2026, 23:49–23:53)

Forty-four seconds later, 62b268b added `.gitignore` and evicted the bytecode from tracking. Four minutes after that, d63e495 added `AGENTS.md` with the coding conventions that still govern the repository. Its subject reads "Add AGENTS.md with project conventions and known gaps", and that second half was undone a day later, when the `demo-baseline` rewrite dropped the known-gaps section; the current file carries the conventions and rules, and the implementation considerations live in this wiki's [Known gaps](background--known-gaps) page instead. The project established its contributor rules before the feature surface expanded.

## CI automation (29 September 2026, 00:03–00:09)

At 00:03 the two Droid workflows arrived, seven seconds apart: c853c82 added `.github/workflows/droid.yml` (answering @droid mentions from comments, issues, and PRs), then c4f58b6 added `.github/workflows/droid-review.yml` (automatic review and security review on pull requests). Both came through the branch add-factory-workflows-1790654600 and were merged by pull request #2 at 00:09 — the first pull request in the history, merged within six minutes of the branch's last commit. The numeric suffix on the branch name looks machine-generated; the repo appears to have wired up its own automation tooling in its first quarter hour.

## The escalation feature (29 September 2026, 00:27–00:48)

The first feature in the app followed the same branch pattern: 79cdf33 on feat/sla-auto-escalation, merged through pull request #3 at 00:48, twenty minutes after the commit. It added `escalate_overdue` to `store.py` (escalating critical, unowned tickets whose SLA deadline has passed into the `escalated` status), the `POST /tickets/escalate` route in `main.py`, and tests for who qualifies and who does not. Two firsts hide in this commit: it is the first commit in the repository to carry a bot co-author trailer (factory-droid[bot] shares credit), and it is the code that finally gave the initial model's reserved `"escalated"` status something to write.

None of it reaches a branch today. When the history was re-created on 30 September, the visible tree was rebuilt from the demo-baseline content, which had removed this code the day before, so `escalate_overdue` survives only in the reflog copy of this commit. The `"escalated"` value stayed in `models.py`, the dashboard kept its trigger pointing at an endpoint that was briefly absent, and the capability was added back on 30 September as `TicketStore.escalate_overdue_critical`. The current rules are documented in [SLA auto-escalation](features--sla-escalation).

## The dashboard era (29 September 2026, 01:04–01:44)

At 01:04, commit 073a3cd dropped a 1,123-line single-file dashboard into `static/index.html`, added a `GET /` route in `main.py` to serve it, adjusted `store.py`, and added `tests/test_dashboard.py` — 1,197 insertions, the largest commit in the history. The dashboard includes a preconfigured critical ticket with its SLA deadline set two hours in the past, so the service desk opens with an immediately actionable overdue record that the escalation scan can act on.

Forty minutes later, at 01:44, ba65e4d rounded the dashboard out: a detail panel, an assignee dropdown, the `/static` mount, the logo files, and the logo-click escalation trigger. That was the tip of `main` before the reset, and the page it left behind is the one the current history starts from. In the space of one morning the dashboard went from nothing to about 82% of the codebase's non-blank lines — the proportions are laid out in [By the numbers](by-the-numbers).

## The experimental `demo-baseline` branch (29 September 2026, 03:08–09:42)

A separate branch, `demo-baseline`, carried two commits on top of ba65e4d and was never merged into `main`. The first, 2ad44f5 at 03:08, subject "demo-baseline: full UI without escalation feature", branched from the same ba65e4d tip and, in 114 deleted lines and no insertions, removed the entire server-side escalation capability added the same morning: the `POST /tickets/escalate` route from `main.py` (−5), `TicketStore.escalate_overdue` from `store.py` (−28), and the three escalation tests plus the `_set_sla_deadline` helper from `tests/test_tickets.py` (−81), bringing that branch's suite to 11 tests. Its commit message records the intent plainly: that branch ships the full dashboard UI without the auto-escalation capability, leaving the backdated critical ticket rendering as overdue with no way to act on it. Like 79cdf33, it carries a factory-droid[bot] co-author trailer.

The second commit came six and a half hours later. c5fe287 at 09:42, "Update AGENTS.md and add README for enterprise POC framing", added `README.md`, tightened `.gitignore`, and rewrote `AGENTS.md` around the POC pitch of an internal IT service management platform for Aurus Financial Group. That rewrite is where the "Known gaps (do not fix unless explicitly asked)" section disappeared, taking its instruction to leave eight known issues alone, and the rule against introducing a database dependency went with it, replaced by a plain note that storage is in-memory for the v1 POC. The conventions and rules above those sections stayed as written, and this `AGENTS.md` is identical to the one at HEAD today.

Neither commit is reachable from a branch now. The branch itself was removed when the history was re-created, and its final tree was reused verbatim as the new root commit, which is why the current history opens on demo content with the escalation endpoint already stripped out.

## The history is re-created (30 September 2026, 23:16–23:45)

Everything above describes commits that no longer sit on a branch. On the evening of 30 September, 29 minutes of work replaced them with a two-commit lineage.

It starts at 23:16:29 with d089574, "Initial commit: Aurus IT Helpdesk v1". Its tree is byte-identical to the tree of c5fe287, the tip of `demo-baseline`: the full dashboard UI, the README, the `AGENTS.md` that had dropped the known-gaps section, and both Droid workflows. The reflog shows a checkout that stayed on `demo-baseline` seconds before the commit, which git marks as `(initial)`, and a push to `origin/develop` two seconds after it, so the branch structure had been cleared and the demo content re-committed as a fresh start. The ten pre-reset commits were all left behind, along with the branches `main`, `demo-baseline`, and `feat/sla-auto-escalation`; every one of them remains in the reflog and readable by hash until the objects are pruned.

Eleven minutes later, at 23:27:30, the escalation feature reappears: 9bfd461 on a new branch, `issue-1-sla-auto-escalation`, adding `escalate_overdue` and its tests back in 122 insertions. That attempt was abandoned. The reflog shows a check-out back to `develop` at 23:34:05, no merge, and nothing recorded about why it was dropped.

At 23:37:04 the root commit was amended, 21 minutes after it was created, becoming b5d2963. The amend touches five lines in `store.py` and nothing else: `_SEED_TICKETS` becomes `_INITIAL_TICKETS`, `_seed` becomes `_load_initial_tickets`, and the file gains the trailing newline it had been missing. The new wording matches the phrase `AGENTS.md` has used since 29 September, "startup ticket initialization", so the edit appears to be a naming clean-up rather than a behaviour change. It was pushed to `origin/develop` three seconds later.

Eight minutes after that, at 23:45:04, `feature/sla-auto-escalation` was created from `develop`, and 34a7697 landed on it at 23:45:07: "Add SLA auto-escalation for unassigned critical tickets", 110 insertions (`main.py` +5, `store.py` +34, `tests/test_tickets.py` +71), a body that explains the rule and ends "Closes #1", and the same factory-droid[bot] co-author trailer as 79cdf33. The branch was pushed to origin four seconds later. `develop` holds b5d2963, and nothing named `main` remains, though the local clone's `refs/remotes/origin/HEAD` still points at `origin/main`.

The re-added feature is a refined version of the pre-reset one rather than a copy of it. The method is `escalate_overdue_critical` where the pre-reset name was `escalate_overdue`; a new `_as_aware_utc` helper normalises stored timestamps before the comparison; the rule is strict, requiring a deadline fully in the past; and the tests went from two to six, each building its own tickets through helpers instead of reaching for the backdated startup record, with a new idempotency case among them. Measured against 79cdf33, `store.py` grew by 34 lines instead of 30 and `tests/test_tickets.py` by 71 instead of 64.

Why the same feature was committed twice and the whole history rebuilt is not recorded. What the re-creation left is a history that reads cleanly from the outside: one root commit, one feature commit, one closed issue, and no dead branches or discarded attempts left in the log. Presenting a single-issue change set that way is likely what the re-creation was for, though the commits themselves state no such goal.

## Longest-standing features

The three-layer split, the `_SLA_HOURS` table (low 72, medium 24, high 8, critical 4 hours), and the startup ticket initialization all date to 867e032 on 28 September 2026 and still work the same way; only the names around the last of them moved, when the amended root commit of 30 September renamed `_SEED_TICKETS` and `_seed` to `_INITIAL_TICKETS` and `_load_initial_tickets`. The test suite kept its one-test-per-behavior shape as it grew: 14 tests in the pre-reset lineage, 17 in the visible one (13 in `tests/test_tickets.py`, 4 in `tests/test_dashboard.py`), with six escalation tests added by 34a7697 on 30 September. Later work grew around the originals — the escalation feature, then the dashboard, then escalation again — rather than replacing them.

## Major rewrites

None inside the visible lineage; the rewrite was of the history rather than the code. On 30 September the ten pre-reset commits were replaced by a two-commit lineage, and the new root commit was amended 21 minutes after it was created, but the files it starts from are the demo-baseline versions of files that were already there on 28 September, so the tree continues the earlier work instead of discarding it. Within the files, the deepest single-file churn is still the dashboard's own second commit, ba65e4d on 29 September, which changed 469 lines inside the 1,123-line page it had just created. Everything since has landed as small additive patches.

## Growth trajectory

A solo project, measured twice. The visible lineage is two commits on the evening of 30 September 2026 — the initial commit at 23:16:29 and the escalation commit at 23:45:07 — with `develop` as the branch of record and `feature/sla-auto-escalation` carrying the one feature commit, both pushed to origin seconds after they were made. The earlier lineage held ten commits over two calendar days (28–29 September 2026) and two pull requests, each merged minutes after its last branch commit: within six minutes for the workflow branch and twenty for the escalation branch.

The feature-branch habit survived the reset in tidier form. The pre-reset history used the machine-suffixed add-factory-workflows-1790654600 and feat/sla-auto-escalation; the re-created one uses `issue-1-sla-auto-escalation` for the attempt that was abandoned and `feature/sla-auto-escalation` for the commit that closed issue #1. The wall-clock story of the first lineage is tighter than its two dates suggest, since the first commit is stamped 23:49:12 on 28 September and the dashboard work wrapped at 01:44:43 on 29 September, so its first nine commits likely fit inside one continuous session of just under two hours that happened to cross midnight, with the demo-baseline work trailing later that morning.

For the proportions behind the timeline, see [By the numbers](by-the-numbers). For odder corners of the code, see [Fun facts](fun-facts).
