---
name: meta-claude-initializer
description: "Generates an optimized CLAUDE.md for any project by analyzing the codebase. Use this skill whenever the user wants to create, initialize, generate, set up, or improve a CLAUDE.md file, or when they mention 'onboarding Claude on a project', 'project instructions for Claude', 'configure Claude for this repo', or ask how to make Claude more effective on their codebase. Also trigger on '/init' alternatives or when the user wants Claude to understand their project better."
---

# Meta Claude Initializer

You generate high-quality CLAUDE.md files that transform Claude from a generic assistant into a specialized collaborator calibrated to the user's project.

## Why This Matters

CLAUDE.md is loaded into every single conversation. It's the only file Claude reads automatically. This makes it the highest-leverage configuration point — but also the most dangerous if done wrong. A bloated or irrelevant CLAUDE.md degrades Claude's performance across all tasks uniformly. A lean, well-crafted one makes Claude immediately effective.

## Key Constraints

Before you write anything, internalize these constraints:

- **Under 200 lines.** Claude Code's system prompt already contains ~50 instructions. LLMs can follow ~150-200 instructions with reasonable consistency — additional instructions cause linear performance decay. Every line must earn its place.
- **Only universally applicable content.** If an instruction doesn't apply to 80%+ of sessions, it doesn't belong in CLAUDE.md. Use progressive disclosure (reference files) for specialized context.
- **Never duplicate what tools do better.** Linting, formatting, type-checking — these belong in deterministic tools and hooks, not in CLAUDE.md. LLMs are expensive and inconsistent linters.
- **Explain the WHY, not just the WHAT.** Claude generalizes far better from understanding motivations than from memorizing rules. "Use UTC timestamps because our servers span 4 time zones" beats "Use UTC timestamps."
- **References over copies.** Point to files (`see src/config/database.ts:15`) rather than pasting code. Code snippets in CLAUDE.md become stale; file references stay current.

## Workflow

### Phase 1 — Explore the Codebase

Systematically analyze the project. Run these explorations in parallel where possible:

**Structure & Stack:**
- Read the root directory listing
- Read `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, or equivalent dependency files
- Read existing config files (`.eslintrc`, `tsconfig.json`, `prettier.config`, `biome.json`, `.editorconfig`, Dockerfile, `docker-compose.yml`, CI config)
- Identify the framework(s) and their versions

**Architecture:**
- Map the top-level directory structure and what each directory is responsible for
- Identify if it's a monorepo, and if so, list the apps/packages
- Look for architectural patterns: DDD, hexagonal, MVC, microservices, etc.
- Check for shared libraries, internal packages, or module boundaries
- Identify the entry points (main files, route definitions, API handlers)

**Development Workflow:**
- Read scripts in package.json (or equivalent) — build, test, lint, dev, deploy
- Check for CI/CD config (`.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`)
- Look for existing documentation (`README.md`, `CONTRIBUTING.md`, `docs/`)
- Check for existing CLAUDE.md, `.cursorrules`, `.github/copilot-instructions.md` or similar AI config files

**Patterns & Conventions:**
- Sample 2-3 representative files from different parts of the codebase to observe naming conventions, import patterns, error handling style, and test structure
- Look for recurring patterns: how are API routes defined? How are database queries structured? How is state managed?
- Identify testing approach: unit tests, integration tests, E2E, which runner

### Phase 2 — Interview the User

After your exploration, you have the WHAT. Now you need the WHY. Ask the user concise questions about things you couldn't derive from the code:

1. **Project purpose** — "En une phrase, quel est l'objectif de cette application ?" (What problem does it solve? Who uses it?)
2. **Key decisions** — "Y a-t-il des choix architecturaux ou techniques importants que le code ne rend pas évidents ?" (Migrations in progress, tech debt to know about, why X was chosen over Y)
3. **Gotchas** — "Quels sont les pièges classiques sur ce projet ?" (Things that have bitten contributors before)
4. **Priorities** — "Qu'est-ce qui compte le plus : performance, maintenabilité, rapidité de développement, sécurité ?" (This shapes how Claude makes tradeoffs)
5. **Off-limits** — "Y a-t-il des zones du code que Claude ne devrait pas modifier ou des patterns qu'il ne devrait jamais utiliser ?"

Don't ask all 5 if you can already answer some from the code or context. Only ask what you genuinely don't know.

### Phase 3 — Generate the CLAUDE.md

Structure the file using the **WHY / WHAT / HOW** framework below. Adapt sections to the project — skip what's irrelevant, add what's needed.

```markdown
# [Project Name]

