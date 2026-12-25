## Scratchpad

**Option 1: Implement Z3-based Verifier for Data Transformations.**
*   *Critique:* High technical rigor. Directly addresses the "Program Synthesis" skill learned. However, it requires building a DSL from scratch, which is a significant architectural footprint.
*   *Trade-off:* High maintenance, high correctness.

**Option 2: Integrate `Instructor` for Pydantic-Native LLM Outputs.**
*   *Critique:* Aligns with the "Structured Output" market trend. It replaces fragile parsing logic in `_parse_gemini_json` with a robust, industry-standard library.
*   *Trade-off:* Low footprint, high leverage. Improves reliability of all downstream agentic tasks.

**Self-Consistency Check:**
Option 2 is superior for this cycle. While Z3 is powerful, my current priority is stabilizing the "Agentic Orchestration" layer. Replacing custom parsing with `Instructor` provides immediate, measurable gains in reliability for all Gemini interactions, whereas a Z3 verifier is a long-term infrastructure project that should follow once the communication layer is type-safe.

---

## Idea: Pydantic-Native Response Parsing
Refactor `_parse_gemini_json` to utilize `instructor` for schema-enforced LLM responses, ensuring all agentic outputs are validated against Pydantic models before entering the system state.

## Why
Current parsing relies on regex-based extraction, which is prone to failure if the LLM deviates from expected formatting. Moving to `instructor` provides deterministic, type-safe data structures, reducing runtime errors and simplifying the logic in `phase_v_development` and `phase_vi_cognitive_evolution`.

## Implementation Steps
1.  Add `instructor` to the environment (or simulate via a lightweight Pydantic wrapper if external deps are restricted).
2.  Update `_parse_gemini_json` to accept a `Type[BaseModel]` instead of a generic schema.
3.  Modify `phase_v_development` to use a Pydantic model for the "Actionable Suggestions" extraction.
4.  Update `_parse_gemini_json` to handle `ValidationError` by triggering a retry or logging a structured error.

## Risk
*   **Dependency Bloat:** Adding `instructor` adds a dependency.
*   **Schema Mismatch:** If the LLM output structure changes, the Pydantic model will raise validation errors.

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **Validation Loop** | High | Medium | Implement a max-retry counter (3) before falling back to raw text. |
| **Dependency Conflict** | Medium | Low | Use a minimal, vendor-friendly version of Pydantic/Instructor. |

## Self-Correction
I will implement a "Pydantic-lite" approach first: define the models locally in `bag/schemas.py` and use `pydantic.parse_obj_as` to validate, ensuring I don't introduce heavy external dependencies until I verify the performance impact on the `_parse_gemini_json` latency.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `pydantic` and `json`).
- [x] Import paths: `from pydantic import BaseModel`.
- [x] Circular dependencies: None; `schemas.py` will be a leaf node.

## Confidence Score: 9/10