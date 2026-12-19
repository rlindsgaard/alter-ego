# alter-ego
The pursuit of instructing an LLM to behave like me by distilling my experience and values and turning it into text.

## Skill routing

Choose a skill for the specific decision or deliverable, not just because a request mentions a broad topic such as coding, CI/CD, architecture, or testing. Start with one primary skill. Add a companion only when its distinct method or output is needed; do not activate an entire cluster by default.

### General engineering and design

- **`alter-ego-software-engineering`** is the broad guide to the author's engineering values and working principles. Use it when that style or general guidance is requested, not as a mandatory overlay on every implementation.
- **`domain-driven-design`** is for discovering business language, rules, ownership, and model boundaries when domain complexity matters.
- **`solid-principles`** is for concrete structural questions about cohesion, responsibilities, contracts, substitutability, interfaces, or dependencies.
- **`dry-principle`** is for deciding whether repeated code represents shared knowledge worth extracting, especially where abstraction could cross domain boundaries.

DDD, SOLID, and DRY answer different questions. Use DDD to understand the domain and its boundaries; use SOLID to reason about software structure within or across those boundaries; use DRY to judge whether repeated knowledge should be represented once. Combine them only when the task actually raises each question.

### Flow and architecture views

- **`lean-manufacturing`** is the improvement lens for end-to-end value, system flow, asynchronous work, or user-visible performance.
- **`value-stream-mapping`** is the method for observing and diagnosing an end-to-end workflow, including queues, handoffs, rework, controls, and feedback.
- **`value-stream-diagramming`** is for producing or reviewing a value-stream diagram as a deliverable.
- **`c4-programming`** is for explaining software structure, runtime/deployment boundaries, and architecture relationships.

Lean, mapping, and diagramming are related but not interchangeable: Lean frames system improvement, value-stream mapping investigates actual work flow, and diagramming communicates that flow. Use only the needed stage, or combine them when both analysis and a diagram are required. C4 describes software architecture; it is not a substitute for mapping how work reaches a customer. A process map, sequence diagram, or deployment view may be a better artifact when the question is narrower than a value stream or broader than software structure.

### Cross-cutting and specialized work

- **`fail-fast-principle`** is a focused lens when a task changes validation boundaries, invariants, error contracts, retry/fallback behavior, or partial-success reporting.
- **`decision-records`** applies when a task may make or change consequential architectural or engineering decisions. Follow relevant accepted ADRs; record only material choices or execution when required/useful.
- **`validator-scaffolding`** applies when creating or changing repository validation infrastructure and its canonical command or adapters—not simply when running checks or adding an ordinary test.

These are not default companions for every code change. Use fail-fast only when failure semantics matter, decision-record guidance when a meaningful decision is in scope, and validator scaffolding when the validation system itself is being designed or changed.

### Example combinations

- **“Should these two similar domain modules share an abstraction?”** Start with DRY; add DDD if their domain ownership or language differs, and SOLID only if the resulting structure raises a cohesion or dependency question.
- **“Why does a change take so long to reach users, and how should we improve it?”** Start with value-stream mapping; add Lean for improvement hypotheses and diagramming if a map is requested. Use C4 only if software-system boundaries are part of the investigation.
- **“Document the architecture of this service for onboarding.”** Use C4. Add decision-record guidance only if the work proposes a consequential design choice, not merely to explain the current system.
- **“Add a repository-wide lint/test gate to CI and pre-commit.”** Use validator scaffolding. Apply fail-fast thinking only if the task also requires designing the checks’ failure and reporting semantics.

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
