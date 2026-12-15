# alter-ego
The pursuit of instructing an LLM to behave like me by distilling my experience and values and turning it into text.

## Planning and orchestration agents

The plugin provides two general-purpose Copilot CLI agents:

- `alter-ego:planner` explores the task and writes a fleet-ready implementation plan. Switch with `/agent alter-ego:planner` or start with `copilot --agent alter-ego:planner`.
- `alter-ego:orchestrator` executes an approved plan, coordinates independent work, integrates results, and verifies outcomes. Switch with `/agent alter-ego:orchestrator` or start with `copilot --agent alter-ego:orchestrator`.

The planner writes to the current Copilot CLI session's `plan.md` at `~/.copilot/session-state/<session-id>/plan.md` (or under `$COPILOT_HOME`), outside the repository. This is session-local; resume the same session to continue with the orchestrator.

Typical handoff in one session:

1. `/agent alter-ego:planner` — ask it to plan the work.
2. `/agent alter-ego:orchestrator` — ask it to prepare execution of the approved plan.
3. When the orchestrator confirms that ready todos are safe to dispatch, run `/fleet`.

The plan includes execution units, explicit dependencies, non-overlapping scopes, and verification. The orchestrator validates the plan and hands off dispatch to Copilot CLI's built-in `/fleet`, which runs independent open todos in parallel; dependent or conflicting work stays ordered.
