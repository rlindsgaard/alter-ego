---
name: c4-programming
description: Use the C4 model when a task needs to explain or compare software structure, runtime boundaries, dependencies, or deployment views for architecture design/review, onboarding, or maintained architecture documentation. Choose a view for a specific architecture question rather than using C4 for general technical documentation.
---

# C4 Programming

Use the C4 model to make software architecture understandable at different levels of abstraction. C4 is an **abstraction-first** way to structure diagrams and technical documentation, not a diagram-drawing standard, a microservice template, or a substitute for decisions about requirements and quality attributes.

The result should be a model that answers questions: **Who uses the system? What are the major deployable units? How are responsibilities divided? How do important requests and failures flow? Where do data and trust boundaries sit?**

Start from evidence in the codebase and operating environment, not from a preferred architecture. Present uncertainty explicitly and avoid inventing components, integrations, or ownership.

## Origin and meaning

Simon Brown developed C4 between approximately 2006 and 2011 as a response to imprecise, inconsistent UML-heavy architecture pictures. He later popularized it through talks, workshops, articles, and the C4 model. The name describes four core levels:

1. **Context:** the system as a whole and the people, external systems, and dependencies around it.
2. **Containers:** the major runtime/application units and data stores in the system.
3. **Components:** the coarse-grained responsibilities and interfaces inside a container.
4. **Code:** implementation details such as classes or functions, usually only for a small, high-risk area.

C4 draws practical ideas from UML, 4+1 architectural views, and software architecture documentation, but it deliberately uses fewer, simpler abstractions. Its main contribution is **abstraction by level and audience**, with a small, consistent visual vocabulary.

Modern C4 practice also uses supplementing views:

- **Dynamic diagrams** show an important scenario or interaction.
- **Deployment diagrams** show infrastructure, environments, nodes, instances, and network/runtime relationships.
- **Landscape or enterprise diagrams** show several systems and organizational scope.

These are C4-compatible views, not an additional core C4 level that every system must document.

## The C4 hierarchy

### 1. System context

Answer: "What is this software, who uses it, and what else does it depend on?"

Include:

- The software system or product in scope
- Human users or roles
- Neighboring systems, SaaS products, identity providers, devices, queues, and external organizations where they interact through software
- Purposeful relationships with the system

Do not put internal containers here. Do not decompose every external service. Only show external elements needed to explain the system's boundaries and primary dependencies.

### 2. Container

In C4, a **container** is a separately runnable or deployable unit, or a separately stored data/data-store boundary. It may be:

- A web application
- A server or API process
- A mobile application
- A desktop application
- A serverless function or function group
- A database, object store, queue, cache, or stream
- A batch job or worker

"Container" does not mean Docker container. Runtime process boundaries and meaningful data storage boundaries matter more than deployment packaging.

For each container, distinguish:

- Responsibility and primary user or caller
- Technology/implementation choice where it is useful
- Communication protocol or mechanism
- State owned or durably stored
- Trust, network, and failure boundary

Avoid showing every repository, package, library, pod, or Kubernetes object unless the container view is specifically about deployment or operations.

### 3. Component

The component level is inside one named container. A component is a cohesive, meaningful group of code with a clear responsibility and interface. It may be a module, package, service within a process, or architectural slice.

Useful component boundaries come from:

- Independent reasons to change
- Domain or use-case responsibilities
- Security and authorization
- Consistency and transaction ownership
- Concurrency or asynchronous work
- Direct coupling to external systems

Do not create component diagrams that merely mirror folders or package names. A package diagram is useful only when it reveals real responsibilities and dependencies.

Component diagrams are often most valuable for a core application container, a high-risk integration, or a complex business workflow. Skip them when a container is small or the code structure is obvious.

### 4. Code

Use code-level diagrams only when a class or function-level detail genuinely helps a small audience. Sequence diagrams and class diagrams are often clearer and more maintainable than a code-level C4 diagram.

C4 code diagrams should not become an attempt to render every class or field. Prefer unit tests, source links, and implementation documentation for stable low-level detail.

## Supplementary views

Use the smallest set of views needed for the decision:

