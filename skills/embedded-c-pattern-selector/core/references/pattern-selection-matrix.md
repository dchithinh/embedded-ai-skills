# Pattern Selection Matrix

Use this file first when several patterns seem plausible.

## Quick mapping

| Situation | Primary pattern | Supporting patterns | Notes |
| --- | --- | --- | --- |
| Build an ordinary reusable module with owned state | Object Pattern | Return-Value Pattern | Default starting point in C |
| Hide module internals and keep ABI stable | Opaque Pointer / Encapsulation | Return-Value Pattern | Good default for reusable drivers and services |
| Swap hardware backends or mock implementations | Virtual API | Factory, Opaque Pointer | Core HAL strategy |
| Select implementation at startup or board config time | Factory | Virtual API | Keep creation centralized |
| Need two abstraction hierarchies to vary independently | Bridge | Virtual API | Useful when controller and controlled side both vary |
| Model mode-heavy behavior with many transitions | State Machine | Callback, Opaque Pointer | Prefer over sprawling switch-case logic |
| Notify clients of events without tight coupling | Callback | State Machine | Define ownership and call context clearly |
| Standardize errors and partial-success statuses | Return-Value Pattern | Object Pattern | Use zero / negative / positive convention consistently |
| Share mutable state across tasks | Mutex / Mutual Exclusion | Opaque Pointer | Use when blocking is acceptable |
| Protect tiny critical sections or SMP-sensitive code | Spinlock | Minimal shared state | Avoid long hold times |
| Coordinate producers and consumers | Semaphore | Mutex | Use when counting/wakeup semantics matter |
| Wait for a specific condition under a lock | Conditional Variable | Mutex | More scheduler-oriented systems than bare metal |
| Expose a single hardware/service instance | Singleton only if unavoidable | Opaque Pointer | Prefer explicit ownership first |
| Share common behavior across related types | Composition / Inheritance-style embedding | Virtual API | Use only when it simplifies variation |

## Decision heuristics

Choose Object Pattern when the main need is simply “group state and functions cleanly” without hiding representation yet.

Choose Opaque Pointer when the main risk is leaking internal representation.

Choose Virtual API when the main risk is hardware or implementation coupling.

Choose Factory when the main question is "which implementation should we instantiate?"

Choose Bridge when two sides of the design should vary independently, such as a controller abstraction operating over multiple transport or device families.

Choose State Machine when behavior changes by mode, phase, or event history.

Choose Callback when one module must notify another without owning the full policy.

Choose Return-Value Pattern whenever failure, partial success, or standardized status reporting matters.

Choose Mutex, Semaphore, or Spinlock only after identifying:

- who shares the state
- whether blocking is allowed
- whether the caller can run in ISR context
- worst-case hold time

## Anti-pattern checks

Pause and reconsider if:

- a Singleton is being used only for convenience
- a Bridge is proposed when one Virtual API layer is enough
- a Virtual API is introduced with only one stable implementation and no testing benefit
- a State Machine is proposed for a short linear workflow
- a Spinlock is suggested in code that may sleep or hold the lock for non-trivial work
- callbacks obscure ownership, reentrancy, or execution context
