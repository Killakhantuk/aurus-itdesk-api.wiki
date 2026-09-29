# How to contribute

Contributions should be small, focused changes that fit the existing FastAPI service and its in-memory storage model. Start with an explicit task or issue, then inspect the relevant route, model, store, and test code before changing it.

## Pick up work

The documented known gaps, catalogued in [Known gaps](background--known-gaps), are a useful candidate backlog. They are not an open invitation to repair existing behavior: address one only when the task explicitly asks for it. The feature pages describe the current ticket, SLA, and dashboard behavior that changes should preserve.

Use a descriptive feature branch. The repository history includes `feat/sla-auto-escalation`, which is a good example of the naming style.

## Definition of done

A task is complete when:

- Tests cover the change and the full suite passes.
- HTTP handlers keep HTTP concerns in `main.py`; data logic stays in `store.py`; contracts stay in `models.py`.
- Every new endpoint declares a `response_model`.
- New code follows the repository conventions, including `Literal` contracts, `model_copy(update=...)` for updates, and RFC 7807-shaped not-found errors.
- No logs contain user emails, employee IDs, or other personal data.
- No database dependency is introduced; storage remains in memory for the v1 POC, with database persistence planned for v2.
- Existing known gaps remain untouched unless the task explicitly includes one.

## Pull requests

Open a pull request from the feature branch after running the tests. The automatic review workflow runs Droid review and security review for eligible pull requests. Review the findings, make any required corrections, and merge to `main` only after the pull request is approved and checks pass. The on-demand workflow also lets a contributor invoke Droid by mentioning `@droid` in an issue, pull request, or supported comment.

## Contributor pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
