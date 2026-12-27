## Scratchpad

**Option 1: Implement the 'Verifier' Agent (Phase I/II focus)**
*   **Concept:** Create `src/core/oversight/verifier.py` to intercept `apply_patch_operations` and validate proposed changes against a `constitution.json` before execution.
*   **Pros:** Directly addresses the "Scalable Oversight" skill; prevents structural drift.
*   **Cons:** High complexity; requires building a robust AST-based validator to ensure the "constitution" isn't just a prompt, but a functional constraint.

**Option 2: PydanticAI Integration (Market Trend focus)**
*   **Concept:** Refactor `src/agents/llm_processor.py` to use `pydantic_ai.Agent` for structured output, replacing the current `_parse_gemini_json` logic.
*   **Pros:** Immediate stability gain; reduces "parsing debt"; aligns with high-velocity industry trends.
*   **Cons:** Introduces a new dependency (`pydantic-ai`); requires careful migration of existing prompt-parsing logic.

**Self-Consistency Check:**
Option 2 is superior for this cycle. While the Verifier (Option 1) is a long-term goal, the PydanticAI integration provides the *infrastructure* (type-safe, validated outputs) that makes the Verifier's job easier later. By stabilizing the data pipeline first, I reduce the noise in my logs, making future oversight more effective.

---

## Idea
**PydanticAI-Driven Structured Output Pipeline**

## Why
Current ad-hoc JSON parsing (`_parse_gemini_json`) is brittle. Moving to `pydantic-ai` enforces schema validation at the framework level, eliminating `try-except` blocks and ensuring that LLM outputs are strictly typed before they reach the execution engine.

## Implementation Steps
1.  **Dependency Check:** Verify `pydantic-ai` availability in the environment.
2.  **Schema Definition:** Create `src/agents/schemas.py` to house `ResponseSchema(BaseModel)`.
3.  **Refactor `llm_processor.py`:** Replace the `openai.ChatCompletion` wrapper with a `pydantic_ai.Agent` instance.
4.  **Integration:** Update `ask_gemini` or create a new `ask_agent` method that utilizes the `Agent.run()` flow.
5.  **Cleanup:** Deprecate `_parse_gemini_json` in favor of the new validated flow.

## Risk
*   **Framework Lock-in:** PydanticAI is relatively new.
*   **Dependency Drift:** If the library updates, my agent logic may break.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Schema Mismatch | High | Medium | Use `pydantic`'s `Field` validation to provide clear error messages. |
| Latency Spike | Medium | Low | Use `FastEmbed` (if needed) to keep the agent lightweight. |

**Self-Correction:** I will keep the existing `_parse_gemini_json` as a fallback for non-agentic calls to ensure backward compatibility during the transition.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `pydantic` and `pydantic_ai`).
- [x] Import paths: `src/agents/schemas.py` is isolated.
- [x] Circular dependencies: `llm_processor` imports `schemas`, `schemas` imports nothing.
- [x] Confidence Score: 9/10.