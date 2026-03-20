# Phase 5 — Verify & Capitalize

The fix is written, but the job isn't done until you've proven it works and protected against regression.

## 5A. Reproduce the original bug

Re-run the exact reproduction steps from Phase 1 (or the MRE). The bug must no longer occur. If it still appears — even partially — the fix is incomplete. Go back to Phase 4.

## 5B. Regression check

Verify that the fix didn't break anything else:

- **Run the project's test suite** (or the relevant subset). If tests fail, determine whether the failure is from your fix or was pre-existing.
- **Run the linter and formatter** — catch style issues and static errors introduced by the fix.
- **Run the type checker** (TypeScript, mypy, etc.) if the project uses one — type errors from a bug fix often indicate a logic mistake in the fix itself.
- **Check callers and dependents** — if you changed a function's behavior or signature, verify that all callers still work correctly.

## 5C. Write a non-regression test

If the bug wasn't caught by existing tests, write one that captures it:

- The test should **fail without the fix** and **pass with the fix**. This is the definition of a good regression test.
- Keep the test focused on the specific bug — it should test the exact condition that triggered the failure.
- Place it alongside existing tests for the affected module, following the project's test conventions.

If writing a test is impractical (UI-only bug, infrastructure issue, etc.), document why in the final report.

## 5D. Clean up

- Remove any temporary debug logs, assertions, or commented-out code added during investigation
- Ensure no investigation artifacts remain in the codebase
- If you used `git stash` or created temporary branches during investigation, clean them up

## 5E. Final report

Summarize the investigation for the user:

- **Root cause** — one sentence explaining what was actually wrong and why
- **Fix applied** — files changed, with a brief description of each change
- **Tests** — what tests were run, their status, and any new tests added
- **Remaining risks** — any related issues discovered during investigation that weren't addressed (note these as follow-ups, don't scope-creep the fix)
