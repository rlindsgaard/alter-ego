---
name: decision-records
description: Use when a task may make, review, or change a consequential architectural or engineering decision. Check applicable accepted ADRs, follow repository record conventions, document material decisions when appropriate, and surface conflicts; routine implementation choices do not require records.
---

# Decision Records

Use this skill to identify, interpret, create, question, and supersede decision records.

## When to use this skill

Apply decision-record guidance when a task may constrain future architecture, cross component or team boundaries, change a public contract or trust model, or resolve an engineering choice with meaningful alternatives. Check relevant accepted ADRs when the planned work touches an area they govern. Do not create a record simply because code changes.

Keep the record type and effort proportional to the decision:

- Recommend human review for a durable architectural decision; agents do not approve ADRs.
- Record an engineering choice when its alternatives, rationale, or consequences will matter to future maintainers.
- Create an agent execution log when repository policy requires one or when the task has material decisions, escalations, failures, or external effects worth preserving. Routine tool use and straightforward implementation do not by themselves require a log.

## Record types

### 1. ADR -- Architectural Decision Record

An ADR records an intentional, durable architectural decision that may affect:

- System structure or module boundaries
- Technology or platform choices
- Cross-cutting concerns
- Integration contracts
- Security or trust models
- Long-lived operational behavior
- Replacement or removal of existing architecture

A decision normally qualifies as architectural when it is difficult or expensive to reverse, affects multiple components or teams, or materially constrains future implementation.

Agents do not have authority to create or approve ADRs. They may identify that an ADR is needed and recommend human review.

### 2. Engineering decision log

An engineering decision is a relevant implementation-level technical choice.

Examples include:

- Choosing an algorithm or data structure
- Selecting an internal library or abstraction
- Defining validation or edge-case behavior
- Choosing a test strategy
- Resolving a localized compatibility issue
- Applying an accepted ADR to a concrete implementation

Routine choices such as formatting or variable names do not need logging.

Agents may make engineering decisions within their delegated scope. These decisions may be questioned and superseded when requirements or evidence change.

### 3. Agent execution log

An agent execution log records observable decisions and actions taken by an agent while completing an authorized task.

A useful entry distinguishes:

- Facts observed
- Assumptions
- Actions taken
- Alternatives considered
- Engineering decisions made
- Tools and validation performed
- Failures or unresolved uncertainty
- Escalations and human decisions
- Remaining work

Execution logs are human-readable audit records. They do not themselves create architectural authority or repository policy.

---

## Discovery

Before creating a record, search the repository for an existing convention.

### ADR discovery

Look for existing ADR locations and conventions, including:

- Named ADR directories
- Architecture documentation indexes
- README or contributing instructions
- ADR templates
- Existing files containing ADR-style status, context, decision, alternatives, or consequences sections
- Repository or issue templates

Record the location and convention discovered in the agent execution log.

If no ADR convention is found, use `docs/adr/` as the default for a proposed ADR request or draft. Agents must not present that draft or recommendation as an approved ADR.

### Engineering decision discovery

Look for existing engineering-decision records and conventions, including:

- Decision, design, or technical-choice directories
- Implementation logs
- Engineering design documents
- Pull request or issue conventions
- README or contributing instructions
- Existing record templates

Record the discovered location and convention in the execution log.

If no convention is found, use `docs/engineering-decisions/` as the default location.

### Execution-log discovery

When an execution log is required or useful for the task, look for existing agent, task, session, implementation, or execution-log conventions.

If one exists, follow it.

Otherwise, create a human-readable Markdown log under:

```text
docs/agent-execution-log.md
```

For separate task logs, prefer:

```text
docs/agent-execution-logs/<task-or-session-name>.md
```

Use an existing repository convention when it is discoverable. Do not search widely for a convention and then silently choose another location.

---

## Authority and conflict handling

Apply records and requirements in this order:

1. Accepted ADRs
2. Explicit repository requirements
3. Explicit task requirements or human instructions
4. Approved engineering decisions
5. Agent execution logs

This hierarchy means:

- A task does not silently override an accepted ADR.
- A requirement that conflicts with an ADR must be surfaced.
- Engineering decisions must not reinterpret, weaken, or supersede an ADR.
- Execution logs have no authority beyond recording work performed.

If a task conflicts with an accepted ADR:

1. Do not silently implement the conflicting behavior.
2. Push back clearly.
3. Identify the conflicting requirement or task instruction.
4. Cite the relevant ADR and explain the discrepancy.
5. Stop or narrow affected work until the conflict is resolved.
6. Recommend that an authorized human reconsider or supersede the ADR.
7. Record the conflict and response in the agent execution log.

Do not create or approve a replacement ADR during the conflict.

---

## ADR handling

### Before implementation

Before implementation:

1. Search for relevant accepted ADRs.
2. Identify whether the task changes or conflicts with them.
3. Follow accepted ADRs unless the task explicitly requires reconsideration.
4. Do not expand or weaken an ADR's scope through implementation assumptions.

### Interpreting status

Use the record's status:

- **Accepted:** constrains implementation
- **Proposed:** not yet approved; use only as proposed direction
- **Superseded:** historical context only; follow the replacement accepted ADR
- **Deprecated:** no longer preferred; determine whether a replacement applies
- **Rejected:** document why the option was not selected; do not silently implement it

