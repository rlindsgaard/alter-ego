# alter-ego
The pursuit of instructing an LLM to behave like me by distilling my experience and values and turning it into text.

## Planning and orchestration agents

The plugin provides a four-level agent hierarchy for Copilot CLI:

- `alter-ego:planner` explores the task and writes a fleet-ready implementation plan. Switch with `/agent alter-ego:planner` or start with `copilot --agent alter-ego:planner`.
- `alter-ego:orchestrator` coordinates approved work exclusively through work-cell agents.
- `alter-ego:work-cell` owns one bounded plan unit and coordinates a worker pair.
- `alter-ego:worker-driver` and `alter-ego:worker-navigator` work together on the same task. The driver applies changes; the navigator actively contributes design, test-first thinking, edge-case analysis, and iterative review.

The planner writes to the current Copilot CLI session's `plan.md` at `~/.copilot/session-state/<session-id>/plan.md` (or under `$COPILOT_HOME`), outside the repository. This is session-local; resume the same session to continue with the orchestrator.

Typical handoff in one session:

1. `/agent alter-ego:planner` — ask it to plan the work.
2. `/agent alter-ego:orchestrator` — ask it to prepare execution of the approved plan as work-cell todos.
3. When the orchestrator confirms that ready work cells are safe to dispatch, run `/fleet`.

The plan includes execution units, explicit dependencies, non-overlapping scopes, and verification. The orchestrator dispatches only work-cell agents through Copilot CLI's built-in `/fleet`. Each work cell assigns exactly one worker-driver and one worker-navigator to collaborate on its task using a feedback-driven pair programming loop based on [Kent Beck's "Augmented Coding: Beyond the Vibes"](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes). Worker pairs follow Red → Green → Refactor one test at a time, apply Tidy First by separating structural and behavioral changes, run all tests except known long-running tests after each cycle, and commit only verified logical changes with the change type identified. Dependent or conflicting work stays ordered.
