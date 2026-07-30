# Claude provider adapter

This provider file maps Claude usage onto the shared embedded C pattern selector core.

When the task involves embedded C architecture, pattern choice, HAL design, state machines, callbacks, synchronization, or testable firmware structure:

1. Read [../../core/skill.md](../../core/skill.md)
2. Read only the relevant files under [../../core/references/](../../core/references/)
3. Apply the simplest fitting pattern
4. Follow the canonical examples in the selected reference file unless the task constraints require a deviation

Defaults:

- prefer static allocation
- prefer Linux-style C naming
- default to the Object Pattern unless a stronger reason points elsewhere
- justify the selected pattern briefly before coding when the choice is non-obvious

Do not treat this file as the full skill content. The authoritative knowledge lives in `core/`.
