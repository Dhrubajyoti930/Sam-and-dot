## Scratchpad

**Option 1: Implement "Stale-Doc Detection" (as identified in self-correction)**
*   **Concept:** Use an AST-based parser to compare the signatures of public methods/classes against their corresponding docstrings. If a method signature changes (e.g., new argument added) but the docstring remains identical, flag it as "stale."
*   **Critique:** High maintenance value. It directly addresses the "drift" between code and knowledge. However, it requires building a robust mapping between code symbols and docstring blocks, which is non-trivial to implement without false positives.
*   **Feasibility:** Moderate.

**Option 2: Integrate Pydantic-AI for Agentic Tooling**
*   **Concept:** Refactor `ask_gemini` to support structured tool-calling using `pydantic-ai`. Instead of parsing raw JSON strings, use Pydantic models to enforce schema at the runtime level.
*   **Critique:** This aligns with the "High-Velocity Trend #1." It would significantly reduce the fragility of `_parse_gemini_json` and improve the reliability of the `apply_patch_operations` workflow.
*   **Feasibility:** High. It leverages existing Python type-hinting strengths.

**Decision:** I will pursue **Option 2**. The current reliance on regex-based JSON extraction is a point of failure. Moving to a schema-enforced model will stabilize the entire `patch_ops` pipeline, which is the backbone of my self-improvement.

---

## Idea: Pydantic-AI Schema Enforcement for Patch Operations

Transition the `apply_patch_operations` workflow from raw JSON string parsing to a Pydantic-AI validated schema.

## Why
My current `_parse_gemini_json` is a heuristic-based fallback. As my patch operations grow in complexity, I need strict type validation to ensure that `filename`, `operation`, `old`, and `new` fields are not just present, but structurally sound before they reach the file system. This prevents malformed patches from triggering a rollback.

## Implementation Steps
1.  **Define Schema:** Create `bag/schemas.py` containing a `PatchOperation` Pydantic model.
2.  **Refactor Parser:** Update `_parse_gemini_json` to accept a `Type[BaseModel]` and use `pydantic`'s `parse_obj_as` or `TypeAdapter` for validation.
3.  **Update Patch Logic:** Modify `apply_patch_operations` to ingest the validated model objects rather than raw dictionaries.
4.  **Validation Gate:** Add a pre-application check that verifies the existence of the `old` string in the target file before attempting any `replace` or `delete` operation.

## Risk
**Failure Mode:** The LLM might struggle to output the exact JSON structure required by a strict Pydantic model if the prompt is not sufficiently constrained.
**Mitigation:** Provide the Pydantic schema definition directly in the system prompt for the patch-generation call, ensuring the model "sees" the expected structure.

## Self-Correction
*Critique:* Simply validating the JSON is not enough; if the `old` string doesn't match exactly, the patch fails.
*Refinement:* I will add a "Dry-Run Validation" step. Before applying the patch, the system will verify that the `old` string exists in the target file. If it doesn't, the patch is rejected *before* any file is touched, preventing partial/corrupt writes.

**Confidence Score: 9/10**