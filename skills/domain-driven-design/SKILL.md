---
name: domain-driven-design
description: Use Domain-Driven Design to discover business language, rules, ownership, and model boundaries when domain complexity or changing business behavior drives design decisions. Prefer simpler structures for straightforward CRUD, thin integrations, or primarily technical complexity.
---

# Domain-Driven Design

Use Domain-Driven Design (DDD) to make software models useful expressions of the business domain. Start with the problem, language, and rules of the people doing the work; use that understanding to shape software boundaries and implementation. DDD is a way of thinking and a set of modeling practices, not a required architecture, framework, or list of patterns.

## Origin and meaning

Eric Evans gave the approach its enduring name and systematic treatment in *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003). The book grew out of the challenge of building software for complex business domains and the observation that teams need a shared, evolving model to keep software aligned with that domain. DDD draws on earlier object-oriented analysis and design, modeling, and iterative software-development practice; it is not a claim that domain modeling began with Evans or that he invented every underlying idea.

The name describes the central emphasis: make the **domain**—the subject area and the business behavior the software exists to support—central to design. A **model** is a selective, useful abstraction of that domain, not a complete copy of reality. **Design** is the continuing work of connecting that model to a software structure that can express and change its rules safely.

DDD is most valuable where domain knowledge is complex, important, and changing, and where misunderstandings cause costly defects. It is not automatically worthwhile for a straightforward CRUD application, a thin integration, or a problem whose complexity is mostly technical. Use simpler structures when they fit.

## Core concepts

### Domain and subdomains

- The **domain** is the business or problem area being addressed.
- A **subdomain** is a coherent part of that problem space. Classify subdomains as **core** (a source of competitive or strategic differentiation), **supporting** (specific to the business but not its differentiator), or **generic** (common capability that may be bought, reused, or delegated).
- Treat these classifications as strategic hypotheses, not permanent labels. Revisit them as business priorities change.
- A **solution space** is the software model and system boundaries designed to address selected parts of the problem space. A subdomain and a software component are related design concerns, not necessarily a one-to-one mapping.

Spend the greatest modeling and engineering effort on the core domain. Do not build elaborate bespoke models for generic capabilities unless a real business need warrants it.

### Ubiquitous language

Develop a precise, shared language with domain experts and the delivery team. Use it in conversations, examples, documentation, tests, model names, and code where it helps make domain intent visible.

- Ask what a term means in a particular business process and which rules it implies.
- Use concrete scenarios to uncover disagreements and exceptions.
- Prefer domain language to generic technical names when it expresses real business intent.
- Do not force one vocabulary across areas where a term has different meanings. Record and clarify those differences at the relevant boundaries.
- Keep the language alive: update the model and code when understanding changes, and use confusing names or repeated translation as signals to investigate.

A glossary alone is not a ubiquitous language. Shared language is useful when it influences the model and day-to-day design decisions.

### Bounded contexts

A **bounded context** is an explicit boundary within which a particular model and its language are consistent. The same real-world term can have different meanings, rules, and representations in different contexts. Make those differences explicit instead of building one universal model that tries to satisfy every team and process.

Use bounded contexts to reason about:

- Which rules and terms belong together
- Which team or business capability owns the model
- What a context promises to other contexts
- Where translation, synchronization, or separate models are needed
- Whether a boundary is worth the integration and operational cost

A bounded context is a modeling boundary, not automatically a microservice, database, team, or deployment unit. A context can live inside a modular monolith; multiple contexts can share a deployment; a context may later justify a separately deployed service. Choose physical boundaries based on ownership, independent change, reliability, scaling, and operational constraints—not terminology alone.

### Context maps

Map important relationships between bounded contexts. Make dependencies, ownership, and translation visible so teams can discuss the cost of collaboration and change. Common relationship patterns include:

- **Partnership:** teams coordinate closely and succeed or fail together.
- **Customer–supplier:** one context supplies another and negotiates priorities or contracts.
- **Shared kernel:** contexts share a deliberately small model subset and coordinate changes.
- **Conformist:** a downstream context adopts an upstream model because it cannot influence it.
- **Anti-corruption layer:** a context translates an external model into its own language to protect its model.
- **Open-host service / published language:** a context offers a stable, documented interface or shared interchange language.
- **Separate ways:** contexts avoid integration when its cost exceeds the value.

These are patterns for describing real relationships, not mandatory architecture components. Choose the simplest relationship that honestly captures the dependency; an anti-corruption layer is valuable when translation protects meaningful domain concepts, not as ceremony around every API call.

### Tactical modeling patterns

Use tactical patterns inside a context when they make its rules and consistency requirements clearer:

