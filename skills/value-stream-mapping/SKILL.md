---
name: value-stream-mapping
description: Use value stream mapping when diagnosing or improving an end-to-end workflow with unclear lead time, queues, handoffs, rework, controls, or delayed feedback. Map observed work and information flow before proposing changes; do not map a workflow solely because it is a CI/CD pipeline.
---

# Value Stream Mapping

Use value stream mapping (VSM) to make the end-to-end path of value visible and improve how reliably and quickly it reaches a customer. Map the real work and information flow, including queues, handoffs, rework, decisions, and feedback—not just the steps shown in a process document or the components in an architecture diagram.

VSM is a collaborative learning and improvement method, not merely a diagramming notation, a performance scorecard, or a mandate to remove every non-coding activity. A map is a model of a particular value stream at a particular level of detail. Make its scope explicit, validate it with people who do the work, and revise it when evidence changes.

For detailed guidance on choosing diagram types, visual conventions, timing annotations, and maintainable diagram formats, see [Value Stream Diagramming](../value-stream-diagramming/SKILL.md).

## Origins and lineage

Value stream thinking is rooted in Lean and the Toyota Production System (TPS). Toyota developed production practices that coordinate the flow of materials and information, including visual ways to understand how customer demand connects to production and supply. Those practices are an important lineage for VSM; avoid claiming that a single modern mapping book invented the underlying method.

Mike Rother and John Shook's *Learning to See* (1998) systematized and popularized a practical current-state/future-state mapping approach for Lean practitioners. It emphasized mapping both material and information flow, using a common visual language to expose waiting, inventory, and the relationship between process steps. Since then, practitioners have adapted VSM to services, software, product development, and other knowledge work.

Applying the method to digital work requires adaptation. Software changes do not flow like physical parts, and many useful controls are invisible in a simple production-line analogy. Preserve VSM's core purpose—understanding end-to-end flow from customer need to outcome—while choosing digital measures and boundaries that reflect the actual system.

## Core concepts

- **Value stream:** all activities, people, systems, and information needed to deliver a customer-valued outcome, from the initiating need through delivery and feedback.
- **Current-state map:** an evidence-based picture of how work actually flows now, including variation, exceptions, waiting, rework, and failure paths.
- **Future-state map:** a testable design for a better flow, informed by customer needs, constraints, and the causes visible in the current state.
- **Information flow:** how demand, priorities, decisions, status, approvals, and feedback reach the people or systems doing the work.
- **Work flow:** how the work itself moves, changes state, waits, is handed off, and reaches the customer.
- **Lead time:** elapsed time from a defined start event to a defined finish event. State the boundary clearly.
- **Processing or cycle time:** time spent actively working at a step. Define the measure used; teams use these terms differently.
- **Work in progress (WIP):** work started but not yet completed at the chosen boundary. Queues and aging work often reveal constraints.
- **Rework and defects:** work repeated or corrected because an output did not meet an agreed need or quality condition.
- **Constraint:** a system condition that limits the end-to-end outcome. It may be a policy, queue, dependency, capacity, feedback delay, or technical bottleneck—not only a busy team or slow tool.

Do not treat time definitions as universal. Record event boundaries and measurement rules so a map and its metrics can be interpreted consistently.

## When to use VSM

Use VSM when a team needs a shared view of an end-to-end workflow, when lead time or delivery reliability is difficult to explain, when work crosses teams or systems, or when local improvements have not improved the overall outcome. It is especially useful for:

- Designing or improving CI/CD and release pipelines
- Understanding a phased rollout, approval path, or multi-stage delivery process
- Tracing a feature, incident fix, infrastructure change, or customer request from intake to real-world result
- Finding queues, repeated handoffs, rework loops, delayed feedback, or dependencies across teams
- Aligning workflow design with service-level objectives, quality requirements, compliance, and operational readiness
- Visualizing how an operational or product workflow behaves across people, automation, and deployed systems

Do not map for its own sake. For a small, stable workflow with an obvious problem, a focused discussion or direct measurement may be more useful. Keep the map's level of detail proportional to the decisions it should support.

## A practical mapping method

### 1. Set purpose, customer, and boundaries

State the customer or recipient of the outcome, the value they need, and the question the map should answer. Choose a start event and a finish event that can be observed—for example, "approved change request" to "change available and verified for users." Include the work before and after the pipeline if it materially affects delivery or feedback.

Name important constraints: quality and safety expectations, security requirements, regulatory controls, service objectives, team boundaries, and which work types are in scope. Agree on these boundaries with the people who operate the stream.

### 2. Observe the actual work

