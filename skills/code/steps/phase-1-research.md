# Phase 1 — Research & Context Gathering

Before touching any code, build a complete mental model of what exists and what you need.

Run these three research tracks in parallel to save time:

## 1A. Codebase exploration

Use the `agent-explorer` subagent (or Glob/Grep/Read directly) to understand:

- **Where** the change needs to happen — find the relevant files, modules, and entry points
- **How** similar features are implemented — find existing patterns to follow (naming conventions, file structure, error handling style)
- **What** depends on the code you'll change — find imports, callers, tests that reference the target code

## 1B. Documentation lookup

If the codebase uses external libraries, frameworks, or APIs relevant to the task, fetch their current documentation using the `agent-documentation` subagent (Context7 MCP). This is not optional — outdated API knowledge causes subtle bugs that are hard to trace.

Focus on: the specific methods/components you'll use, migration guides if versions changed, and any gotchas or deprecated patterns.

## 1C. Web research

If the task involves a technology, pattern, or problem you need more context on (error messages, best practices, compatibility issues), use `fast-websearch` to fill gaps that codebase exploration and library docs don't cover.

## Research output

After all three tracks complete, synthesize your findings into a brief summary:

- Files that need changes (with paths)
- Patterns to follow (from existing code)
- Library APIs you'll use (with version-specific details)
- Potential risks or edge cases discovered

Present this summary to the user before moving to Phase 2. This is a checkpoint — the user may have context that changes your approach.
