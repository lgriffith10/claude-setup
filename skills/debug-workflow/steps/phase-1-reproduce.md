# Phase 1 — Reproduce & Observe

You cannot fix what you cannot see. Reproduction is not optional — it is the foundation of every phase that follows. Skipping reproduction is the most common debugging antipattern and the fastest way to fix the wrong bug.

## Process user-provided evidence first

If the user passed arguments with `/debug` (screenshots, log files, stack traces, error messages), these have been parsed in the input parsing step. Start by analyzing this pre-gathered evidence:

1. **Read all referenced files** — use the Read tool on every file path provided. Screenshots and images will be rendered visually — examine them carefully for error dialogs, UI state, console output, network failures, etc.
2. **Analyze stack traces and error messages** — identify the originating file, line number, error type, and call chain. These often point directly to the fault location.
3. **Note environment context** — any mentions of OS, runtime, browser, Docker, CI/CD, prod vs local help narrow the search space immediately.

This user-provided evidence is your starting advantage — it may let you skip parts of the collection step below.

## Collect remaining evidence

Fill in any gaps not covered by the user's input:

- **Error messages & stack traces** — if not already provided, find them. Read them completely, including nested causes. The answer is often in the trace, not the top-level message.
- **Logs** — check application logs, server logs, browser console. Search for the error message, request IDs, or timestamps around the incident.
- **Environment details** — OS, runtime version, env variables, database state, cache state. Bugs that appear in one environment but not another are environment bugs.
- **Reproduction steps** — what exact sequence of actions triggers the problem? What input data is involved?

Run these in parallel to save time:

1. **Codebase exploration** — use the Explore agent to find the relevant code paths, recent changes to the affected area (`git log -p --follow` on suspect files), and related test files.
2. **Error lookup** — if there's a specific error message or code, use `fast-websearch` to check if it's a known issue with a library, a common misconfiguration, or has documented solutions.

## Reproduce the bug

Try to trigger the bug yourself by running the relevant code, test, or command. Document exactly what you observe:

- What did you expect to happen?
- What actually happened?
- Is it consistent (every time) or intermittent?

If the bug is intermittent, look for timing dependencies (race conditions), state dependencies (cache, DB), or input dependencies (specific data triggers it).

## Create a Minimal Reproducible Example

If the reproduction path is complex, reduce it to the smallest possible case that still triggers the bug. This MRE becomes your test oracle for every phase that follows.

## Checkpoint

Present your findings to the user:

- Bug reproduction status (reproduced / partially reproduced / cannot reproduce)
- Key artifacts collected (stack trace, logs, relevant code snippets)
- Environment or conditions required to trigger it
- Initial observations — what stands out as unusual

If you cannot reproduce the bug within 5-10 minutes, tell the user. You may need more context, access to logs, or a different environment. Do not proceed to Phase 2 without either a reproduction or a clear explanation of why reproduction isn't possible and what you'll use instead (logs, stack trace analysis, code inspection).