- **Entity:** has identity that persists even as its attributes change.
- **Value object:** is defined by its attributes, is commonly immutable, and has no separate identity in the model.
- **Aggregate:** a cluster of domain objects treated as one consistency boundary for specified invariants. External references go through its **aggregate root**.
- **Repository:** provides a domain-oriented way to retrieve and persist aggregates, when that abstraction helps express the model.
- **Domain service:** expresses domain behavior that does not naturally belong to one entity or value object.
- **Domain event:** records a meaningful fact that has occurred in the domain, named in domain language.
- **Factory:** creates a valid, potentially complex domain object or aggregate.
- **Application service:** coordinates a use case, authorization, transactions, and calls to domain behavior; it should not become the home for core business rules.
- **Module:** groups related model concepts and makes dependencies and language easier to understand.

An aggregate is a consistency boundary, not simply an object graph or a database table. Keep it as small as the invariants allow; reference other aggregates by identity and coordinate cross-aggregate work explicitly. Use a single transaction for an invariant that truly must be immediate. If a business process can tolerate eventual consistency, represent its intermediate states, retries, and failures deliberately.

Repositories and aggregates do not require a particular ORM, database, or programming paradigm. Functional, relational, and event-oriented implementations can all express domain models; do not introduce object-oriented wrappers merely to match pattern names.

## Apply DDD at every design level

Apply the same domain reasoning at multiple scales, but choose the mechanism appropriate to each scale.

| Level | DDD question | Typical design outcome |
|---|---|---|
| Business strategy and portfolio | Which capabilities create differentiation, and where is domain knowledge most valuable? | Core/supporting/generic subdomain hypotheses; investment and sourcing priorities |
| Enterprise and product | Which business areas mean different things by the same terms, and who owns the decisions? | Domain map, capability ownership, explicit strategic boundaries |
| System architecture | How do contexts collaborate, and what consistency, availability, and change guarantees are required? | Context map, integration contracts, data ownership, synchronous or asynchronous collaboration |
| Deployable and team boundaries | Which models need independent ownership, deployment, scaling, or failure isolation? | Modular monolith or selected services, team interfaces, deployment topology |
| Application and module | Which use cases coordinate domain behavior, and which rules belong to a coherent model? | Application services, modules, ports/adapters where useful, clear dependencies |
| Code and data | What identity, invariants, state transitions, and domain facts does this behavior represent? | Entities, value objects, aggregates, domain services/events, persistence mapping |
| Operations and evolution | How will real business behavior and cross-context flows be observed and changed safely? | Domain-relevant telemetry, traceable events, explicit failure handling, feedback into the model |

### Boundaries, teams, and deployments

Let domain understanding inform architecture, then balance it with the costs of distribution. A boundary is stronger when it aligns coherent business rules, language, data ownership, and responsibility for change. A boundary is weaker when it splits one invariant across network calls, duplicates ownership, or exists only to make a diagram look layered.

- Prefer a modular monolith when it provides clear context boundaries without requiring independent deployment.
- Consider separate services when independent ownership or change, scaling, availability, or technology needs justify network and operations costs.
- Give each context clear authority over its model and data. Avoid multiple contexts writing the same authoritative data store without an explicit coordination model.
- Design integrations as contracts between models. Translate at the boundary rather than leaking one context's internal model into another.
- Include latency, partial failure, retries, ordering, idempotency, privacy, security, and observability in cross-context design.
- Align team ownership with meaningful domain responsibilities when practical, but do not assume organization charts and domain boundaries must match perfectly.

### Data and consistency

Model data around meaning and ownership, not only around a shared enterprise schema. A data warehouse, reporting projection, or published data product may combine information for read use without becoming the authoritative domain model of every contributing context.

For each business rule, determine:

1. What must be true?
2. Which context owns that invariant?
3. Does it require immediate consistency or can a workflow converge?
4. What happens when another context is unavailable or responds late?
5. How will duplicate, delayed, or out-of-order messages be handled?

Do not introduce distributed transactions, event sourcing, or CQRS just because DDD is in use. These are separate design choices. Domain events can be published from an ordinary transactional model; event sourcing instead makes an event history the persistence model and has distinct tradeoffs. CQRS may be useful when read and write models have genuinely different needs, but it is not required for every context.

### User experience, operations, and governance

DDD is not limited to classes or backend services. Use domain language in user journeys, forms, APIs, error messages, and support workflows when it helps users express what they mean. Treat workflow stages and decisions as business concepts, not as generic CRUD operations, when the domain has meaningful rules.

Operations should make domain behavior and failures legible: observe important state transitions and process outcomes, correlate cross-context interactions, and expose stuck or rejected work in the language operators understand. Do not leak sensitive domain data into logs or telemetry.

