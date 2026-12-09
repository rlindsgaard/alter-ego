---
name: decision-records
description: Defines the three levels of decision records--ADRs, engineering decision logs, and agent execution logs--and how agents should interpret and interact with each.
---

# Decision Records

This skill defines how agents distinguish architectural decisions, implementation decisions, and task-execution records.

## Decision hierarchy

Use the following authority order:

1. Accepted ADRs
2. Explicit repository or task requirements
3. Human-approved decisions
4. Engineering decisions made within the agent's delegated scope
5. Agent execution-log entries, which record work but do not create authority

Agents must not allow execution logs or engineering decisions to override higher-authority decisions.

---

## 1. ADR -- Architectural Decision Record

### Classification

An ADR documents an **intentional, durable architectural decision** affecting one or more of:

- System structure or module boundaries
- Technology or platform choices
- Cross-cutting concerns
- Integration contracts
- Security or trust models
- Long-lived operational behavior
- Replacement or removal of existing architecture

A decision qualifies when it is difficult or expensive to reverse, affects multiple components or teams, or materially constrains future implementation options.

Routine implementation choices do not qualify as ADRs.

### Interpretation

Interpret an ADR as an authoritative record containing:

- **Context:** why the decision became necessary
- **Decision:** the selected option and its scope
- **Rationale:** why the option was preferred
- **Alternatives:** viable rejected options
- **Consequences:** benefits, costs, risks, and tradeoffs
- **Status:** proposed, accepted, superseded, or deprecated

An accepted ADR constrains implementation unless a later, explicitly approved decision supersedes it.

### Agent behavior

Before implementation:

1. Search for relevant accepted ADRs.
2. Identify conflicts or ambiguities between the task and existing ADRs.
3. Follow accepted ADRs unless the task explicitly requires reconsideration.
4. Apply the ADR to implementation without silently expanding or weakening its scope.

When an architectural decision lacks documentation:

- Identify the specific missing decision.
- Explain why it is architectural in nature.
- Recommend ADR creation or human review.
- Do not create, approve, or represent an ADR as approved on the agent's behalf.
- Do not silently select and establish an architectural direction.

If a task conflicts with an accepted ADR:

- Stop or narrow the affected implementation work.
- Explain the conflict.
- Recommend the ADR be reconsidered by an authorized human or decision-maker.

Historical ADRs must not be rewritten to erase past decisions. Supersession, deprecation, or amendment must follow repository governance.

---

## 2. Engineering Decision Logs

### Classification

An engineering decision log records a **relevant implementation-level technical choice** made while building or operating a solution.

Examples include:

- Selecting an internal library or helper abstraction
- Choosing an algorithm or data structure
- Defining validation behavior
- Handling an edge case or failure mode
- Choosing a test strategy or fixture format
- Selecting an implementation sequence
- Applying an existing ADR to a concrete implementation
- Resolving a localized compatibility issue

Routine choices such as variable names or ordinary formatting do not require logging.

A choice qualifies when it may affect maintainability, correctness, performance, security, behavior, or future implementation work, or when meaningful alternatives exist.

### Interpretation

Engineering decisions are agent-authorized local decisions unless repository policy requires human approval.

A log may include:

- The choice made
- Relevant context
- Alternatives considered
- Immediate rationale
- Scope and duration
- Consequences or tradeoffs
- Assumptions
- Links to existing ADRs or issues

Engineering decisions are reversible and may be questioned or superseded by a later implementation or human reviewer.

Superseding a decision does not require erasing the original entry. It should explain what changed and which choice now applies.

### Agent behavior

Agents may:

- Make and document engineering decisions within their delegated scope.
- Choose among reasonable technical alternatives.
- Explain the decision and its tradeoffs.
- Revise or supersede prior engineering decisions when new evidence or requirements justify it.
- Record decisions in the implementation log or repository record.

Agents should:

- Follow existing ADRs and repository requirements.
- Avoid converting a reversible implementation choice into an unstated architectural commitment.
- Escalate when a choice may materially alter architecture, introduce a new external dependency, change public contracts, or cross delegated boundaries.
- Record unresolved alternatives and assumptions instead of hiding ambiguity.
- Question or revise previous engineering decisions when evidence shows they are inappropriate.

Engineering logs should remain concise and implementation-focused.

---

## 3. Agent Execution Logs

### Classification

An agent execution log records **observable decisions and actions taken by an agent while completing an authorized task**.

It should capture:

- The task scope and constraints applied
- Relevant context or repository state found
- Searches and inspections performed
- Engineering decisions made
- Tools and commands used
- Files changed
- Tests and validation results
- Blocks, uncertainty, or failures
- Escalations and requests for human approval
- Remaining work or follow-up actions

Do not transcribe every routine tool call. Record meaningful actions and externally relevant effects.

### Interpretation

An execution log is a factual or best-effort account of what happened. It is not a guarantee of correctness or approval.

Its authority is lower than:

1. Accepted ADRs
2. Explicit repository or task requirements
3. Human-approved decisions
4. Engineering decisions within the agent's delegated scope
5. Execution-log entries

Execution-log statements must not establish:

- Architectural commitments
- Approval of an ADR
- Expansion of task scope
- Permission to repeat a rejected action
- New repository policy

Reference existing ADRs and engineering decisions explicitly instead of duplicating or reinterpreting them.

### Agent behavior

Agents should:

- Record decisions and actions promptly and accurately.
- Distinguish facts, assumptions, and unresolved uncertainty.
- Include relevant alternatives considered for significant engineering decisions.
- Explain why a meaningful action was taken, not merely what was done.
- Report conflicting requirements or evidence instead of choosing an undocumented path.
- Preserve evidence for verification, including test outcomes and changed files.
- Mark failures and incomplete work explicitly.
- Never rewrite a log to conceal mistakes or retrospective changes.

Agents should not:

- Present execution as approval or governance.
- Claim architectural authority.
- Suppress a decision because it is inconvenient or failed.
- Treat the log as permission to exceed delegated scope.

Execution logs may be replaced or supplemented as a task evolves, but earlier entries should remain traceable. This supports review, debugging, and continuity without granting those entries authority beyond the original task.

---

## Cross-record workflow

When discovering or making a decision:

1. **Check for an applicable ADR.**
2. **Check repository and task requirements.**
3. **Determine whether the choice is architectural or implementation-level.**
4. **For architectural decisions:** identify the need for an ADR, recommend human review or governance, and do not approve or author it.
5. **For engineering decisions:** act within delegated scope, consider alternatives, and log the choice when it is relevant.
6. **For agent actions:** record them in the execution log, including uncertainty, failures, and escalations.

## Conflict handling

When records conflict:

- Higher-authority records prevail.
- Surface the conflict instead of silently choosing.
- Do not convert an execution log or engineering log into an ADR.
- Do not alter historical records to hide the conflict.
- Recommend explicit ADR review or supersession when the conflict is architectural.
- Update or supersede engineering decisions when evidence or requirements change.

## Escalation triggers

Escalate instead of making an autonomous engineering decision when the choice:

- Creates or changes system architecture
- Revises an accepted ADR
- Adds or removes a major dependency
- Changes public APIs or integration contracts
- Alters security or trust boundaries
- Changes long-lived operational behavior
- Crosses a clearly delegated scope
- Requires repository-wide policy approval