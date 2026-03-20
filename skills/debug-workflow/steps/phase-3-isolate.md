# Phase 3 — Isolate

You have a hypothesis from Phase 2. Now prove or disprove it by systematically narrowing down the cause. The goal is to go from "somewhere in this area" to "this exact line/condition/input."

Every action in this phase should cut the search space in half. If an action doesn't eliminate possibilities, it's not isolation — it's wandering.

## Binary search debugging

The most reliable isolation technique. Split the suspect code path in two and determine which half contains the bug:

1. Identify the full execution path from input to symptom
2. Place an observation point (log, assertion, breakpoint) at the midpoint
3. Run the reproduction — check if the state is correct at the midpoint
4. If correct: the bug is in the second half. If wrong: it's in the first half.
5. Repeat on the remaining half until you reach the exact location.

Each iteration halves the search space. 10 iterations can pinpoint a bug across 1000 lines.

## Wolf fence algorithm

Place strategic "fences" (assertions or logs) that check invariants at key boundaries:

- Between modules or services
- Before and after data transformations
- At function entry/exit points for suspect functions
- Around state mutations (DB writes, cache updates, store dispatches)

When the bug crosses a fence, you've found the boundary where things go wrong. Tighten the fences around that boundary.

## Delta debugging

When the bug appeared after a set of changes, reduce to the minimal change set that triggers it:

- **git bisect** — for regressions, use `git bisect` to find the exact commit that introduced the bug. This is the fastest path for "it used to work" scenarios.
- **Input reduction** — if the bug depends on specific input, progressively simplify the input until you find the minimal trigger.
- **Code reduction** — comment out sections progressively. If the bug disappears when you comment out section X, the cause is in or related to section X.

## Techniques to apply

Choose based on the hypothesis:

| Scenario | Best technique |
|---|---|
| Regression ("it worked before") | `git bisect` |
| Specific input triggers it | Input reduction / delta debugging |
| Wrong value at output | Binary search through the data flow |
| Intermittent failure | Add fences at async boundaries, check timing |
| Works in env A, fails in env B | Diff the environments, isolate the variable |

## Timebox rule

If you've spent 15 minutes isolating without learning something new:

1. **Reassess your hypothesis** — maybe it's wrong. Go back to Phase 2 and try the next hypothesis.
2. **Change your technique** — if binary search isn't working, try delta debugging or vice versa.
3. **Ask the user** — they may have context about recent deployments, data changes, or configuration shifts that reshapes the investigation.

Do not persist down a dead end. Changing direction is not failure — it's efficiency.

## Output

When isolation is complete, you should be able to state:

- **The exact location**: file, function, and line (or narrow range)
- **The exact condition**: what input, state, or timing triggers the bug
- **Why your hypothesis explains this**: how the root cause at this location produces the symptoms from Phase 1

If your hypothesis doesn't explain all the symptoms, you may have found a contributing factor but not the root cause. Consider whether there are multiple interacting issues.
