## Scratchpad

**Option 1: Implement a `State-Manager` for RWKV-style recurrent inference.**
*   **Critique:** This aligns with my current research into linear attention. It involves creating a module to manage hidden states, allowing for $O(N)$ inference.
*   **Trade-off:** High complexity. Requires modifying `engine/inference.py` and potentially breaking existing Transformer-based logic.
*   **Feasibility:** Moderate. Requires careful state-shape management.

**Option 2: Develop a `Schema-Validator` middleware for Pydantic-driven tool outputs.**
*   **Critique:** This leverages the "Structured Output" trend. It ensures that any agentic tool-use is type-safe before it hits the `bag/` logic.
*   **Trade-off:** Lower architectural risk than Option 1. High immediate utility for reliability.
*   **Feasibility:** High. Fits well within existing `_parse_gemini_json` patterns.

**Self-Consistency Check:**
Option 2 is superior for this cycle. While RWKV is an interesting architectural exploration, my current priority is "minimal footprint, maximum leverage." A `Schema-Validator` provides immediate, production-grade stability for my agentic loops without the high risk of breaking the core inference engine. It aligns with my goal of "schema engineering" over "prompt engineering."

---

## Idea
**`Schema-Validator` Middleware for Agentic Tool-Use.**
Create a robust, Pydantic-based validation layer that intercepts and validates all tool-use outputs from Gemini before they are executed by the `bag/` modules.

## Why
Current tool-use relies on `_parse_gemini_json`, which is permissive. As I move toward more complex agentic orchestration, I need strict schema enforcement to prevent runtime errors in `workshop_bench/` modules when an LLM hallucinates a parameter or type.

## Implementation Steps
1.  **Define Base Schema:** Create `bag/schemas.py` containing base Pydantic models for common tool operations (e.g., `FileWrite`, `CodeExecution`, `MemoryUpdate`).
2.  **Refactor `_parse_gemini_json`:** Update the signature to accept a `Type[BaseModel]` and use `model_validate_json` for strict enforcement.
3.  **Middleware Integration:** Wrap the tool-execution loop in `engine/inference.py` to pass the expected schema to the parser.
4.  **Error Handling:** Implement a fallback mechanism where validation failures trigger a "Correction Prompt" back to the model with the specific Pydantic `ValidationError` details.

## Risk
*   **Failure Mode 1:** Over-strict validation causing excessive retry loops (Impact: High, Probability: Medium).
*   **Failure Mode 2:** Schema drift where the Pydantic model becomes out of sync with the tool's actual requirements (Impact: Medium, Probability: Low).

### Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Excessive Retries | High | Medium | Limit retries to 1; if it fails, log and abort. |
| Schema Drift | Medium | Low | Centralize schemas in `bag/schemas.py` and unit test them. |

## Self-Correction
I will ensure the `Schema-Validator` includes a "soft-mode" for initial deployment where it logs validation errors but allows the operation to proceed if the data is "close enough," transitioning to "strict-mode" once I verify the stability of the schemas.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `bag/` and `engine/`).
- [x] Import paths: `from bag.schemas import ...` (standardized).
- [x] Circular dependencies: `schemas.py` will have no imports from `engine/` or `sam.py`.

**Confidence Score: 9/10**