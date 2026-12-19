---
name: solid-principles
description: Use SOLID pragmatically when a concrete design or review question concerns responsibility, cohesion, extension points, substitutability, interface scope, or dependency direction. Do not apply it as a checklist to routine changes or as a mandate for extra abstractions.
---

# SOLID Design Principles

Use SOLID to reason about how software can change without unnecessary risk or ripple effects. The principles are design heuristics, not a design pattern, architecture, checklist, or requirement to add an interface or class for every concept. Apply them where they improve cohesion, substitution, or dependency direction; prefer the simplest design that meets current requirements.

## Origins and evolution

SOLID names five object-oriented design principles associated with Robert C. Martin's work:

- **Single Responsibility Principle (SRP)**
- **Open-Closed Principle (OCP)**
- **Liskov Substitution Principle (LSP)**
- **Interface Segregation Principle (ISP)**
- **Dependency Inversion Principle (DIP)**

The ideas have a longer history than the mnemonic. David Parnas's work on modular decomposition and information hiding (1972) established important foundations for managing change at module boundaries. Bertrand Meyer articulated the Open-Closed Principle in *Object-Oriented Software Construction* (1988). Barbara Liskov's work on data abstraction and subtyping, later formalized with Jeannette Wing, is the foundation for behavioral substitutability. These are related intellectual roots, not claims that those authors used the SOLID name or formulated every principle as Martin did.

Martin organized and popularized the five principles for object-oriented design in the late 1990s and early 2000s, including in *Agile Software Development: Principles, Patterns, and Practices* (2002). The acronym is commonly credited to Michael Feathers as a later mnemonic. Do not confuse the mnemonic's authorship or date with the origins of the underlying ideas; accounts of the exact coinage date vary.

The emphasis has since broadened beyond class hierarchies. At code level, the principles guide responsibilities, contracts, and source dependencies. At larger scales, they inform cohesive modules, stable APIs, ports and adapters, and boundaries that keep policy independent of implementation details. This is an evolution in where the ideas are applied, not a claim that SOLID itself prescribes a specific architecture. The scale changes the meaning of "responsibility," "interface," and "dependency"; the same class-level prescription should not be mechanically applied to a service or whole system. Functional composition, package boundaries, and explicit data flow can satisfy the same design goals without object-oriented machinery.

In early object-oriented use, discussions often centered on class responsibilities, inheritance, and small interfaces. Later practice increasingly applied the same reasoning to module dependencies, test seams, application layers, and ports and adapters; Martin's later Clean Architecture work is one example of that broader architectural application. In contemporary systems, API and service boundaries also raise SOLID-like questions about ownership, substitutability, and coupling, but a remote service boundary has operational and data costs that a class boundary does not. Treat each scale on its own merits: preserve the design goal, not the original mechanism.

## How to apply the principles

### Single Responsibility Principle (SRP)

**A module should have one reason to change**: its responsibilities should serve one cohesive actor, policy, or source of change. This is not a rule that each class or function may do only one tiny operation.

- **In code:** Separate behavior that changes for different reasons. For example, keep business pricing policy distinct from formatting an invoice or writing it to a particular database.
- **At a boundary:** Group rules owned by the same domain or team; separate policies that evolve independently even if they currently share data or a workflow.
- **Check:** Can you name a cohesive purpose and the stakeholder or policy that drives its changes? Would unrelated changes routinely require editing the same unit?
- **Avoid:** Splitting cohesive behavior into many pass-through classes, or treating every method as a separate responsibility. A small module with a few related responsibilities can be more cohesive than a collection of artificial fragments.

### Open-Closed Principle (OCP)

**A software unit should be open for extension and closed for modification** with respect to changes that experience shows are likely. Preserve stable behavior while allowing a known variation to be added behind an appropriate seam.

- **In code:** Use a strategy, polymorphic implementation, table, or function parameter when real variants need to coexist. Keep stable policy separate from the varying rule.
- **At a boundary:** Define a stable contract for a plugin, adapter, or implementation that must evolve independently of its callers.
- **Check:** Is this a demonstrated or credible variation point? Can the extension be added without destabilizing unrelated behavior?
- **Avoid:** Predicting every hypothetical future by adding generic frameworks, plugin systems, or configuration switches prematurely. OCP is not "never edit existing code"; changing a module can be the clearest and safest response to a new requirement.

### Liskov Substitution Principle (LSP)

**A subtype must be usable wherever its base type is expected without breaking the expectations of that contract.** Matching method signatures is not enough: behavior, invariants, error conditions, and relevant side effects must remain substitutable.

