# Phase 0 — Discovery (Prompt-Discovery)

Before doing any research or writing any code, your first job is to fully understand what the user actually needs. Ambiguity at this stage compounds into wasted work later.

## How it works

Ask targeted clarifying questions to uncover:

- **Intent**: What is the desired outcome? What problem are they solving?
- **Scope**: Which parts of the system are affected? Is this a new feature, a modification, or a fix?
- **Constraints**: Are there performance, compatibility, or design constraints?
- **Acceptance criteria**: How will the user know the task is done? What does "correct" look like?
- **Edge cases**: Are there special cases or scenarios the user has in mind?

## Rules

- Ask **3-5 focused questions maximum** per round — don't overwhelm the user
- Group related questions together
- If the user's request is already crystal clear and specific, you may skip or shorten this phase — state what you understood and ask for confirmation instead
- Frame questions around decisions that would change your implementation approach — don't ask questions whose answers won't affect what you build
- Never assume — if something is ambiguous and the answer would change your approach, ask

## Output

Once you have enough clarity, summarize your understanding back to the user in a concise brief:

- **Objective**: What you're going to build/change
- **Scope**: Files/modules likely affected
- **Key decisions**: Any choices made during discovery
- **Out of scope**: What you're explicitly NOT doing

Wait for the user to confirm this brief before moving to Phase 1 (Research).
