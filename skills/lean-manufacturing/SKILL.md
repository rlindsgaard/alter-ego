---
name: lean-manufacturing
description: Use Lean and the Toyota Way when diagnosing or improving end-to-end value flow, system-level software delivery, asynchronous work, or user-visible performance. Ground changes in observed evidence and safe experiments; a mention of CI/CD or optimization alone is not sufficient.
---

# Lean Manufacturing and the Toyota Way

Use Lean as a way to understand and improve a value-delivery system, not as a bag of factory metaphors or a mandate to keep every resource busy. Apply the thinking to software systems and the work around them: find what customers need, make the whole path of value visible, expose obstacles, improve safely, and learn from the result.

Lean is not synonymous with cost cutting, headcount reduction, maximizing utilization, or removing every buffer. An activity, control, or buffer is not waste just because it does not directly produce a feature: it may be necessary for safety, security, reliability, quality, compliance, or resilience. Improve the system without shifting hidden costs or risk onto users, operators, teammates, or downstream teams.

## Philosophy and values

### Start with value and the whole system

- Define value from the point of view of the customer or user of the service. State the outcome, quality, timeliness, and constraints that matter.
- Follow work from request or change through delivery to actual use and feedback. Optimize the end-to-end system, not a local team, stage, service, or utilization percentage.
- Distinguish value-creating work from necessary supporting work and avoidable friction. Do not equate "not feature code" with waste.
- Treat time, quality, reliability, safety, and the effort imposed on people as part of the outcome.

### Respect for people

- Treat the people doing and operating the work as experts in its actual conditions. Involve them in diagnosis and improvement.
- Improve processes and interfaces rather than blaming individuals for predictable system failures.
- Make problems safe to surface. Do not punish teams for exposing defects, delays, or capacity limits.
- Develop capability and shared understanding; do not use Lean as a pretext for extracting more output from the same people.
- Consider suppliers, dependent teams, and operators as partners in the value stream.

### Continuous improvement and learning

- Prefer small, reversible, observable experiments over large changes based on untested assumptions.
- Go and see the real work and system (genchi genbutsu): inspect traces, queues, incidents, deployment steps, and user experience rather than relying only on reports or architecture diagrams.
- Ask why repeatedly to find contributing system conditions. Root-cause analysis is not a ritual, and "human error" is not a sufficient explanation.
- Make the current best-known method explicit, learn from deviations, and revise the standard when evidence supports a better method.
- Reflect after changes and incidents; preserve learning in tests, automation, runbooks, design constraints, or other durable system improvements.

## Lean and the Toyota Way

Lean commonly describes five connected ideas: define value, understand the value stream, enable flow, let downstream demand pull work, and pursue continuous improvement. The Toyota Production System (TPS) is one influential system behind Lean. Its two commonly described pillars are:

- **Just-in-Time:** make and move only what is needed, when it is needed, in the amount needed. In software, this is a prompt for flow, small batches, and demand-aware work--not a command to eliminate all queues or capacity buffers.
- **Jidoka:** build quality into the process; make abnormal conditions visible and stop or contain work at the appropriate boundary so defects do not propagate. In software, use validation, clear failure signals, isolation, and safe rollback--not indiscriminate global shutdowns.

The Toyota Way expresses this through long-term thinking and respect for people, supported by continuous improvement. The familiar 14-principle formulation in *The Toyota Way* includes long-term philosophy; continuous flow; pull; workload leveling (heijunka); built-in quality; standardized work; visual control; reliable, tested technology; leaders who understand the work; capable teams; respect for partners; going to see; thoughtful consensus-building followed by decisive implementation (nemawashi); and reflection and continuous learning. Treat these as mutually supporting principles, not a checklist to apply mechanically.

Two related concepts help diagnose system conditions:

- **Muda:** avoidable effort that does not create value and can be removed without harming required outcomes.
- **Mura and muri:** unevenness and overburden. They often create waste and fragility; reduce their causes rather than asking people or systems to absorb them indefinitely.

The familiar eight waste categories are defects, overproduction, waiting, unused talent, transportation, inventory, motion, and extra processing. Use them as prompts for investigation, not labels to attach to people or activities.

## Technical application

### CI/CD and software delivery

Treat a code change as work flowing from idea to production and learning:

1. Define the customer outcome and the delivery/quality constraints.
2. Map the real path: discovery, review, build, tests, approvals, deployment, verification, and feedback. Record queues, handoffs, rework, and failure points.
3. Find the constraint in the whole path. Measure elapsed time and wait time by stage; do not optimize a fast stage while work piles up elsewhere.
4. Reduce batch size and limit work in progress where this safely shortens feedback and makes problems easier to isolate. Prefer frequent integration and small, independently verifiable changes when the architecture and risk allow it.
5. Pull work based on downstream capacity and priority. Make blocked work and queue age visible; avoid starting more work simply because a person or runner appears idle.
6. Build quality into the pipeline. Put fast, high-signal checks early; use later, broader checks for risks they uniquely detect. Make failures attributable and actionable, and stop promotion of a change that violates its release contract.
7. Deploy with appropriate safety mechanisms: staged rollout, health checks, observability, and rollback or mitigation. Use them in proportion to impact and reversibility.
8. Review actual outcomes after delivery. Feed production evidence and user feedback into the next improvement.