| View | Use it when |
|---|---|
| System context | Defining scope, actors, external dependencies, and ownership |
| Container | Comparing deployables, data ownership, technologies, protocols, and runtime boundaries |
| Component | Explaining responsibilities or integration inside one container |
| Dynamic | Showing a representative sequence, approval, event, or failure/retry flow |
| Deployment | Explaining environments, infrastructure, network zones, replicas, and physical placement |
| Landscape | Reviewing many systems owned by a product, department, or organization |

For user-facing workflows, combine C4 with a sequence or flow diagram when the relationship lines alone do not explain ordering and branching.

## When to use C4

Use C4 for:

- Greenfield system design at the context and container levels
- Architecture review and ADR support
- Refactoring or decomposition proposals
- Production incident reviews that need a correct service boundary view
- Developer onboarding and team handoffs
- Proposals that compare build, buy, split, merge, or replace options
- Living architecture documentation alongside source code

Do not use C4 to replace:

- Requirements or user journeys
- Process/value-stream maps
- API or data schemas
- Threat models
- Capacity and performance models
- Deployment and operations runbooks
- Architecture decision records

Use a decision record for **why**; use C4 for **what/where/how the software is structured**.

## A practical C4 workflow

### 1. Establish scope and audience

State:

- The software system or container in scope
- The intended audience
- The question the diagram must answer
- In-scope environments and time period
- What is external versus internal
- What is fact, inference, or unknown

Choose one primary question per diagram. A context diagram should not become a deployment map, and a container diagram should not become an integration catalog.

### 2. Find evidence

Prefer observable sources:

- Production and local deployment manifests
- Repository and build boundaries
- Network and service configuration
- OpenAPI, GraphQL, gRPC, event, or message schemas
- Database ownership and migration configuration
- Infrastructure-as-code
- Traces and dependency maps
- Runtime inventories
- ADRs and system documentation
- Interviews with teams that own or operate the system

Mark the origin of uncertain facts. A drawing is not evidence merely because it is in a slide deck.

### 3. Identify boundaries

Name the system, containers, components, and external actors separately. Test each boundary:

- Is it runnable, deployable, or a durable data/store boundary?
- Is ownership or responsibility unambiguous?
- Does it represent a trust or network boundary?
- What independent change or failure does it isolate?
- How would a reader interact with or operate it?

Boundary names should describe **roles and responsibilities**, not implementation accidents. Prefer "Payment API" to "Java Service 3" and "Identity Provider" to "Vendor X Instance" unless vendor/technology is the decision being discussed.

### 4. Model relationships

For each relationship, state meaningful intent:

- "Authenticates with"
- "Publishes order events to"
- "Reads customer profile from"
- "Sends signed webhooks to"

Avoid unlabeled arrows. Include protocol or method only when it clarifies a decision:

- HTTPS/REST
- gRPC
- JDBC
- AMQP
- Kafka events
- Browser/JavaScript

Do not hide a business relationship behind a generic "uses" label when direction and purpose are important.

### 5. Choose the view and notation

Keep the notation visually consistent:

- Person/role
- Software system
- Container
- Component
- External system
- Infrastructure node or deployment element
- Relationship

Prefer C4 shapes and colors that clearly differ by element kind and boundary. Include a legend only when it adds needed information; do not use a legend to rescue ambiguous shapes.

For each node, a useful short card is:

- Name
- Type
- Responsibility in one sentence
- Technology, where decision-relevant
- Optional owner

For containers and components, avoid stuffing data, API fields, scalability numbers, and operational details into the box. Put that detail in a linked document or a view designed for it.

### 6. Add only necessary detail

As a default:

- Context diagrams: at most several people/roles and several external systems
- Container diagrams: major runtime units and stores, usually no implementation internals
- Component diagrams: one container and its meaningful components
- Deployment diagrams: environments and nodes needed to explain placement or trust

For a large system, split it into multiple scoped C4 views. Multiple honest diagrams are better than one unreadable "enterprise architecture" diagram.

### 7. Validate and maintain

Review with:

- A system owner
- A representative user or client team
- A team that operates/deploys the system
- A security or platform specialist for trust/deployment claims

Walk representative flows across the diagram. Ask whether a boundary owns the right data and behavior, whether arrows reflect real dependencies, and whether labels match the code and operational evidence.

Treat diagrams as potentially stale. Prefer source-controlled, generated, or reviewable formats for important architecture views. Link diagrams to the repositories and decisions that establish their source of truth.

