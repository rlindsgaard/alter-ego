# alter-ego
The pursuit of instructing an LLM to behave like me by distilling my experience and values and turning it into text.

## Planning and orchestration agents

The plugin provides an extreme-programming workflow for Copilot CLI. Its agent names share the `extreme-programming-` prefix, making this workflow distinct from other agent groups in the plugin:

- `alter-ego:extreme-programming-workflow` is the user-invocable front door. It routes new work to the planner and approved plans to the orchestrator without replacing their roles.
- `alter-ego:extreme-programming-planner` explores the task and writes a fleet-ready implementation plan. Switch with `/agent alter-ego:extreme-programming-planner` or start with `copilot --agent alter-ego:extreme-programming-planner`.
- `alter-ego:extreme-programming-orchestrator` delegates product implementation exclusively through work-cell agents and assigns one plan-wide acceptance tester.
- `alter-ego:extreme-programming-acceptance-tester` is one shared, plan-wide agent that owns user acceptance tests and coordinates public test/functionality contracts across work cells without seeing implementation details.
- `alter-ego:extreme-programming-work-cell` owns one bounded plan unit, coordinates a worker pair, then obtains an independent peer review.
- Each work cell assigns exactly two instances of the same `alter-ego:extreme-programming-worker` agent. They share responsibility and can switch temporary driver/navigator roles as they work; there are no specialized worker-agent types.
- `alter-ego:extreme-programming-worker-reviewer` independently reviews only the completed result against the same task context and acceptance criteria. It is read-only and does not participate in implementation or problem-solving.

The planner writes to the current Copilot CLI session's `plan.md` at `~/.copilot/session-state/<session-id>/plan.md` (or under `$COPILOT_HOME`), outside the repository. This is session-local; resume the same session to continue with the orchestrator.

Typical handoff in one session:

1. `/agent alter-ego:extreme-programming-workflow` — start at the workflow front door.
2. If there is no approved plan, use `/agent alter-ego:extreme-programming-planner` to plan the work.
3. After approving the plan, use `/agent alter-ego:extreme-programming-orchestrator` to prepare it, start the single acceptance tester, and coordinate public test contracts with work cells.
4. When the orchestrator confirms that contracts and ready work cells are safe to dispatch, run `/fleet`.

The workflow entry point routes users through these specialist roles; it does not replace them or claim to launch `/fleet`. The plan separates a complete, implementation-agnostic `Acceptance-test brief` from an implementation breakdown reserved for the orchestrator and work cells. The brief includes all user-visible outcomes, scenarios, constraints, assumptions, dependencies, risks, and public contracts across the plan. The orchestrator dispatches product implementation only to work-cell agents through Copilot CLI's built-in `/fleet`; it also assigns exactly one acceptance tester for the whole plan. That tester receives the complete acceptance brief, coordinates contracts across cells, writes and runs black-box user acceptance tests, and reports user-observable results without receiving file scopes, source diffs, or internal design details. Each work cell assigns exactly two instances of `alter-ego:extreme-programming-worker` to collaborate using a feedback-driven pair programming loop based on [Kent Beck's "Augmented Coding: Beyond the Vibes"](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes). Worker pairs follow Red → Green → Refactor one test at a time, apply Tidy First by separating structural and behavioral changes, run all tests except known long-running tests after each cycle, and commit only verified logical changes with the change type identified. Once their result is complete, an independent `alter-ego:extreme-programming-worker-reviewer` receives the same assignment context and reviews the result read-only, returning evidence-based comments and questions without joining the work. Dependent or conflicting work stays ordered.
