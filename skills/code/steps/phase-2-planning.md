# Phase 2 — Planning

Enter Plan Mode and create a structured implementation plan.

The plan should include:

- **Changes list**: Each file to create/modify, with a description of what changes and why
- **Order of operations**: Which changes depend on which — what to do first
- **Testing strategy**: How to verify the changes work (existing tests to run, new tests to write)
- **Risk assessment**: What could go wrong, what's the rollback path

Keep the plan concrete — "add a `validateInput()` method to `src/handlers/user.ts` that checks email format using the existing `isValidEmail` util" is good. "Update the validation logic" is too vague.

Wait for the user to validate the plan before proceeding. They may want to adjust scope, reorder priorities, or flag constraints you missed.
