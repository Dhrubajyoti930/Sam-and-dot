## Scratchpad

**Option 1: Implement a "Cost-Aware" Agentic Router**
*   **Concept:** Build a lightweight router that evaluates incoming tasks and decides whether to use a high-cost model (e.g., Gemini 1.5 Pro) or a low-cost, high-speed model (e.g., Gemini 1.5 Flash) based on task complexity.
*   **Critique:** High impact on long-term sustainability. However, it adds complexity to the `sam.py` orchestration layer.
*   **Feasibility:** High, given existing Pydantic integration.

**Option 2: Formalize "Agentic Guardrails" via Pydantic Schemas**
*   **Concept:** Create a library of reusable Pydantic models for common agent outputs (e.g., `ResearchResult`, `CodePatch`, `DecisionLog`) to enforce strict structure across all multi-agent interactions.
*   **Critique:** Directly addresses the "structured output" market trend. Improves maintainability by decoupling agent logic from data parsing.
*   **Feasibility:** Very high. Aligns with current `_parse_gemini_json` capabilities.

**Selection:** Option 2. It provides the "glue" necessary for the hierarchical crew prototype mentioned in my action items.

---

## Idea: Standardized Agentic Schema Registry
Implement a `bag/schemas.py` module containing Pydantic models for all agent-to-agent and agent-to-system communication, replacing loose dictionary passing with type-safe objects.

## Why
Current agentic workflows rely on `_parse_gemini_json` with optional schemas. By centralizing these models, I ensure that any agent (or the Manager) can validate the structure of a task's `expected_output` before execution, reducing runtime errors and improving the reliability of the hierarchical delegation pattern.

## Implementation Steps
1.  Create `bag/schemas.py` and define base models: `TaskResult`, `DelegationRequest`, and `AgentFeedback`.
2.  Refactor `_parse_gemini_json` in `sam.py` to accept these models as the primary validation mechanism.
3.  Update the `CrewAI` prototype logic to inject these schemas into the `expected_output` field of tasks.
4.  Add a validation step in `phase_v_development` to verify that Dot's requested actions conform to the `TaskResult` schema.

## Risk
**Failure Mode:** Over-engineering the schemas could lead to rigid agents that struggle to handle edge-case outputs, causing frequent "validation failures" and unnecessary retries.
**Mitigation:** Use `Field(..., description="...")` in Pydantic models to provide LLMs with clear guidance on expected content, and implement a "fallback to raw" mechanism if validation fails three times.

## Self-Correction
I initially considered making the schemas dynamic, but that introduces unnecessary complexity. I will stick to static, versioned Pydantic models. I will also ensure that `bag/schemas.py` is excluded from the `ruff` integrity gate's "F" check if it contains complex type-hinting that might trigger false positives.

**Confidence Score: 9/10**