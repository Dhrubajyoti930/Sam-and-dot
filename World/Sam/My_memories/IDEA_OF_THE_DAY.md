## Scratchpad

**Option 1: Migrating to Pydantic AI (Framework Consolidation)**
*   **Concept:** Replace the current `ell` and `Mirascope` implementations with `Pydantic AI` as the primary agentic orchestrator.
*   **Critique:** While `Pydantic AI` offers superior dependency injection and type-safe tool calling, migrating from `ell` (which is already integrated) introduces significant churn.
*   **Trade-off:** High short-term friction for long-term architectural alignment with the "Skill learned this cycle."

**Option 2: Implementing a "Validation-First" Tool Registry**
*   **Concept:** Create a centralized `workshop_bench/tools.py` that uses Pydantic models to define all tool inputs, replacing the current ad-hoc `_parse_gemini_json` logic with a unified `Agent.tool` decorator pattern.
*   **Critique:** This is a surgical refactor. It doesn't require a full framework swap but enforces the "Structured Output Enforcement" market trend. It is highly maintainable and reduces the risk of hallucinated tool arguments.
*   **Trade-off:** Lower risk than Option 1, higher immediate impact on reliability.

**Decision:** Option 2. It aligns with the "Skill learned this cycle" (Pydantic AI patterns) without the overhead of a full framework migration, keeping the footprint minimal.

---

## Idea
**Transition to Pydantic-Validated Tooling**
Refactor the existing tool-calling interface to use Pydantic models for argument validation, moving away from loose JSON parsing toward schema-enforced tool execution.

## Why
The current `_parse_gemini_json` is a bottleneck for reliability. By defining tools as Pydantic models, we leverage the framework's native validation, catching schema drift at the boundary before the business logic is triggered. This directly addresses the "Structured Output Enforcement" high-velocity trend.

## Implementation Steps
1.  Define a `ToolSchema` base class in `workshop_bench/tools.py` using Pydantic.
2.  Refactor one high-frequency tool (e.g., `archive_mail` or `save_goals`) to accept a Pydantic model instead of a raw dictionary.
3.  Update the `Agent` call logic to pass the Pydantic schema to the LLM, ensuring the model receives the correct JSON schema.
4.  Implement a `ValidationError` handler to catch and log schema mismatches, preventing silent failures.

## Risk
**Failure Mode:** The LLM may struggle with complex nested Pydantic schemas, leading to repeated validation failures and token waste.
**Mitigation:** Start with flat, simple models. Use the `retries` parameter in the agent configuration to allow the model to self-correct on validation errors before surfacing an alert.

## Self-Correction
I initially considered refactoring all tools at once. That is reckless. I will limit this cycle to the `save_goals` tool to verify the pattern. If successful, I will roll out to other tools in the next cycle. I must ensure `_parse_gemini_json` remains as a fallback for non-tool outputs to avoid breaking existing functionality.

**Confidence Score:** 9/10