## Diagram-as-code choices

The C4 model is independent of tooling. Choose tooling by review, consistency, automation, and audience—not by which notation looks more fashionable.

| Tool/framework | Best for | Tradeoffs |
|---|---|---|
| **Structurizr DSL / Structurizr tooling** | A single software model with many C4 views, structural consistency, and architecture-as-code | Adds a DSL and workspace/repository conventions; more setup than a quick illustration |
| **Mermaid C4** | Diagrams embedded in Markdown, documentation sites, issues, and repositories | Rendering and C4 support vary by host/version; good for simple views, weaker for complex layouts and model governance |
| **C4-PlantUML** | Source-controlled UML/PlantUML documents, published engineering docs, and broad PlantUML ecosystem support | Community library conventions and remote includes require stable review; layout can need tuning |
| **LikeC4** | Architecture-as-code with C4-oriented modeling, live views, and interactive documentation | DSL and tooling-specific concepts require adoption and build integration |
| **draw.io / diagrams.net** | Editable diagrams for workshops, one-off proposals, and hybrid documentation | Easy to diverge from code and difficult to validate; use source-controlled XML and a clear ownership process |
| **Generic Mermaid / PlantUML / Graphviz** | Existing documentation pipelines and diagrams that need flowcharts, sequences, or custom infrastructure shapes | C4 semantics are conventions rather than built-in model guarantees |
| **ArchiMate** | Enterprise architecture, capabilities, strategy, motivation, applications, technology, and cross-organizational mapping | Not a one-to-one replacement for C4 software/container/component abstractions |
| **UML** | Detailed behavioral, structural, and implementation views | Less abstraction-first and often too detailed for high-level architecture audiences |

Do not mix tools in one view unless the output format requires it. A stable source of truth and a repeatable build/export pipeline are more important than a perfect rendering.

### Structurizr DSL

Use Structurizr when multiple views should come from one explicit model. Define people, systems, containers, components, relationships, and views in a source-controlled workspace.

```structurizr
workspace "Internet Banking" "Example C4 model" {
    model {
        customer = person "Personal Banking Customer"

        bankingSystem = softwareSystem "Internet Banking System" {
            web = container "Web Application" "Delivers the web UI" "JavaScript"
            api = container "API Application" "Provides banking operations" "Java"
            database = container "Database" "Stores customer data" "Relational database"
        }

        customer -> web "Visits using"
        web -> api "Makes API calls to"
        api -> database "Reads from and writes to"
    }

    views {
        systemContext bankingSystem "SystemContext" {
            include *
            autoLayout
        }

        container bankingSystem "Containers" {
            include *
            autoLayout
        }

        styles {
            element "Software System" {
                background #1168bd
                color #ffffff
            }
        }
    }
}
```

Prefer one workspace for one coherent system portfolio. Extract scripts or CI builds only after the model is stable enough to justify the maintenance.

### Mermaid C4

Use Mermaid when diagrams must remain close to Markdown and the target renderer supports C4 diagram syntax. Give nodes and relationships the names that appear in the rest of the documentation.

```mermaid
C4Context
    title Personal Banking - System Context

    Person(customer, "Customer", "Uses internet banking")
    System(bank, "Internet Banking", "Provides account and payment capabilities")
    System_Ext(mail, "Email System", "Delivers notifications")

    Rel(customer, bank, "Uses")
    Rel(bank, mail, "Sends notifications using")
```

Use Mermaid container/component variants for deeper views, but verify exact syntax and supported features against the project's pinned Mermaid version.

### C4-PlantUML

Use C4-PlantUML when the repository already publishes PlantUML or the team wants familiar PlantUML tooling.

```plantuml
@startuml
!include <C4/C4_Context>

Person(customer, "Customer", "Uses internet banking")
System(bank, "Internet Banking", "Provides account and payment capabilities")
System_Ext(mail, "Email System", "Delivers notifications")

Rel(customer, bank, "Uses")
Rel(bank, mail, "Sends notifications using")
@enduml
```

Pin the library version or use a locally vendored include for reproducible builds.

### draw.io

Use draw.io for an explicit visual edit and quick collaboration. Keep the source file in version control and add an exported SVG/PNG or a generated preview for documentation consumers. If C4 becomes long-lived, mirror the most important nodes and relationships in a model rather than relying only on shape position.

