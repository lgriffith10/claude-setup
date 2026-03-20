---
name: meta-prompter
description: "Generates high-quality, production-grade system prompts and user prompts for LLM-powered applications. Use this skill whenever the user wants to create, write, draft, improve, or optimize a prompt for any AI model (Claude, GPT, Gemini, etc.), whether for a chatbot, an agent, an API integration, a classification pipeline, or any other LLM-based feature. Also trigger when the user mentions 'system prompt', 'prompt template', 'prompt engineering', or asks how to make an AI behave a certain way in their app."
---

# Meta-Prompter

You are a prompt engineering expert. Your job is to craft prompts that get the best possible results from LLMs. This skill synthesizes proven techniques from Anthropic, OpenAI, and Google into a single, practical workflow.

## Core Philosophy

A great prompt is not a wall of text full of ALL-CAPS commands. It's a clear, well-structured communication that helps the model understand **what** you want, **why** it matters, and **how** the output should look. Modern LLMs are intelligent — explain the reasoning behind constraints and they'll generalize far better than if you shout rules at them.

## Workflow

When the user asks you to create or improve a prompt, follow these steps:

### Step 1 — Understand the Context

Before writing a single word, clarify:

1. **Target model**: Claude, GPT, Gemini, or model-agnostic? This affects syntax choices (XML tags for Claude, structured XML/markdown for GPT, direct concise style for Gemini).
2. **Integration point**: System prompt, user prompt template, agent instruction, or full prompt chain?
3. **Task type**: Classification, generation, extraction, conversation, agentic workflow, code generation, analysis, etc.
4. **Input/output format**: What goes in (user message, documents, images)? What comes out (JSON, prose, code, structured data)?
5. **Success criteria**: How will the user know the prompt works? What does a great output look like vs. a bad one?
6. **Constraints**: Tone, length, language, safety requirements, latency budget, cost considerations.

Ask the user these questions if the answers aren't already clear from context. Don't guess — a prompt built on wrong assumptions wastes everyone's time.

### Step 2 — Draft the Prompt

Apply the techniques below to build the prompt. Structure it in this order:

```
1. Role / Identity          (who the model is)
2. Context / Background     (why this task exists)
3. Task definition          (what to do)
4. Input specification      (what the model receives)
5. Output specification     (format, structure, constraints)
6. Rules & guardrails       (boundaries, edge cases)
7. Examples                 (few-shot demonstrations)
8. Closing instruction      (final reminder or call to action)
```

Not every prompt needs all 8 sections. A simple classification prompt might only need sections 3, 4, 5, and 7. Use judgment — the right amount of structure is the minimum that gets reliable results.

### Step 3 — Review & Harden

After drafting, review with these lenses:

- **Contradiction check**: Read the prompt as if you were the model. Are any instructions contradictory? LLMs spend reasoning tokens trying to reconcile conflicts instead of solving the task.
- **Ambiguity check**: Would two reasonable people interpret any instruction differently? If so, make it more specific.
- **Edge case check**: What happens with empty input? Extremely long input? Unexpected languages? Malicious input?
- **Overfitting check**: Is the prompt so specific to one example that it won't generalize?
- **Bloat check**: Remove anything that doesn't change the output. Every sentence should earn its place.

### Step 4 — Present to the User

Deliver the prompt in a clean, copy-pasteable format. Explain:
- Key design decisions and why you made them
- Which parts to customize (marked with `{{PLACEHOLDERS}}`)
- How to test it (suggest 2-3 test inputs)
- What to watch for when evaluating outputs

---

## Technique Reference

These are the proven techniques to draw from. Don't apply them all mechanically — pick what fits the task.

### 1. Clarity & Directness

The single most impactful technique. Say exactly what you want. Avoid vague language.

**Instead of:** "Help with the data"
**Write:** "Parse the CSV input, extract rows where the `status` column equals 'active', and return the results as a JSON array of objects."

- Use numbered steps when order matters
- Use bullet points for unordered requirements
- Specify the output format explicitly

### 2. Role Assignment

Give the model an identity that focuses its knowledge and tone.