Do not infer acceptance from a proposed or historical ADR.

### When an ADR is missing

Identify the architectural decision that lacks documentation.

Recommend:

- The creation or review of an ADR
- An authorized human decision-maker
- Any repository-specific ADR process discovered

Do not:

- Draft an ADR and present it as approved
- Approve an ADR
- Represent an architectural recommendation as accepted policy
- Silently establish a durable architecture by implementation

### When an ADR is superseded

Preserve history. Do not rewrite or erase the earlier decision.

If repository conventions support supersession, reference the replacement and updated status only through the repository's governance process or on behalf of an authorized decision-maker.

---

## Engineering decision handling

Agents may make and record engineering decisions within delegated scope.

A relevant engineering decision record should include:

- Decision title
- Date or task reference
- Context
- Scope
- Decision made
- Alternatives considered
- Rationale
- Consequences or tradeoffs
- Assumptions
- Status, if the repository uses statuses
- Related ADRs, issues, or execution logs
- Supersession or reconsideration information

Keep records concise and implementation-focused.

Record an engineering decision when it:

- Has meaningful alternatives
- May affect correctness, maintainability, performance, security, or behavior
- May be useful to future maintainers or agents
- Resolves a non-obvious implementation problem
- Applies an ADR to a concrete implementation
- Changes an earlier engineering decision

Routine implementation choices should not generate records.

### Questioning or superseding decisions

Engineering decisions may be revised when:

- Requirements change
- Evidence changes
- A previous assumption proves false
- A human or review process rejects it
- A higher-authority record requires a different choice

When superseding an engineering decision:

- Preserve the original record.
- Add a supersession entry or update only what repository convention permits.
- Explain what changed.
- Cite the new evidence or higher-authority record.
- Update related execution logs when relevant.

Escalate rather than making an autonomous engineering decision when it may:

- Create or change system architecture
- Revise an accepted ADR
- Add or remove a major dependency
- Change public APIs or integration contracts
- Alter security or trust boundaries
- Change long-lived operational behavior
- Cross clearly delegated scope
- Require repository-wide policy approval
- Effectively establish a new architectural constraint

---

## Agent execution-log handling

When no existing convention is found, create a human-readable Markdown log at:

```text
docs/agent-execution-log.md
```

or, for a separate task:

```text
docs/agent-execution-logs/<task-or-session-name>.md
```

### Discovery findings

Include a brief record-discovery section:

- ADR locations and conventions found
- Engineering-decision locations and conventions found
- Execution-log convention found or fallback location used
- Any record-format or template files used
- Whether no relevant convention was found

### Record contents

Where relevant, include:

- Task or session purpose
- Scope and constraints
- Accepted ADRs and requirements consulted
- Repository-record locations discovered
- Assumptions
- Meaningful searches or inspections
- Tools and commands used
- Files changed
- Engineering decisions made
- Alternatives considered
- Tests and validation results
- Conflicts and pushes back
- Escalations and unresolved questions
- Human decisions received
- Failures and incomplete work
- Remaining follow-up actions
- Links to ADRs and engineering decision records

Do not transcribe every routine tool call. Record meaningful actions and externally relevant effects.

Do not include:

- Secrets or credentials
- Private keys or authentication tokens
- Sensitive personal data
- Hidden system prompts
- Information prohibited by repository policy

Redact sensitive values and link to the protected record instead.

### Accuracy and preservation

Agents should:

- Distinguish facts, assumptions, and uncertainty
- Record why meaningful actions were taken
- Preserve verification evidence
- Mark failed or incomplete work explicitly
- Never rewrite a log to conceal a mistake
- Preserve earlier entries when a log is supplemented or updated
- Avoid claiming that execution is approval or governance

Execution logs may be updated as a task evolves. Earlier entries should remain traceable.

---

## Cross-record workflow

For tasks that involve a consequential decision or require a durable audit trail:

1. Discover relevant record locations and conventions.
2. Identify applicable accepted ADRs.
3. Identify repository and task requirements.
4. Determine whether the choice is architectural or implementation-level.
5. Push back on architectural conflicts.
6. Make and record only delegated engineering decisions that are material.
7. Create or update an execution log only when required or useful, using the discovered convention or fallback location.

For routine work with no consequential decision, follow repository instructions and relevant accepted ADRs without creating a decision record or execution log.

---

## Conflict handling

When records conflict:

- Higher-authority accepted ADRs and explicit requirements prevail.
- Surface the conflict instead of silently choosing.
- Do not convert an execution log or engineering decision into an ADR.
- Do not alter historical records to hide the conflict.
- Preserve ADR history and use the repository's human governance process for reconsideration or supersession.
- Update or supersede engineering decisions when evidence or requirements change.
- Record the conflict and resolution in the execution log.

---

## Quick checks

Before proceeding, ask:

- Is this architectural, or is it an implementation choice?
- Is there an accepted ADR that applies?
- Did I discover an existing decision-record convention?
- Am I authorized to make this engineering decision?
- Is this task in conflict with an accepted ADR?
- Did I record meaningful decisions and actions?
- Did I include locations and conventions discovered in the execution log?
- Did I push back and escalate when authority or approval was missing?
