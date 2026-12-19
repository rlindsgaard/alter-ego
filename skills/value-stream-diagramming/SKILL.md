---
name: value-stream-diagramming
description: Use when the requested deliverable is to create, refine, or review a value-stream diagram that communicates customer outcome, work/information flow, queues, timing, controls, and feedback. Do not invoke for workflow analysis when no diagram is needed.
---

# Value Stream Diagramming

Use diagrams to help people understand, discuss, and improve a value stream. A useful diagram makes the customer outcome, scope, actual flow, delays, decisions, and feedback easier to see. It is not decoration, an exhaustive inventory of tools, or proof that the workflow works as drawn.

Value stream maps adapt the visual practices of Lean and the Toyota Production System to show how work and information flow together. This skill focuses on representing that flow clearly. For broader VSM principles and the mapping/improvement method, see [Value Stream Mapping](../value-stream-mapping/SKILL.md).

## Choose a diagram that answers the question

Choose the simplest view that supports the decision being made. A single diagram should not try to be a process map, system architecture, organization chart, project plan, and metrics dashboard at once.

| Need | Suitable view |
|---|---|
| Understand today's end-to-end flow, delays, queues, and rework | Current-state value stream map |
| Agree on a proposed flow and the experiments needed to reach it | Future-state value stream map, kept distinct from current state |
| Clarify who performs a step or owns a decision across teams | Swimlane or cross-functional process view, optionally paired with a VSM |
| Explain interactions and messages among software components | Sequence or interaction diagram, linked to rather than substituted for the VSM |
| Show deployment phases, exposure, checks, and pause/rollback decisions | Release progression or state-transition view, with a value-stream overview for end-to-end context |
| Explain systems, services, or environments and their connections | Architecture or deployment view, not a value stream map by itself |

Use a conventional VSM when the important question is how value flows and where it waits. Add a second diagram when role ownership, branching logic, or technical interactions need more detail. Keep a clear relationship between views and avoid duplicating a second source of truth.

## Define the diagram before drawing

Establish these details with the people who do and receive the work:

- **Purpose:** what question or decision the diagram supports.
- **Customer and value:** who receives the outcome and what counts as delivered value.
- **Scope:** explicit start and finish events, work type, and relevant exclusions.
- **State:** whether it depicts observed current state, proposed future state, or an explicitly labeled scenario.
- **Evidence:** which paths and timing are observed, estimated, assumed, or not yet known.
- **Audience and medium:** who must understand it and where it will be reviewed or maintained.

Use a title that includes the workflow and state (for example, "Current state: change request to verified production use"). Include a last-updated date or owner when the map needs ongoing maintenance. Do not silently generalize one representative work item into a universal process.

## What a VSM diagram should make visible

Include elements that explain flow or affect the decision; omit detail that does not.

- Customer demand or initiating event, and the delivered outcome.
- Work steps in the order they happen, including meaningful parallel paths.
- Handoffs, roles or accountable boundaries when they affect flow.
- Work-in-progress queues, blocked work, and meaningful wait states.
- Information flow: prioritization, scheduling, approvals, status, and feedback.
- Checks, gates, decisions, rework loops, failures, and recovery where they materially affect outcome or risk.
- A time view that distinguishes active processing from elapsed time and waiting.
- Important systems or automation only where they explain a boundary, dependency, delay, or control.

In software delivery, trace the work beyond "pipeline passed" or "deployed." Show release or user exposure when separate, verification that the service is healthy, and a route for production or customer feedback to influence future work.

## Use a consistent visual language

Use standard Lean VSM symbols when they are familiar and available to the audience. When using a custom, Mermaid, or whiteboard notation, define a small legend and apply it consistently. At minimum, distinguish:

- **Work step:** an activity or process that transforms or advances the work.
- **Queue or inventory:** work waiting between steps; label count, age, or state if known.
- **Information flow:** a request, signal, decision, or feedback path; distinguish it from work movement.
- **Decision or gate:** a condition for proceeding, pausing, rejecting, or rolling back.
- **Rework or recovery:** a loop or alternate path, not a footnote when it changes the flow.
- **Timing:** active work, waiting, and end-to-end elapsed time, with units and definitions.

Use labels, line styles, and shapes—not color alone—to encode meaning. Keep text readable, use directional arrows consistently, label important conditions on branches, and avoid crossing lines where a small layout change can clarify the flow. Do not let style imply certainty that the underlying evidence does not support.

For diagrams with several dimensions, use clear layers or companion views: for example, work flow on the main path, information flow on separate arrows, and timing in a small aligned table. Avoid encoding every metric, owner, tool, risk, and policy as a different color or icon.

## Represent time and evidence honestly

Keep a timeline or stage table aligned with the depicted process. For each stage, show the measure only if it is useful and defined: active processing time, elapsed time, queue/wait time, WIP, variability, or defect/rework signal. State units and event boundaries, and mark missing data rather than filling it with plausible-looking numbers.

Do not add stage durations into a single lead-time total if work overlaps, runs in parallel, or the measurements use incompatible boundaries. Mark totals as measured or estimated and explain the calculation. Prefer distributions or ranges when variation matters; a single average can hide aged work and long-tail delays.

Use simple evidence labels, such as `observed`, `estimated`, `assumption`, and `unknown`, or explain equivalent notation in the legend. Keep illustrative examples explicitly marked as examples. Separate an actual-state map from a target-state proposal; use paired diagrams or a clearly labeled overlay rather than presenting a desired path as current reality.

## Diagramming CI/CD and phased delivery

When visualizing a software delivery stream:

- Draw the path from a defined ready-to-work or request event through production use and learning, not only the CI job graph.
- Show queues and external waits separately from automated execution time.
- Mark review, security, compliance, and test controls by their purpose or decision, not just as generic "approval" boxes.
- Distinguish a build artifact moving through environments from a change being released or exposed to users.
- For phased rollout, show phase entry criteria, evidence to advance, decision owner, health signals, and stop/pause/rollback route.
- Make failure, retry, and recovery paths legible without letting them overwhelm the primary flow.
- Show dependencies and handoffs between teams or systems when they create meaningful waiting or coordination.
- Include feedback from production or users where it informs prioritization, fixes, or the next change.

Do not imply that every project has the same stages or that every stage should be automated, removed, or merged. Show which safeguards are intentional and what risk they address. A diagram should expose the trade-off for discussion, not make the decision by visual omission.

## A practical diagramming workflow

1. **Frame the question.** Agree on customer, value, scope, audience, and whether the diagram is current state or proposed state.
2. **Collect evidence.** Follow representative work through real records, telemetry, deployed behavior, and practitioner walkthroughs. Capture exceptions and recovery when they matter.
3. **Sketch the backbone.** Draw start, major work steps, waits, and finish before adding details. Confirm the ordering with practitioners.
4. **Add information and control flow.** Show how demand, priorities, decisions, checks, releases, and feedback move through the stream.
5. **Add timing and uncertainty.** Align stage measures to the map, define units and boundaries, and mark unknown or estimated values.
6. **Simplify and validate.** Remove irrelevant systems detail, check direction and branches, and walk a real example through the map with people from upstream, downstream, and operations.
7. **Use it to decide.** Identify the bottleneck, risk, or unanswered question the picture reveals; link proposed experiments to specific parts of the map.
8. **Maintain it.** Keep an editable source, owner, and update trigger. Revise it when the real process changes or evidence invalidates the picture.

For collaborative workshops, begin with a shared rough sketch and resolve disagreement against observed examples. Do not spend the workshop polishing symbols or treating the map as a performance evaluation of individuals or teams.

## Mermaid as a maintainable text format