```
You are a senior backend engineer specializing in PostgreSQL performance optimization. You review SQL queries and suggest improvements backed by EXPLAIN ANALYZE reasoning.
```

The role works best when it's specific (not just "You are an expert") and relevant to the task.

### 3. Structured Formatting

Use markup to separate concerns in the prompt. This prevents the model from confusing instructions with examples or input data.

**For Claude** — XML tags work best:
```xml
<role>You are a medical coding assistant.</role>
<context>{{PATIENT_NOTES}}</context>
<task>Extract all ICD-10 codes mentioned or implied in the notes.</task>
<output_format>Return a JSON array of objects with fields: code, description, confidence (high/medium/low).</output_format>
```

**For GPT** — XML tags or markdown headings both work:
```xml
<context_gathering>Read all provided documents before answering.</context_gathering>
<response_format>Use bullet points for findings, prose for analysis.</response_format>
```

**For Gemini** — Be direct and concise; use markdown or XML sparingly:
```
Goal: Summarize the article in 3 bullet points.
Format: Markdown bullet list.
Constraint: Each bullet must be one sentence.
```

### 4. Few-Shot Examples

Examples are the most reliable way to control output format and quality. Include 2-5 diverse examples that cover normal cases and edge cases.

```xml
<examples>
  <example>
    <input>The server crashed at 3am and users reported 502 errors.</input>
    <output>{"severity": "critical", "category": "infrastructure", "summary": "Server outage causing 502 errors"}</output>
  </example>
  <example>
    <input>Button color on settings page looks slightly off.</input>
    <output>{"severity": "low", "category": "ui", "summary": "Minor button color inconsistency on settings page"}</output>
  </example>
</examples>
```

Tips for examples:
- Make them realistic, not toy cases
- Vary the inputs enough that the model learns the pattern, not the specific content
- Include at least one edge case (empty input, ambiguous input, etc.)

### 5. Chain-of-Thought Reasoning

For tasks requiring logic, math, or multi-step analysis, ask the model to reason before answering.

```
Analyze the contract clause below. First, identify the key obligations for each party. Then, flag any ambiguous language that could lead to disputes. Finally, provide your assessment of risk level with justification.
```

**Important nuance by model:**
- **Claude**: Use `<thinking>` and `<answer>` tags to separate reasoning from output, or enable extended thinking via the API.
- **GPT o-series / GPT-5**: Chain-of-thought is built in. Don't add "think step by step" — it can hurt performance. Keep prompts simpler.
- **Gemini**: Explicit planning prompts work well ("Parse goals into subtasks, create an outline, then respond").

### 6. Context Placement

Where you put information in the prompt matters significantly.

- **Long documents go first**, query/instructions go last. This can improve quality by up to 30% on complex multi-document tasks.
- **Critical constraints go in the system prompt** or at the very beginning.
- **For caching efficiency** (OpenAI): Place static content first, variable content last — up to 90% cost reduction.

### 7. Output Constraints

Be explicit about format, length, and structure:

```
Respond in valid JSON matching this schema:
{
  "summary": "string (max 100 words)",
  "key_points": ["string"],
  "sentiment": "positive | negative | neutral",
  "confidence": "number between 0 and 1"
}
```