Walk representative examples through the real workflow with practitioners. Use recent work items, pipeline runs, deployment records, traces, queue histories, incident timelines, and conversations with the people doing and receiving the work. Look at normal cases and meaningful exceptions, including failures and recovery.

For each step, capture only useful facts:

- Trigger, owner or responsible role, and entry/exit conditions
- Work performed and the information or decision it depends on
- Active work time, elapsed time, queue size or age, and variability where available
- Handoffs, wait states, retries, rejection paths, and rework
- Automation, tools, environments, and dependencies involved
- Quality checks, approval gates, failure signals, and recovery mechanisms

Distinguish observed facts from estimates, assumptions, and disagreements. Do not invent precise timings from a workshop when telemetry or records can establish them. If data is unavailable, mark the gap and decide whether measuring it is important to the next decision.

### 3. Draw current work and information flow

Show the sequence and relationships, not just a list of stages. Include how a request is prioritized and pulled into work, what blocks progress, how teams coordinate, and how results or failures are communicated. Draw alternative paths when they materially change time, risk, or outcome.

A conventional VSM often uses process boxes, inventory/queue markers, information-flow lines, and a timeline separating work time from total elapsed time. Use those symbols when they clarify the map; adapt or explain notation when software teams need to show branches, automated events, approvals, parallel work, or recovery. A familiar notation is less important than an honest, readable map.

Keep system boundaries visible. A ticket leaving a board, a job turning green, or a deployment completing is not necessarily the customer's value being delivered. Show when the outcome becomes usable, how it is verified, and how production or customer feedback returns to the people able to act on it.

### 4. Analyze the end-to-end flow

Follow work across the whole stream and ask:

- Where does work wait, accumulate, age, or get blocked?
- What causes handoffs, batching, repeated prioritization, or context switching?
- Where are defects discovered, and how far have they traveled before detection?
- Which decisions or controls delay work, and what risk do they control?
- Where does feedback arrive too late to guide the next decision?
- Does a local optimization create a queue or risk elsewhere?
- What evidence points to the current constraint, and what evidence could disprove that view?
- Who bears the cost of the delay, failure, or workaround?

Separate a visible symptom from its contributing conditions. "The test stage is slow" is a starting observation; investigate queueing, unstable tests, resource contention, oversized batches, environment availability, or unclear ownership before selecting a remedy.

### 5. Design a future state

Define what should improve for the customer and the people operating the stream. Design the smallest coherent future flow that addresses evidence-backed causes while retaining necessary quality, security, compliance, resilience, and recovery controls.

Possible design questions include:

- Can work be split into smaller, independently verifiable changes?
- Can a long queue or handoff be removed, clarified, or made pull-based?
- Can a check move earlier to provide faster feedback without losing later coverage?
- Can work be parallelized safely, or does parallelism create contention or coordination cost?
- Can a stage be automated reliably, with ownership and actionable failure signals?
- Should a phase or approval remain because it protects customers or controls a real risk?
- Can deployment be made more reversible through staged exposure, health checks, and rollback or mitigation?
- How will operators see stuck work and recover it safely?

Treat the future state as a hypothesis, not a promise. It should make intended changes, assumptions, and guardrails clear enough to test.

### 6. Turn the map into an improvement plan

Identify a small set of changes linked to causes on the map. For each, record an owner, expected effect, measure, guardrails, and review point. Sequence prerequisites and prefer reversible experiments where practical. Do not produce a long list of unowned ideas and call it a transformation plan.

After implementation, compare results with a baseline over representative work. Check whether end-to-end outcomes changed and whether quality, reliability, security, operational load, or user experience regressed. Update the map when the process changes and revisit it as new constraints emerge.

## Applying VSM to CI/CD and phased delivery

Map the path of a change from the point where work is ready to be acted on through production use and learning. A typical scope might include readiness and prioritization, implementation, review, build, automated tests, security and compliance checks, artifact publication, environment promotion, deployment, health verification, user exposure, and production feedback. Adapt this to the real delivery system; do not assume every repository has the same stages or that every stage belongs inside one pipeline.

For each stage, distinguish:

- **Active work** from time waiting to start or waiting on another team/system
- **Execution time** from queue time, provisioning time, and manual coordination
- **A successful technical step** from the customer outcome it is intended to enable
- **An automated check** from the actual risk it detects or control it enforces
- **Deployment** from release or exposure to users, when those are separate decisions
- **Routine promotion** from exception handling, rollback, and recovery

