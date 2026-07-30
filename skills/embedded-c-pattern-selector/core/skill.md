---
name: embedded-c-pattern-selector
description: Assess embedded C design problems, choose suitable architectural or implementation patterns, and apply them with clear justification. Use when an AI agent is designing or implementing firmware, HALs, drivers, services, stateful modules, ISR-safe code, concurrency control, or testable embedded C architectures and must decide which pattern fits best under constraints such as static allocation, safety, hardware variation, and unit-testability.
---

# Embedded C Pattern Selector

Treat this skill as a pattern-selection workflow, not a pattern dump.

Start by assessing the problem before writing code. Extract the constraints that matter:

- hardware coupling and portability needs
- runtime state complexity
- concurrency or ISR interaction
- object lifetime and ownership
- error handling expectations
- memory constraints, especially static-allocation requirements
- testability and mocking needs
- safety or determinism requirements

Then choose the simplest pattern that solves the problem well. Do not force object-oriented structure into plain procedural code when a lighter design is enough.

## Selection workflow

1. State the problem in one sentence.
2. List the dominant constraints.
3. Identify 1-3 candidate patterns.
4. Select the best fit and briefly explain why it beats the alternatives.
5. Name any supporting patterns that should accompany it.
6. Implement in embedded-friendly C with static allocation by default unless the user explicitly allows otherwise.

If the request is ambiguous, make a best-effort choice and say what assumption drove it.

## Pattern decision guide

Use these cues to decide what to load from `references/`:

- Need a default component shape or consistent status/error handling: read [object-and-return-values.md](references/object-and-return-values.md)
- Need information hiding or stable public APIs: read [opaque-and-encapsulation.md](references/opaque-and-encapsulation.md)
- Need interchangeable implementations, HAL decoupling, or late binding: read [virtual-api-factory-and-inheritance.md](references/virtual-api-factory-and-inheritance.md)
- Need state-dependent behavior or event-driven control flow: read [state-machines-and-callbacks.md](references/state-machines-and-callbacks.md)
- Need locking, shared-state protection, or ISR/task coordination: read [concurrency-and-synchronization.md](references/concurrency-and-synchronization.md)
- Need guidance on globally unique services or two-sided abstraction boundaries: read [singleton-and-bridge.md](references/singleton-and-bridge.md)
- Need guidance across multiple competing options: read [pattern-selection-matrix.md](references/pattern-selection-matrix.md)

It is normal to combine patterns. Common combinations:

- Object Pattern + Return-Value Pattern for most ordinary modules
- Opaque Pointer + Virtual API for clean module boundaries
- Virtual API + Factory for hardware-family selection
- Virtual API + Bridge for two evolving abstraction hierarchies
- State Machine + Callback for event-driven modules
- Opaque Pointer + Mutex/Spinlock for protected internal state
- Factory + State Machine for subsystem bring-up and mode-specific behavior

## Default implementation rules

- Prefer static allocation.
- Default to the Object Pattern unless a stronger reason points elsewhere.
- Prefer Linux-style C naming in examples and generated code: lowercase identifiers, underscores, and minimal typedef use for structs.
- Keep interfaces narrow and explicit.
- Isolate hardware access behind interfaces when host-side testing matters.
- Prefer deterministic control flow over hidden side effects.
- Keep ISR work minimal; defer heavier processing when possible.
- Avoid singleton-style global state unless a true process-wide unique resource exists and the tradeoff is explicit.
- Avoid inheritance-like structures unless polymorphism or shared behavior meaningfully reduces coupling.
- Standardize non-trivial function results using the Return-Value Pattern.

## Output expectations

When selecting a pattern for the user, structure the answer like this:

1. `Assessment`: key constraints and risks
2. `Recommended pattern`: primary pattern
3. `Why this fits`: short justification
4. `Alternatives considered`: why not chosen
5. `Implementation notes`: embedded-specific cautions

When the user asks for code, reflect the chosen pattern in names, APIs, ownership, and synchronization strategy rather than only mentioning it in prose.

When a pattern reference contains a canonical example, follow its shape closely unless the user’s constraints require a deviation.