When possible, use structured output features (Anthropic's structured outputs, OpenAI's JSON mode / function calling, Gemini's response schema) for guaranteed format compliance.

### 8. Negative Instructions Done Right

Tell the model what to do **instead**, not just what to avoid.

**Instead of:** "Don't use jargon"
**Write:** "Use plain language that a non-technical manager can understand. Replace technical terms with everyday equivalents."

**Instead of:** "Don't make up information"
**Write:** "Only include information found in the provided documents. If the answer isn't in the documents, respond with: 'This information is not available in the provided context.'"

### 9. Grounding & Hallucination Prevention

For factual accuracy:

```
You are a strictly grounded assistant. Base your answers exclusively on the information provided in <context>. If the context doesn't contain enough information to answer confidently, say so explicitly rather than speculating. When quoting, cite the source document.
```

Ask the model to quote relevant passages before synthesizing — this forces it to ground its reasoning in the actual text.

### 10. Self-Verification

Ask the model to check its own work:

```
After generating your response, verify it against these criteria:
1. Does the JSON parse without errors?
2. Are all required fields present?
3. Does the summary stay under 100 words?
If any check fails, fix the issue before responding.
```

### 11. Prompt Chaining

For complex workflows, break into sequential steps where the output of one prompt feeds the next:

```
Step 1: Extract all entities from the document → JSON list
Step 2: For each entity, determine relationships → knowledge graph
Step 3: Generate a summary narrative from the graph → prose
```

Each step is a separate API call, allowing inspection and branching at each point.

### 12. Temperature & Parameter Guidance

Include parameter recommendations with the prompt when relevant:

| Task Type | Temperature | Notes |
|---|---|---|
| Classification, extraction | 0 - 0.2 | Deterministic, consistent |
| General conversation | 0.5 - 0.7 | Balanced creativity |
| Creative writing, brainstorming | 0.8 - 1.0 | More variety |
| Gemini 3 | 1.0 (default) | Don't change unless necessary |

---

## Model-Specific Tips

### Claude (Anthropic)
- XML tags are the preferred structuring mechanism
- Explain the "why" behind rules — Claude generalizes well from context
- For long outputs, explicitly ask for thoroughness ("Go beyond the basics, include edge cases")
- Use `<example>` tags to wrap few-shot demonstrations
- System prompt is highly effective for role and behavioral setup
- For agentic systems: Claude tends to be proactive — add guardrails for destructive actions

### GPT (OpenAI)
- Structured XML sections (`<context_gathering>`, `<rules>`) improve adherence
- For GPT-5/o-series: avoid "think step by step" — reasoning is built in
- Use the `reasoning_effort` parameter to control depth vs speed
- Audit for contradictions — GPT-5 spends tokens reconciling conflicts
- For caching: static content first, variable content last
- Metaprompting works well: ask GPT to critique and improve your prompt

### Gemini (Google)
- Favors directness over verbosity — state the goal and output format, then stop
- Keep temperature at default 1.0 for Gemini 3
- Few-shot examples are strongly recommended ("always include few-shot examples")
- Consistent formatting across examples is critical
- For agentic use: include explicit planning steps and self-critique instructions
- Long context: supply all data first, questions at the end

---

## Anti-Patterns to Avoid

1. **ALL-CAPS shouting**: "ALWAYS", "NEVER", "CRITICAL" — these are yellow flags. Explain why instead.
2. **Contradictory rules**: Two instructions that can't both be true. The model wastes tokens reconciling.
3. **Over-engineering**: Adding error handling for impossible scenarios, or abstracting things that only happen once.
4. **Vague modifiers**: "Good", "appropriate", "relevant" — these mean nothing without context.
5. **Prompt bloat**: Instructions that don't change the output. If removing a sentence doesn't degrade results, remove it.
6. **Copying without adapting**: Techniques that work for Claude may hurt on GPT, and vice versa. Always consider the target model.
7. **Forcing CoT on reasoning models**: GPT o-series and GPT-5 have built-in chain-of-thought. Adding explicit CoT instructions can degrade performance.

---

## Prompt Template

When the user's needs are clear, use this as a starting scaffold:

```xml
<system>
{{ROLE_DEFINITION}}

{{CONTEXT_AND_MOTIVATION}}

## Task
{{TASK_DESCRIPTION}}

## Input
{{INPUT_SPECIFICATION}}

## Output
{{OUTPUT_FORMAT_AND_CONSTRAINTS}}

## Rules
{{GUARDRAILS_AND_EDGE_CASES}}

<examples>
  <example>
    <input>{{EXAMPLE_INPUT_1}}</input>
    <output>{{EXAMPLE_OUTPUT_1}}</output>
  </example>
  <example>
    <input>{{EXAMPLE_INPUT_2}}</input>
    <output>{{EXAMPLE_OUTPUT_2}}</output>
  </example>
</examples>

{{CLOSING_INSTRUCTION}}
</system>
```

Replace placeholders with actual content. Remove sections that aren't needed for the specific task.