Use measures that match the question. Examples include change lead time, deployment frequency, WIP, queue age, stage duration and variability, rework, change failure rate, recovery time, test flakiness, and production outcome or service objective. Define event boundaries and pair flow measures with quality and reliability guardrails. No one metric proves a value stream is healthy.

For phased delivery, map each phase's entry and exit conditions, the evidence required to advance, the decision owner, the time spent waiting for a decision, the exposure or audience reached, and the health signal that would pause or reverse progression. Keep a phase when it controls meaningful risk or generates useful learning. Simplify phases whose purpose is unclear, duplicate, or unsupported by evidence—but do not remove a safeguard merely because it appears non-value-adding on the map.

A useful future-state design often makes feedback faster and failures smaller: short batches, repeatable automation, explicit promotion criteria, observable deployment health, staged exposure when appropriate, and a credible rollback or mitigation path. These are options, not a mandatory template; choose them based on the risk, reversibility, and architecture of the change.

## Measures and interpretation

Use measures to understand flow and test changes, not to rank or punish teams. Useful signals can include:

| Question | Possible signal |
|---|---|
| How long until value reaches the customer? | End-to-end lead time, with explicit start and finish events |
| Where is work waiting? | Queue age, WIP, time in state, and handoff delay |
| Is work flowing predictably? | Throughput, cycle-time distribution, blocked time, and variability |
| How much work must be repeated? | Rework rate, failed checks, reopened items, and change failure rate |
| Does delivery remain safe and useful? | Service objectives, incidents, recovery time, defect escape, and customer outcomes |
| Is a proposed change sustainable? | Operational load, support burden, security findings, and practitioner feedback |

Use distributions and representative work rather than averages alone. A lower average can hide a worse tail, failed edge cases, or work diverted outside the measurement boundary. Compare like with like, state uncertainty, and avoid using takt time or utilization targets mechanically for knowledge work with variable demand.

## Common failure modes

- **Mapping the prescribed process:** documenting policy instead of observing what people and systems actually do.
- **Pipeline-only scope:** optimizing CI/CD stages while ignoring intake, approvals, dependencies, release decisions, user adoption, and feedback.
- **Tool or architecture diagram in place of a flow map:** showing systems without showing the work, queues, decisions, and customer outcome.
- **Local optimization:** making one stage appear faster by transferring work or risk to another team or to production.
- **Treating all non-coding activity as waste:** overlooking review, testing, security, compliance, reliability, and operations that protect customers.
- **Removing buffers indiscriminately:** erasing capacity or time that absorbs real variation or supports safe recovery.
- **Overfitting the map to one notation:** spending more time choosing symbols than establishing accurate flow and boundaries.
- **False precision:** presenting estimates, stale dashboard values, or averages as authoritative end-to-end measurements.
- **One idealized happy path:** omitting blocked work, retries, rework, exceptions, rollback, and failure recovery.
- **Metric gaming:** shortening reported lead time by redefining start or finish events, splitting work artificially, or hiding unfinished work.
- **Blame-oriented diagnosis:** attributing delay to individual effort instead of examining system conditions and workload.
- **Map without action or ownership:** treating a workshop artifact as improvement when no testable changes follow.
- **Future state as mandate:** imposing a target workflow without practitioner input, risk analysis, or evidence that it can work.

## Review prompts

- Is the customer, desired outcome, and map boundary explicit?
- Does the map represent actual work validated by the people who do and receive it?
- Are queues, information flow, decisions, rework, failures, and recovery visible?
- Are measures defined with consistent event boundaries and evidence?
- Have we traced value to actual use or feedback rather than a pipeline milestone?
- Which controls are necessary, what risk do they address, and can they be made more effective or timely?
- Is the proposed constraint supported by evidence rather than appearance or utilization?
- Does the future state improve end-to-end value without shifting cost or risk downstream?
- Are changes small and testable, with owners, measures, guardrails, and a review point?
- How will the map stay current as the workflow and constraints change?

## References for deeper study

- Toyota, [Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/), overview of TPS and its principles.
- Mike Rother and John Shook, *Learning to See: Value Stream Mapping to Add Value and Eliminate Muda* (Lean Enterprise Institute, 1998), foundational practical treatment of current- and future-state mapping.
- Lean Enterprise Institute, [Value Stream Mapping](https://www.lean.org/lexicon-terms/value-stream-mapping/), overview of the method and its terminology.
- James P. Womack and Daniel T. Jones, *Lean Thinking: Banish Waste and Create Wealth in Your Corporation*, for the broader Lean context of value, flow, and value streams.
- Gene Kim, Kevin Behr, and George Spafford, *The DevOps Handbook*, for applying flow, feedback, and continuous improvement to technology value delivery.
