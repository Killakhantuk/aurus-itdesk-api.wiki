# Background

This section explains why the code is the way it is. The repo is small — one FastAPI app, one HTML dashboard, one test suite — but it is opinionated, and the opinions are written down.

`AGENTS.md` is the binding document. It fixes the layering (routes → models → store), the Pydantic v2 idioms, the PATCH semantics, the RFC 7807 error shape, and the datetime convention, and it carries a binding rule behind each one. Separately, this wiki documents eight current implementation considerations for the v1 POC — correctness issues that exist in the code and are tracked here rather than in `AGENTS.md`. So the codebase has two kinds of "why": deliberate choices, and behaviors that are simply the current state.

Most of the choices trace back to v1 POC scope. Storage is an in-memory dict for the v1 POC, with database persistence planned for v2; the consequence is that every restart runs startup initialization again and rebuilds the same four preconfigured records. The dashboard is a single self-contained vanilla-JS file with no build step, at the cost of duplicating the SLA constants in Python and JavaScript. Startup initialization force-dates one critical ticket into the past so the queue opens with a visible overdue record — the one record the escalation scan acts on immediately. And on the pre-reset history, Droid CI landed before the first feature PR, so every feature change that history merged went through automated review.

These considerations are not oversights, and nothing forbids fixing them. `AGENTS.md` used to carry the list under a "Known gaps (do not fix unless explicitly asked)" heading; that section was dropped in the 30 Sep 2026 repo re-creation after already being removed on the demo baseline that became the new initial commit, which leaves this wiki's [Known gaps](background--known-gaps) page as the only place the annotated list lives. The working rule is that a contributor should know them, and if a change interacts with one, mention the interaction in the PR description. Several are pinned by tests, so a fix should update the test that pins it. They also read as teaching anchors: each one is a real, reachable defect (a 32-bit ID, an unclearable assignee, a query param that accepts anything) that illustrates a specific failure mode without threatening the v1 POC.

The two pages in this section split the material along exactly that line:

- [Design decisions](background--design-decisions) — the rationale behind each main choice, with the code that carries it.
- [Known gaps](background--known-gaps) — the eight current implementation considerations: what each is, where it lives, what it does to users, and what a fix would touch.