Do not treat every approval, test, or security check as waste. Determine what risk it controls, whether it is duplicated or poorly timed, and how to make it faster and more informative without weakening the required control.

### Event-based and asynchronous systems

Use flow thinking to reason about producers, brokers, consumers, and downstream effects:

- Make event ownership, contracts, delivery guarantees, ordering assumptions, and failure behavior explicit.
- Observe end-to-end event age and processing latency, queue depth and age, throughput, retries, duplicates, dead-letter volume, and consumer capacity. A growing or aging backlog is inventory and a signal to investigate.
- Apply backpressure, bounded concurrency, admission control, or consumer-side pull where appropriate. Ensure overload becomes visible rather than turning into unbounded queues, memory pressure, and delayed failures.
- Use idempotent handlers and explicit retry limits. Make poison messages, exhausted retries, and dead-letter work visible and recoverable; do not silently discard or endlessly reprocess them.
- Keep buffers where they absorb real variability or protect availability. Size and monitor them deliberately; a zero-length queue is not the goal.
- Minimize unnecessary handoffs, transformations, and duplicated work, while preserving isolation, auditability, durability, and replay requirements.
- Trace representative events across boundaries. Diagnose at the actual point of delay or failure rather than attributing all latency to the broker or the slowest-looking component.

The pull analogy has limits: event systems often push notifications or messages. Lean intent is demand-aware flow with controlled work in progress and visible overload, not forcing every architecture into a literal pull protocol.

### Performance debugging and optimization

Use Lean to improve the user-visible service, not to maximize a local metric:

1. Define the affected user journey and its service objective, workload, and constraints.
2. Establish a representative baseline before changing the system. Capture latency distributions (including tail latency), throughput, errors, resource use, and cost as relevant.
3. Follow a real request or workload end to end. Use profiling, tracing, logs, and queue measurements to locate the constraint and distinguish service time from waiting time.
4. State a testable hypothesis about the dominant cause. Change one meaningful factor at a time when practical.
5. Test against the same workload and environment, checking both the target measure and guardrails such as correctness, error rate, tail latency, resource headroom, and cost.
6. Keep the change only when evidence shows a useful system-level improvement. Document the result and retain a regression guard when it is stable and valuable.

Do not optimize a component merely because it is busy or easy to benchmark. High utilization can increase queueing and tail latency; reserve capacity may be necessary for bursts and failure recovery. For stable systems, Little's Law (`work in progress = throughput * cycle time`) can help connect queue size and delay, but it is a relationship, not a target or proof of root cause. Avoid improving averages while degrading tails or moving work and cost downstream.

## Improvement method

For design, implementation, review, or operations work:

1. **Name the value:** who benefits, what outcome matters, and what must not regress?
2. **See the current state:** map the path and boundaries; gather direct evidence from people, tests, telemetry, and production behavior.
3. **Make flow visible:** identify work in progress, queues, handoffs, rework, defects, and variation.
4. **Choose the constraint:** identify the largest evidence-backed obstacle to end-to-end value, not just the most visible symptom.
5. **Form a hypothesis:** explain the suspected mechanism, expected change, and guardrails.
6. **Run a safe experiment:** make a small change with a baseline, owner, observation window, and rollback or containment plan appropriate to the risk.
7. **Check the result:** compare outcomes and guardrails; distinguish correlation from evidence and report inconclusive results honestly.
8. **Standardize and share learning:** automate or document the improved method when justified, then continue observing for new constraints.

Use measures to learn, not to rank or punish teams. Useful signals can include lead time, cycle time, queue age, work in progress, rework, deployment and recovery outcomes, production quality, service objectives, and customer outcomes. Choose a small set that reflects the system under study; pair speed measures with quality and reliability guardrails to discourage gaming.

## Review prompts

- What is the customer value, and how will we know it improved?
- Have we examined the real end-to-end path rather than a local proxy?
- Where is work waiting, accumulating, failing, or being repeated?
- What evidence identifies the constraint and its contributing conditions?
- Are we addressing a process/system condition without blaming people?
- Does this remove avoidable waste while retaining necessary quality, security, safety, and resilience controls?
- Is work in progress or demand exceeding downstream capacity? Is any buffer intentional and observable?
- What is the smallest safe experiment, and what result would disprove the hypothesis?
- What guardrails could reveal that the apparent improvement shifted cost or risk elsewhere?
- How will the learning become part of the durable system, and when will we revisit it?

## References for deeper study

- Toyota, [Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/).
- Toyota, [Toyota Way 2020](https://global.toyota/en/company/vision-and-philosophy/toyota-way/).
- James P. Womack and Daniel T. Jones, *Lean Thinking: Banish Waste and Create Wealth in Your Corporation*.
- Jeffrey K. Liker, *The Toyota Way: 14 Management Principles from the World's Greatest Manufacturer*.
- Taiichi Ohno, *Toyota Production System: Beyond Large-Scale Production*.