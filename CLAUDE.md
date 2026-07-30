# Repository guidance for Claude

This repository stores reusable embedded AI skills with shared core content and provider-specific adapters.

General rules:

- treat `skills/*/core/` as the provider-neutral source of truth
- treat `skills/*/providers/` as provider-specific wrappers or installation metadata
- prefer shared updates in `core/` unless the change is truly provider-specific

For embedded C design-pattern selection, use:

- [skills/embedded-c-pattern-selector/core/skill.md](/mnt/d/workspace/AI/embedded-design-skills/skills/embedded-c-pattern-selector/core/skill.md)
- the relevant references under [skills/embedded-c-pattern-selector/core/references/](/mnt/d/workspace/AI/embedded-design-skills/skills/embedded-c-pattern-selector/core/references/)

Use provider adapters only for provider-specific behavior:

- OpenAI/Codex: [skills/embedded-c-pattern-selector/providers/openai/SKILL.md](/mnt/d/workspace/AI/embedded-design-skills/skills/embedded-c-pattern-selector/providers/openai/SKILL.md)
- Claude: [skills/embedded-c-pattern-selector/providers/anthropic/CLAUDE.md](/mnt/d/workspace/AI/embedded-design-skills/skills/embedded-c-pattern-selector/providers/anthropic/CLAUDE.md)