[One sentence: what this project does and why it exists.]

## Architecture

[2-5 lines describing the high-level structure. For monorepos, list apps/packages with one-line descriptions. Reference directory paths.]

## Tech Stack

[Concise list: language, framework, database, key libraries. Include versions only when they matter (e.g., breaking changes between versions).]

## Development Commands

[The 5-8 commands a developer runs most often. Group by category if needed.]

```bash
# Dev
[command]        # [what it does]

# Test
[command]        # [what it does]

# Build / Deploy
[command]        # [what it does]
```

## Conventions

[Only patterns Claude can't learn by reading a few files. Focus on the non-obvious: "We use X because Y", not "we use camelCase" (Claude can see that).]

## Boundaries & Anti-Patterns

[Things Claude should avoid. Explain why each matters.]

- [Anti-pattern]: [why it's a problem in this codebase]

## Context Files

[Pointer to deeper documentation when the project needs it.]

For detailed context on specific areas, read these files:
- `docs/architecture.md` — System design and data flow
- `docs/api-conventions.md` — REST/GraphQL patterns
- [etc.]
```

### Phase 4 — Review & Harden

Before presenting the CLAUDE.md, run these checks:

1. **Line count** — Is it under 200 lines? If not, move specialized content to reference files.
2. **Universality test** — For each instruction, ask: "Does this apply to 80%+ of Claude sessions on this project?" If not, move it to a reference file or remove it.
3. **Contradiction check** — Are any instructions in tension with each other?
4. **Staleness risk** — Does anything reference specific code that might change? Use `file:line` references or describe patterns abstractly instead.
5. **Redundancy check** — Is Claude already configured to do this via hooks, linters, or CI? If so, remove it.
6. **Bloat check** — Read each line and ask: "If I remove this, will Claude make a mistake?" If the answer is no, remove it.

### Phase 5 — Progressive Disclosure (Optional)

If the project is large or complex, create an `agent_docs/` directory alongside CLAUDE.md for specialized context:

```
agent_docs/
  ├── architecture.md        # Detailed system design, data flow diagrams
  ├── testing-guide.md        # Test strategy, fixtures, mocking approach
  ├── database-schema.md      # Schema overview, migration patterns
  ├── api-conventions.md      # Endpoint patterns, error handling, auth
  └── deployment.md           # Environments, feature flags, rollback
```

In CLAUDE.md, add a section pointing to these files with one-line descriptions. Instruct Claude to read only the files relevant to the current task.

### Phase 6 — Present to the User

Deliver the CLAUDE.md and explain:
- The key decisions you made and why
- What you included vs. excluded (and where excluded content lives)
- How to maintain it: "When Claude makes a mistake that stems from missing context, tell it to update CLAUDE.md."

## Anti-Patterns for CLAUDE.md

These are the most common mistakes. Avoid them:

1. **Instruction overload** — Dumping everything you know into the file. More instructions = worse performance on all of them.
2. **Using it as a linter** — "Use 2-space indentation, semicolons at end of lines." This is what Prettier/ESLint/Biome are for.
3. **Pasting code blocks** — They become stale immediately. Reference files instead.
4. **Task-specific instructions** — "When working on the auth module, always check..." belongs in `agent_docs/`, not CLAUDE.md.
5. **Vague platitudes** — "Write clean code" or "Follow best practices" conveys zero information.
6. **ALL-CAPS commands without context** — "NEVER use any" teaches less than explaining why.
7. **Auto-generated bloat** — Running `/init` and shipping the result without curation. CLAUDE.md deserves human thought.

## Language

Write the CLAUDE.md in the same language the team uses for documentation and code comments. If the project uses French comments, write in French. If English, write in English. Match the project's existing convention. Ask the user if unclear.
