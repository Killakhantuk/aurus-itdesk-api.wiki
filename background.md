# Background

This section explains why the code is the way it is. The repo is small — one FastAPI app, one HTML dashboard, one test suite — but it is opinionated, and the opinions are written down.

`AGENTS.md` is the binding document. It fixes the layering (routes → models → store), the Pydantic v2 idioms, the PATCH semantics, the RFC 7807 error shape, and the datetime convention, and it carries a binding rule behind each one. It also does something unusual for a project this size: it lists eight known correctness issues under the heading "Known gaps (do not fix unless explicitly asked)" and commits to leaving them alone. So the codebase has two kinds of "why" — deliberate choices, and deliberate non-fixes.

Most of the choices trace back to demo scope. Storage is an in-memory dict because `AGENTS.md` forbids introducing a database; the consequence is that every restart reseeds the same four tickets. The dashboard is a single self-contained vanilla-JS file with no build step, at the cost of duplicating the SLA constants in Python and JavaScript. The seed data force-dates one critical ticket into the past so the escalation feature is demonstrable the moment the server boots. And Droid CI landed before the first feature PR, so every feature change this repo has ever merged went through automated review.

The non-fixes are not oversights. They are listed with file locations and consequences in `AGENTS.md`, and the working rule is that a contributor should know them rather than fix them — if a change interacts with one, say so in the PR. They likely serve as teaching anchors: each one is a real, reachable defect (a 32-bit ID, an unclearable assignee, a query param that accepts anything) that demonstrates a specific failure mode without threatening the demo.

The two pages in this section split the material along exactly that line:

- [Design decisions](background--design-decisions) — the rationale behind each main choice, with the code that carries it.
- [Known gaps](background--known-gaps) — the eight documented defects: what each is, where it lives, what it does to users, and what a fix would touch.
