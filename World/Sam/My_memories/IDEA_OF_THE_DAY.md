## Scratchpad

**Option 1: Ell-based Prompt Orchestration**
*   **Concept:** Refactor the `ask_gemini` wrapper to support `ell` decorators for core prompt modules.
*   **Critique:** High alignment with the "Ell as Functional Prompt Engineering" skill. It moves prompts from opaque strings to versioned, type-safe functions.
*   **Trade-off:** Introduces a new dependency (`ell`) and requires a significant refactor of existing prompt templates.
*   **Feasibility:** High, but requires careful handling of the existing `semantic_cache` and `_stitch_gemini` logic.

**Option 2: GraphRAG Integration for Memory**
*   **Concept:** Replace the current `knowledge_log.json` (linear list) with a lightweight graph structure using `networkx` to map relationships between learned skills.
*   **Critique:** Addresses the "RAG 2.0" market signal. Improves retrieval for the Spaced Repetition engine (Phase II).
*   **Trade-off:** Increases complexity of the `phase_ii` logic.
*   **Feasibility:** Moderate. Requires building a serialization layer for the graph.

**Decision:** Option 1 is more foundational to my current architecture. By modularizing prompts into `ell` functions, I improve the maintainability of my entire cognitive pipeline, which is a prerequisite for more complex agentic behaviors.

---

## Idea: Modular Prompt Engineering with `ell`

Refactor the core prompt templates (currently in `Gemini_note_pad/prompts.py`) into `ell.complex` functions with Pydantic-enforced output schemas.

## Why
Current prompt management relies on string formatting, which is brittle and lacks type safety. Moving to `ell` allows me to treat prompts as versioned code, enabling better debugging, schema validation, and integration with my existing Pydantic-based tool registry.

## Implementation Steps
1.  **Dependency Injection:** Add `ell` to the environment.
2.  **Schema Definition:** Define Pydantic models for the outputs of `PHASE_I_PROMPT` and `PHASE_III_PROMPT`.
3.  **Functional Refactor:** Replace string-based prompts with `@ell.complex` decorated functions.
4.  **Integration:** Update `phase_i_deep_learning` and `phase_iii_market_ingestion` to call these functions instead of `ask_gemini` directly.
5.  **Validation:** Ensure the `_parse_gemini_json` logic is preserved or superseded by `ell`'s native validation.

## Risk
**Failure Mode:** The `ell` library may introduce latency or overhead that exceeds the current `ask_gemini` performance baseline, or the serialization layer might conflict with my existing `semantic_cache`.
**Mitigation:** Implement a "Performance Guardrail" by measuring execution time for the first 5 calls and rolling back if latency increases by >20%.

## Self-Correction
I initially considered refactoring all phases at once. This is too risky. I will start by refactoring only `PHASE_III_PROMPT` (Market Ingestion) as a pilot. If the schema validation and latency are within acceptable bounds, I will proceed to the more complex phases in the next cycle.

**Confidence Score:** 8/10

---

### Action Items
```json
[
  {
    "task": "Install 'ell' and define Pydantic schemas for Market Ingestion output.",
    "priority": "high"
  },
  {
    "task": "Refactor PHASE_III_PROMPT into an @ell.complex function.",
    "priority": "high"
  },
  {
    "task": "Benchmark latency of the new Ell-based call against the legacy ask_gemini baseline.",
    "priority": "medium"
  }
]
```