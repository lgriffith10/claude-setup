# Sources

Documentation and research used to build this skill.

## Official
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) — Anthropic's official recommendations
- [Claude Prompting Best Practices](https://platform.claude.com/docs/en/docs/build-with-claude/prompt-engineering/claude-prompting-best-practices) — Prompt engineering for Claude 4.x models

## Community Best Practices
- [Writing a Good CLAUDE.md — HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md) — WHY/WHAT/HOW framework, progressive disclosure, instruction limits, anti-patterns
- [How to Write a CLAUDE.md — Builder.io](https://www.builder.io/blog/claude-md-guide) — Structure and content recommendations
- [CLAUDE.md Best Practices — UX Planet](https://uxplanet.org/claude-md-best-practices-1ef4f861ce7c) — 10 sections to include
- [Claude Code Ultimate Guide — GitHub](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — Comprehensive Claude Code documentation

## Key Findings
- LLMs follow ~150-200 instructions with reasonable consistency; beyond that, performance decays linearly
- Claude Code's system prompt already contains ~50 instructions
- CLAUDE.md is the only file loaded into every conversation automatically
- Target: under 200 lines (ideally under 100)
- Progressive disclosure via reference files beats inlining everything
- Deterministic tools (linters, formatters) outperform LLM-based style enforcement
- Explaining "why" produces better generalization than listing "what"
