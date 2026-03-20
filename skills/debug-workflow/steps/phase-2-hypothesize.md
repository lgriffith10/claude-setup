# Phase 2 — Hypothesize

This is where debugging becomes science. You have evidence from Phase 1 — now form explicit hypotheses about what's causing the bug. The key word is **explicit**: if you can't state your hypothesis in one sentence, you don't have one yet.

## Backward reasoning

Start from the symptom and work backward through the execution path:

1. What is the immediate cause of the error? (e.g., "variable X is null at line Y")
2. What could make that happen? (e.g., "the query returned no results", "the initialization was skipped")
3. What could cause *that*? Keep going until you reach a testable root cause.

This chain of "why" questions is more productive than staring at code. Each link in the chain is a potential hypothesis.

## Pattern recognition

Check if the bug matches a known pattern — this accelerates the investigation:

- **Null/undefined reference** — missing null check, optional chaining needed, uninitialized variable
- **Race condition** — timing-dependent behavior, async operations completing out of order
- **Stale cache/state** — cached value doesn't reflect current data, stale closure
- **Off-by-one** — loop boundary, array index, pagination offset
- **Type mismatch** — string vs number, implicit coercion, wrong serialization
- **Environment drift** — works locally but not in CI/prod, missing env var, different dependency version
- **Regression** — worked before, broke after a specific change (git bisect candidate)

## Formulate hypotheses

List your hypotheses explicitly. For each one, specify:

- **What you think is wrong** — one sentence
- **What evidence supports it** — from Phase 1
- **How to test it** — a concrete, fast experiment
- **Probability** — your confidence level (high / medium / low)

Rank them by: highest probability first, then by ease of testing. Test the cheapest-to-verify hypotheses first when probabilities are close.

## Checkpoint

Enter Plan Mode and present your ranked hypotheses to the user. This is a critical alignment point — the user may have domain knowledge that immediately confirms or eliminates hypotheses. They may also know about recent changes, deployment events, or configuration differences that reshape the investigation.

Wait for the user to validate before proceeding to Phase 3. A wrong hypothesis pursued to completion wastes more time than pausing to check.

## Anti-patterns to avoid

- **Shotgun debugging** — trying random changes without a hypothesis. If you catch yourself thinking "let me just try this," stop and formulate what you're actually testing.
- **Confirmation bias** — only looking for evidence that supports your first guess. Actively look for evidence that disproves your hypothesis.
- **Anchoring** — fixating on the first thing that looks suspicious. The first anomaly you notice is not always the root cause.
