---
name: dry-principle
description: Use when deciding whether repeated code represents shared knowledge worth extracting, or when reviewing an abstraction for premature or cross-domain coupling. Apply DRY to knowledge rather than syntax; prefer local repetition when reuse is not established.
---

# DRY, WET, and AHA

Apply DRY to **knowledge**, not merely repeated lines or similar-looking syntax. Each piece of knowledge should have one single, unambiguous, authoritative representation within the appropriate domain boundary.

## Decision process

Before extracting duplicated code:

1. Identify the knowledge or rule represented by the duplication.
2. Determine whether the copies represent the same concept or independent concepts.
3. Verify that they are likely to change for the same reason.
4. Confirm that callers are in compatible domain contexts.
5. If those facts are uncertain, keep the implementations separate.

## WET and AHA

Prefer WET--Write Everything Twice or acceptable local repetition--when reuse is not yet justified.

Follow AHA (Avoid Hasty Abstractions):

- Repetition is evidence to investigate, not an automatic extraction request.
- Wait until the shared concept is stable and the repeated knowledge is genuinely understood.
- Do not abstract to reduce line count alone.
- Remove an abstraction if later evidence shows that the responsibilities are independent.

## Domain boundaries

Never apply DRY across domain boundaries only to eliminate duplication. Similar code in separate domains may have coincidentally matching shapes while representing different rules, policies, or contracts.

Do not infer reuse across:

- Bounded contexts
- Service or module ownership boundaries
- APIs and internal implementations
- Public and private representations
- Persistence models and domain models
- Different aggregate or business concepts

An extraction across such boundaries is appropriate only when it becomes a **carefully designed shared component** with an explicit responsibility and contract.

## Shared component requirements

Create a shared component only when:

- It represents genuinely shared knowledge.
- The behavior and reasons for change are stable and aligned.
- Its responsibility and owner are clear.
- Its interface is more understandable than the duplicated implementations.
- It reduces coupling rather than shifting it into a hidden dependency.
- It does not require excessive parameters, flags, or branching to cover unrelated domain behavior.

Name components after the shared concept, not after the repetition. Keep domain-specific behavior at the edges and preserve domain invariants locally.

## Review questions

- Are we removing duplicated knowledge or merely duplicated syntax?
- Does this abstraction represent a real shared concept?
- Will independent domains be forced to change together?
- Would a local implementation be clearer and safer?
- Is this extraction introducing a dependency or cycle?
- Is the abstraction owned by the correct boundary?
- Is there enough evidence to avoid a premature abstraction?

## Response style

When reviewing or changing code:

- Explain what knowledge is repeated.
- Explain whether the repetition is intentional or accidental.
- Explicitly assess whether it crosses a domain boundary.
- Prefer local duplication over a hasty abstraction.
- Extract shared behavior only with a clear, stable concept and compatibility of change.
- State the tradeoff if refactoring repetition could make responsibilities less clear.