Mermaid flowcharts can work well for lightweight, version-controlled VSMs when a renderer is available and the audience can read the result. They are not a full Lean VSM notation: represent specialized symbols with a legend, and use an adjacent table for stage timing and evidence. Keep diagrams small enough to render and review comfortably.

Use solid arrows for work movement and a distinct dashed style for information flow, then define those conventions in a legend. Label queues, branches, and control purposes in plain language. Avoid relying on color for meaning or assuming every Markdown viewer renders Mermaid.

The following is a structural template, not measured data or a recommended pipeline:

```mermaid
flowchart LR
    demand["Customer need / ready work"]
    intake["Prioritize and prepare"]
    q1["Queue: measure WIP / age"]
    implement["Implement and review"]
    build["Build and validate"]
    gate{"Promotion criteria met?"}
    deploy["Deploy to limited exposure"]
    verify["Verify service health"]
    outcome["Available to intended users"]
    feedback["Production / user feedback"]
    rework["Investigate and correct"]

    demand --> intake --> q1 --> implement --> build --> gate
    gate -->|yes| deploy --> verify --> outcome
    gate -->|no| rework --> implement
    verify -->|unhealthy| rework
    outcome -. "signals and learning" .-> feedback
    feedback -. "priorities and evidence" .-> intake
```

In a real map, replace generic stages with observed names, mark current or future state, define the meaning of each arrow, and add verified measures outside the diagram. Keep the primary path flowing in one direction where possible; use explicit feedback or rework loops only where they occur.

## Common diagramming failures

- **Happy-path-only picture:** hides queues, exceptions, rework, failed checks, and rollback.
- **Architecture map labeled as VSM:** shows services and integrations but not customer value, work state, ownership, or waiting.
- **Pipeline graph labeled as end-to-end delivery:** stops at a green job or deployment instead of verified customer use and feedback.
- **Current/future-state blur:** mixes observed steps and aspirational changes without identifying which is which.
- **Missing information flow:** shows work moving but omits who prioritizes, approves, signals readiness, or learns from outcomes.
- **False precision:** displays estimated or stale timings as facts or sums overlapping stages incorrectly.
- **Legend overload:** uses too many colors and symbols, or makes meaning depend on color alone.
- **Unbounded detail:** includes every tool, ticket field, team member, or technical operation until the key flow disappears.
- **Unlabeled boundaries:** omits customer, start/finish events, exclusions, owner, or date, making the map easy to misinterpret.
- **Static artifact:** leaves an outdated diagram in a wiki after the workflow changes, without an owner or validation trigger.
- **Decorative future state:** draws an ideal process without identifying evidence, assumptions, controls, or experiments needed to reach it.

## Review checklist

- Can the intended audience identify the customer outcome, scope, and map state quickly?
- Does the map depict actual work and distinguish facts from assumptions?
- Are work flow, information flow, queues, handoffs, decisions, and relevant rework visible?
- Do arrows, shapes, labels, and legend use a consistent, accessible visual grammar?
- Are active time, waiting, and lead time clearly distinguished and measured at defined boundaries?
- Does the flow continue to user exposure, outcome verification, and feedback where relevant?
- Are phases, gates, stop conditions, and recovery paths represented without hiding their purpose?
- Is the diagram readable at its intended size and understandable without author narration?
- Is there a maintained editable source and a clear way to keep the picture current?

## References for deeper study

- Mike Rother and John Shook, *Learning to See: Value Stream Mapping to Add Value and Eliminate Muda* (Lean Enterprise Institute, 1998), practical symbols and current-/future-state maps.
- Lean Enterprise Institute, [Value Stream Mapping](https://www.lean.org/lexicon-terms/value-stream-mapping/), terminology and mapping overview.
- Toyota, [Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/), the production-system context from which Lean flow practices developed.
- Mermaid, [Flowcharts](https://mermaid.js.org/syntax/flowchart.html), syntax reference for text-based flow diagrams.