- **In code:** Preserve documented preconditions, postconditions, and invariants. A subtype must not demand stronger inputs or provide weaker guarantees than callers rely on. Prefer composition or separate types when behavior is not genuinely substitutable.
- **At a boundary:** An implementation of an API or port must honor the same semantic contract as other implementations, including failure and consistency behavior that clients depend on.
- **Check:** Do contract tests and client assumptions remain valid for every implementation? Can callers use the abstraction without type-specific branching?
- **Avoid:** Forcing a domain concept into an inheritance hierarchy because it shares fields or method names. If a subtype must reject normal operations or surprises callers, revise the abstraction.

### Interface Segregation Principle (ISP)

**Clients should not depend on operations they do not use.** Define interfaces around cohesive client needs rather than exposing one broad contract to every consumer.

- **In code:** Keep a consumer dependent on the small set of capabilities it actually needs; split a broad interface when changes to unrelated operations burden its implementers or users.
- **At a boundary:** Offer purpose-specific APIs or ports rather than making every consumer depend on an entire subsystem's surface.
- **Check:** Do unrelated clients have to implement, import, mock, or accommodate operations irrelevant to them? Do interface changes unnecessarily ripple across consumers?
- **Avoid:** Creating a separate interface for every method or consumer by default. Excessive fragmentation obscures the domain and increases indirection; combine capabilities when they form one coherent contract for their clients.

### Dependency Inversion Principle (DIP)

**High-level policy should not depend directly on low-level details; both should depend on abstractions. Details should depend on abstractions.** The abstraction should express the needs of the policy, not leak the details of a particular tool.

- **In code:** Pass required capabilities into policy code, or define a port at the policy boundary and implement it with an adapter. Keep business rules independent of a database, framework, filesystem, or network client when that independence matters.
- **At a boundary:** Keep source and build dependencies pointed toward stable policy. Put external technologies at the edges and connect them through explicit contracts.
- **Check:** Can policy be exercised without starting the infrastructure it uses? Can a detail change without forcing policy to depend on its vendor-specific API?
- **Avoid:** Adding interfaces around every concrete type, building an elaborate dependency-injection framework for a small program, or inverting dependencies where no meaningful changeability or testability benefit exists. A direct dependency can be simpler and correct.

## Apply at the right scale

Use the same reasoning at progressively larger boundaries, without assuming the answer is always another abstraction:

1. **Function and type:** Is behavior cohesive? Are its inputs, outputs, and failure semantics clear? Are callers coupled to details they do not need?
2. **Package or module:** Do related rules change together? Are dependencies acyclic and directed toward stable policy? Can implementation details change behind a useful contract?
3. **Application or service boundary:** Are domain policy and external mechanisms separated where independent change, replacement, testing, or ownership justifies the cost? Are contracts stable and substitutable for their consumers?
4. **System architecture:** Do boundaries reflect real domain ownership and change forces? Are deployment, operational, and data-consistency costs justified by the independence gained?

SOLID does not require microservices, Clean Architecture, a layered design, or object orientation. Those are possible approaches, not automatic consequences of the principles. A service boundary that adds network calls, duplicated data, and operational work without independent change or ownership is not made sound by calling it an application of SOLID.

## Practical decision process

Before changing structure:

1. Identify the concrete change, risk, or testing difficulty that motivates the design.
2. Find the unit or boundary that owns the policy and the reasons it changes.
3. Trace dependencies and caller expectations, including behavior and failure contracts.
4. Choose the smallest useful seam: a function, module, interface, adapter, or no new abstraction.
5. Verify the design with representative changes or tests: can a variant be added, a detail replaced, or an implementation substituted without unrelated breakage?
6. Reassess after learning more. Remove abstractions that have no real variation or whose indirection costs more than the flexibility they provide.

Treat design principles as forces to balance, not independent laws. An abstraction can improve OCP and DIP while harming SRP or ISP; more boundaries can improve local independence while increasing integration and operational costs. Prefer explicit contracts, cohesive ownership, and evidence from actual change over symmetry or principle-counting.

## Sources and further reading

- David L. Parnas, [“On the Criteria To Be Used in Decomposing Systems into Modules”](https://doi.org/10.1145/361598.361623) (1972).
- Bertrand Meyer, *Object-Oriented Software Construction*, 1st ed. (1988), for the Open-Closed Principle.
- Barbara Liskov and Jeannette Wing, [“A Behavioral Notion of Subtyping”](https://doi.org/10.1145/197320.197383) (1994).
- Robert C. Martin, [“Design Principles and Design Patterns”](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf) (2000), for his object-oriented design principles.
- Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (2002), for the five principles in their object-oriented design context.
- Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design* (2017), for a later application of dependency and boundary principles at architectural scale.
- Robert C. Martin, [“The Open-Closed Principle”](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html) (2014), a retrospective discussion of OCP.