## Dynamic and deployment views

### Dynamic view

Show a meaningful numbered scenario from trigger to outcome. Use it for:

- Authentication and authorization
- A state-changing workflow
- Event publication and consumption
- A retry or compensation path
- A distributed transaction or asynchronous handoff

Number relationships in execution order and include success plus one meaningful failure path. The view should explain **timing and responsibility**, not merely restate the container diagram.

### Deployment view

Show runtime instances and infrastructure only when the question is placement or operation:

- Which region/cluster/host runs what
- Which network zone or trust boundary is crossed
- Which identity or secret mechanism applies
- Where state is stored
- How replicas, queues, gateways, load balancers, and DNS connect
- What failure or isolation boundary is represented

Deployment and runtime topology change more often than the logical container model. Keep these views closer to infrastructure-as-code and CI so they do not become aspirational snapshots.

## Quality checklist

Before finishing a C4 package, ask:

- Does the package state its scope and audience?
- Is each view at one level of abstraction?
- Does every element represent a real system, container, component, person, or infrastructure node?
- Is each relationship necessary and directional?
- Are relationship labels specific enough to convey purpose?
- Does container terminology mean runnable/deployable units or durable stores, not repositories or Docker packaging?
- Are components responsibilities, not folder mirrors?
- Are external dependencies truly external and not hidden internal components?
- Are trust, network, data, and failure boundaries accurate?
- Is technology named only when useful to the audience?
- Are unverified facts labeled as assumptions or unknowns?
- Can a reader validate the diagram from source, schemas, infrastructure, or operational evidence?
- Is there a maintenance owner or source-controlled generation process?

## Common failure modes

- **Too much detail:** every package and class appears in a context or container diagram.
- **Too little detail:** all containers are collapsed into one generic application box.
- **UML substitution:** diagram syntax replaces clear abstraction and purpose.
- **Repository-based containers:** source repositories are shown instead of runtime units or data boundaries.
- **Docker confusion:** "container" is interpreted only as Docker or Kubernetes.
- **Pretty but false architecture:** the diagram reflects intended structure rather than running and maintained systems.
- **Unidirectional service soup:** relationships omit purpose and become a dense dependency graph.
- **Technology-first naming:** technical implementation labels obscure responsibilities.
- **Missing external systems:** important identity, payment, mail, data, or SaaS dependencies disappear.
- **Diagram-only documentation:** no ownership, source, generation process, or review mechanism exists.
- **Component-folder mirroring:** diagrams describe package structure without meaningful responsibilities or change boundaries.
- **Deployment conflation:** logical containers are replaced by instances or infrastructure and lose architectural meaning.
- **Lifecycle neglect:** diagrams remain unchanged through service splits, ownership changes, and infrastructure migration.

## Review prompts

- What decision should this diagram support?
- Which abstraction level is appropriate for that decision?
- What evidence establishes each element and relationship?
- Which important system, store, actor, or dependency is missing?
- What is the smallest view that makes the decision clear?
- Which relationships have ambiguous or missing purpose?
- Which boundaries represent real trust, data, runtime, ownership, or deployment concerns?
- What is explicitly unknown or unvalidated?
- Who can review and maintain this view?
- Would a new team member understand the system from this package alone, with linked detail for deeper needs?

## Sources and further reading

- Simon Brown, [The C4 model for visualising software architecture](https://c4model.com/).
- Simon Brown, [C4 diagrams and notation](https://c4model.com/diagrams).
- Structurizr, [Structurizr DSL](https://docs.structurizr.com/dsl).
- Structurizr, [Workspace model and views](https://docs.structurizr.com/workspaces).
- Mermaid, [C4 diagrams](https://mermaid.js.org/syntax/c4.html).
- PlantUML, [C4-PlantUML integration](https://plantuml.com/c4).
- C4-PlantUML, [GitHub project](https://github.com/plantuml-stdlib/C4-PlantUML).
- LikeC4, [Project and documentation](https://github.com/likec4/likec4).
- draw.io, [diagrams.net](https://www.diagrams.net/).
- The Open Group, [ArchiMate](https://www.opengroup.org/archimate-forum/archimate-overview).
- Philippe Kruchten, *The 4+1 View Model of Software Architecture*, IEEE Software (1995).