At organizational scale, use domain maps and context maps to guide ownership and collaboration. Keep them lightweight and validated by actual work; diagrams and taxonomies are aids to discussion, not authoritative descriptions simply because they exist.

## A practical discovery and design workflow

1. **Set the scope.** Identify the business outcome, users, domain experts, constraints, and decisions this design must support.
2. **Learn through examples.** Ask domain experts to walk through ordinary cases, edge cases, exceptions, policies, and changes. Use scenarios, example mapping, event storming, or other collaborative techniques as appropriate.
3. **Name the concepts and rules.** Record important terms, actions, decisions, invariants, and disagreements. Ask for concrete examples until the language is unambiguous enough to model.
4. **Identify subdomains and priorities.** Distinguish core, supporting, and generic capabilities, and test those classifications with business stakeholders.
5. **Draw candidate context boundaries.** Look for changes in language, rules, ownership, workflow, and reasons for change. Record dependencies and translation points in a context map.
6. **Test boundaries against reality.** Walk real end-to-end scenarios across the candidate contexts. Check who owns decisions and data, what must be consistent, and what happens on failure.
7. **Choose the least costly architecture.** Keep boundaries logical until independent deployment, ownership, scaling, or resilience provides a concrete benefit. Compare the benefits with network, data, testing, security, and operational costs.
8. **Model the important rules.** Within each context, encode invariants and domain behavior explicitly. Use tactical patterns only where they clarify behavior, identity, lifecycle, or consistency.
9. **Connect implementation to the model.** Keep technical concerns at appropriate boundaries; map persistence and external contracts without letting their incidental structure silently define the domain.
10. **Validate and evolve.** Use examples, tests, production feedback, and conversations with domain experts to find mismatches. Refine the model and boundaries incrementally as understanding changes.

Discovery techniques such as event storming can reveal events, commands, policies, and handoffs quickly, but workshop output is a hypothesis, not a finished architecture. Confirm ownership, invariants, and non-functional constraints before turning it into code or service boundaries.

## Decision checks and common failure modes

Before introducing a model or boundary, ask:

- Is there domain complexity here, or am I adding ceremony to simple data handling?
- Which business rule, capability, or change pressure does this boundary represent?
- Do domain experts and developers use the same terms in the same context?
- Is the model cohesive within the boundary and intentionally different from neighboring models?
- Who owns the authoritative decision and data?
- Does this invariant need one immediate consistency boundary?
- Is the proposed deployment split justified by ownership or operational need?
- What happens during partial failure, replay, delay, or incompatible change?
- Can a simpler module, function, or direct integration meet the need?

Watch for these failure modes:

- **Universal model:** one canonical schema or vocabulary erases meaningful differences between contexts.
- **Model by database:** tables and existing services are mistaken for domain boundaries without checking business meaning or ownership.
- **Pattern-first design:** aggregates, repositories, event sourcing, CQRS, or microservices are added without a domain problem they solve.
- **Anemic model by default:** all meaningful rules accumulate in procedural application services while domain objects are only data bags. This may be fine for simple domains, but is a poor fit when rich business invariants need protection.
- **Oversized aggregates:** unrelated workflows or distant aggregates are pulled into one transaction, increasing contention and coupling.
- **Shared database as integration contract:** contexts bypass ownership and couple to internal tables instead of collaborating through explicit contracts.
- **Premature service extraction:** logical contexts are split into network services before the team understands the boundaries or needs independent deployment.
- **Big upfront model:** a supposedly complete model is designed before implementation feedback and domain learning.
- **Stale diagrams or glossaries:** documentation is not updated alongside the model and code, creating competing sources of truth.

DDD does not prescribe layered architecture, hexagonal architecture, microservices, event-driven architecture, or object orientation. These can be compatible choices, but each must earn its complexity. The goal is a model that helps people reason about the domain and software that can preserve and evolve that model at a sustainable cost.

## Sources and further reading

- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003), foundational account of the approach.
- Vaughn Vernon, *Implementing Domain-Driven Design* (Addison-Wesley, 2013), practical treatment of strategic and tactical modeling.
- Martin Fowler, [“Bounded Context”](https://martinfowler.com/bliki/BoundedContext.html), discussion of model boundaries.
- Martin Fowler, [“DDD Aggregate”](https://martinfowler.com/bliki/DDD_Aggregate.html), discussion of aggregate boundaries and invariants.
- Microsoft, [Domain analysis for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis), domain decomposition and subdomains.
- Microsoft, [Tactical Domain-Driven Design](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-domain-driven-design), tactical modeling concepts.
- Microsoft, [Strategic Domain-Driven Design](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/strategic-domain-driven-design), strategic DDD concepts and context boundaries.
- Alberto Brandolini, *Introducing EventStorming* (2018), a collaborative technique for exploring domain behavior and workflows.
