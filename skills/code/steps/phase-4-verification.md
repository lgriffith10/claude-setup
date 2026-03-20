# Phase 4 — Verification

After all changes are implemented, verify everything works:

## 4A. Lint & format

Run the project's linter and formatter to catch style issues and static errors. Common commands to look for:

- Check `package.json` scripts for `lint`, `format`, `check` commands
- Check for `.eslintrc`, `biome.json`, `.prettierrc`, `rustfmt.toml`, `ruff.toml`, or similar config files
- Run the appropriate tool and fix any issues found

## 4B. Type checking

If the project uses TypeScript, Flow, mypy, or similar — run the type checker. Type errors from code changes often indicate a logic mistake, not just a missing annotation.

## 4C. Tests

Run the project's test suite (or the relevant subset). If tests fail:

- Determine if the failure is from your changes or was pre-existing
- Fix failures caused by your changes
- If new tests were part of the plan, verify they pass and actually test the right behavior

## 4D. Final report

Summarize what was done:

- Files changed (with brief description of each change)
- Tests run and their status
- Any remaining issues or follow-up items
