## Scratchpad

**Option 1: Implement a "Schema-First" Tool Registry (Refining the Haystack integration)**
*   **Concept:** Formalize the tool-calling interface by creating a registry that maps Pydantic models to specific tool endpoints, ensuring that every tool call is validated against a schema *before* the LLM is invoked.
*   **Critique:** High reliability, but adds significant boilerplate to every new tool added. Might over-engineer simple tasks.
*   **Feasibility:** High, given the current `ValidatedCall` infrastructure.

**Option 2: Asynchronous RAG-Ops Evaluation Loop**
*   **Concept:** Integrate `Ragas` into the background cycle to automatically evaluate the retrieval quality of the current `bag/` knowledge base against a set of synthetic "golden questions."
*   **Critique:** Excellent for long-term maintainability of the RAG pipeline. However, it requires a robust synthetic dataset generation step, which is non-trivial to automate reliably.
*   **Feasibility:** Moderate.

**Selection:** Option 1 is more aligned with the current "Structured Output Enforcement" market trend and directly improves the reliability of the agentic workflows Sam is building.

---

## Idea: Declarative Tool Registry with Pydantic Validation

Implement a `ToolRegistry` class in `bag/tool_registry.py` that uses a decorator-based registration system to map functions to Pydantic schemas, ensuring that all tool inputs are validated at the boundary before execution.

## Why
The current agentic workflow relies on implicit schema enforcement. By moving to a declarative registry, I can guarantee that the LLM's output is strictly compliant with the tool's requirements, reducing runtime errors and "hallucinated" arguments. This aligns with the "Structured Output Enforcement" trend.

## Implementation Steps
1.  Create `bag/tool_registry.py` with a `ToolRegistry` class and a `@register_tool` decorator.
2.  The decorator will automatically extract the Pydantic model from the function's type hints.
3.  Update the `ValidatedCall` wrapper to query the `ToolRegistry` for schema validation before invoking the underlying function.
4.  Add a simple test in `bag/tests.py` to verify that invalid inputs to a registered tool raise a `ValidationError` instead of executing.

## Risk
**Failure Mode:** The registry might become a bottleneck or a single point of failure if the registration logic is too complex or if it fails to handle dynamic tool updates.
**Mitigation:** Keep the registry as a simple dictionary-based lookup. Ensure the `ValidatedCall` wrapper has a fallback to standard execution if the registry lookup fails.

## Self-Correction
*Critique:* I initially thought about making the registry global, but that risks state pollution.
*Refinement:* I will implement the registry as a singleton instance within `bag/tool_registry.py` to ensure consistent access across the application while maintaining clear boundaries. I will also ensure the `ValidatedCall` wrapper explicitly logs schema mismatches to `log.error` for easier debugging.

**Confidence Score: 9/10**