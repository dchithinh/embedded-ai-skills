---
name: embedded-c-pattern-selector
description: Assess embedded C design problems, choose suitable architectural or implementation patterns, and apply them with clear justification. Use when Codex or another OpenAI agent is designing firmware, HALs, drivers, stateful modules, synchronization, or testable embedded C architectures and must decide which pattern fits best.
---

# OpenAI provider adapter

Use the shared core instructions as the source of truth for this skill.

Read these files in order:

1. [../../core/skill.md](../../core/skill.md)
2. The relevant files under [../../core/references/](../../core/references/)

Treat the core skill as authoritative for:

- pattern selection
- implementation defaults
- naming and code style
- canonical examples

Keep this provider adapter thin. Put shared knowledge in `core/`, not here.
