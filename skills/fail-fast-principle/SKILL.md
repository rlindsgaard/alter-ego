---
name: fail-fast-principle
description: Use fail-fast thinking when a task affects input/configuration boundaries, invariants, error contracts, retries or fallbacks, partial success, or operational failure handling. Detect invalid state close to its source and make failures actionable without treating every error as a reason to crash.
---

# Fail-Fast Principle

Use fail-fast thinking when technical work defines, implements, tests, reviews, or operates failure behavior: for example, boundary validation, invariants, dependency availability, recovery, or reporting partial results. It can inform code and the contracts, workflows, and operational practices around it; ordinary changes with no meaningful failure-semantics question do not need a separate fail-fast review.

## What fail-fast means

Fail fast means detecting a violated precondition, invalid input, broken invariant, unavailable required dependency, or unexpected state as close as practical to its source, then making the failure visible and actionable.

The goal is to reduce the distance between cause and detection. Early, precise feedback makes failures easier to understand, limits wasted work, and prevents bad state or misleading success from propagating.

Fail-fast is not the same as:

- Crashing the whole process for every error.
- Rejecting input without explaining what is wrong.
- Treating expected user mistakes or routine alternatives as exceptional faults.
- Stopping independent work when partial success is an explicit requirement.
- Retrying or recovering silently until the original failure becomes invisible.

Choose the response appropriate to the system's contract: reject, return an explicit error, fail startup, stop a transaction, isolate a component, retry under a bounded policy, or continue independent work while reporting failures. In every case, preserve the distinction between success, partial success, and failure.

## Principles

1. **Validate at the boundary.** Check external input, configuration, messages, and dependency responses before they can corrupt internal state. Do not repeatedly revalidate trusted values deep inside the system without a reason.
2. **Protect invariants.** Check assumptions at the point where they are established or relied on. If an invariant cannot hold, do not continue as though it does.
3. **Make errors explicit.** Include enough context to identify the failed operation and likely corrective action. Preserve useful cause information; avoid swallowing, disguising, or replacing errors with success-shaped values.
4. **Fail at the right scope.** Stop the smallest unit of work that can no longer be trusted. Keep unrelated work running only when the contract allows it and its results can be reported accurately.
5. **Keep recovery deliberate.** Retry, fallback, degrade, or compensate only when designed for the failure mode, bounded, observable, and safe. A fallback must not silently violate correctness or security assumptions.
6. **Fail early, not prematurely.** Perform checks early enough to avoid misleading downstream work, but do not reject valid states based on assumptions that are not part of the contract.
7. **Preserve diagnostic value.** Report failures at an appropriate boundary with structured context. Avoid duplicate noisy logging at every layer; propagate errors until the layer that can decide or communicate what to do.

## Applying the principle

### Implementation

- Validate arguments and external data before side effects.
- Validate required configuration during startup or initialization, not after serving requests.
- Use explicit error results, exceptions, or typed outcomes consistent with the language and repository conventions.
- Do not catch errors merely to continue, return an empty/default value, or emit a success-shaped response.
- Avoid assertions for conditions that can be caused by ordinary external input; assertions are for programmer invariants, not user-facing validation.
- Keep error messages actionable and avoid including secrets or sensitive data.
- For asynchronous work, ensure rejections and failures are observed and reach an owner that can handle or report them.
- For state changes, detect conflicts and invalid transitions before committing side effects where feasible; use transactions or compensation where atomicity cannot be guaranteed.

### System and API design

- Specify preconditions, invariants, failure modes, and error behavior in contracts.
- Reject invalid requests at the boundary with stable, meaningful error responses.
- Define which failures are request-scoped, transaction-scoped, component-scoped, or system-scoped.
- Decide explicitly whether each operation is atomic, retryable, idempotent, compensatable, or allowed to partially succeed.
- Make required dependencies and configuration fail visibly when unavailable; use degraded operation only when its behavior and limits are intentional.
- Design timeouts, cancellation, backpressure, health checks, and circuit breaking so failures are bounded and observable.
- Ensure fallback behavior preserves correctness and security properties; do not silently substitute stale, empty, or weaker data when consumers would mistake it for a valid result.

### Quality assurance and review

- Check that invalid inputs and violated invariants are detected at the intended boundary.
- Verify that failures have the right scope and produce a useful, accurate outcome.
- Test missing, malformed, contradictory, and out-of-range values, plus unavailable dependencies and failed asynchronous operations where relevant.
- Test that failures do not leave partial or corrupt state, leak resources, or get reported as success.
- For batch and distributed workflows, verify the documented retry, isolation, partial-success, and reporting behavior.
- Flag broad catches, silent defaults, ignored error results, unbounded retries, and swallowed promise failures unless the behavior is intentional and observable.
- Prefer tests that assert meaningful error behavior and system outcomes rather than brittle exact wording.

### Operations and incident handling

- Surface health and readiness failures that prevent the system from meeting its contract.
- Distinguish a process that is alive from a component that is ready to serve useful work.
- Emit actionable, appropriately scoped telemetry without leaking sensitive information or creating alert noise.
- Preserve enough context to connect a failure to its cause, request, or operation.
- Use bounded retries and recovery policies; make repeated failure visible instead of masking it indefinitely.

## Choosing the failure boundary

When a failure occurs, ask:

1. What assumption, input, dependency, or invariant failed?
2. Where can it be detected closest to its source without duplicating checks?
3. Which smallest unit of work is now unsafe to continue?
4. Does the contract require rejection, rollback, isolation, retry, fallback, compensation, or partial completion?
5. How will the caller, operator, or test distinguish failure from success?
6. What safe and useful diagnostic context can be included?

If work can proceed independently, isolate the failed item and report partial results only if partial success is explicitly supported. If output must be consistent as a whole, fail the whole operation and avoid publishing incomplete results.

## Exceptions and tradeoffs

Fail-fast must be balanced with resilience and user experience:

- **Expected alternatives:** “not found,” validation errors, and other expected outcomes should use normal domain/API results rather than crash the process.
- **Batch processing:** Continue independent records only when the contract permits it; collect and report per-item failures rather than silently dropping them.
- **Distributed systems:** A transient dependency fault may justify bounded retry or circuit breaking, not immediate process termination. The failure must remain observable and must not be reported as success.
- **Availability:** A system may serve a reduced but correct mode when a dependency is optional. Make that mode explicit, bounded, and visible to callers and operators.
- **Security:** Reject invalid or unauthorized operations at the trust boundary. Error detail must not disclose secrets or sensitive internals.
- **Irreversible side effects:** Validate before acting where possible; otherwise use idempotency, transactions, or explicit compensation rather than pretending a failed operation was atomic.

When continuing is safer or more useful than stopping, document the condition, scope, and reporting behavior. Do not use resilience as a reason to conceal faults.

## Review checklist

- Are required inputs, configuration, and dependencies checked before use or side effects?
- Are invariants enforced where they matter?
- Can an error be mistaken for success, empty data, or a valid default?
- Is the failure stopped at the smallest safe scope?
- Are retries and fallbacks bounded, safe, and observable?
- Is partial success intentional and accurately reported?
- Can a caller or operator determine what failed and what action is appropriate?
- Do tests prove that failure does not produce corrupt state or misleading outcomes?
