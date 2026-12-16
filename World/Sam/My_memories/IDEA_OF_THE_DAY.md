## Scratchpad

**Option 1: Asynchronous Tool Execution Engine**
*   **Concept:** Refactor the current agentic tool-calling loop to utilize `asyncio.gather` for parallel tool execution.
*   **Critique:** High performance gain for multi-step research tasks. However, it introduces complexity in state management (race conditions on shared memory).
*   **Feasibility:** High, given Agno's `async` support.
*   **Maintainability:** Moderate; requires careful handling of `async` context managers.

**Option 2: Pydantic-Driven Schema Registry**
*   **Concept:** Centralize all tool definitions into a single `registry.py` using Pydantic models, ensuring strict type enforcement across all agents.
*   **Critique:** Eliminates "stringly-typed" tool definitions. Improves reliability significantly.
*   **Feasibility:** Very high.
*   **Maintainability:** Excellent; decouples tool logic from agent orchestration.

**Selection:** Option 2 is the superior foundational step. It directly addresses the "Structured Output Enforcement" market signal and prepares the architecture for the parallel execution planned in Option 1.

---

## Idea: Pydantic-Driven Tool Registry
Transition all agent tool definitions from loose function signatures to a centralized, Pydantic-validated `registry.py`.

## Why
Current tool definitions rely on implicit schema parsing. By moving to a Pydantic-based registry, we enforce strict input/output contracts at the framework level. This reduces hallucination, simplifies debugging, and aligns with the "Structured Output Enforcement" trend.

## Implementation Steps
1.  **Create `bag/tool_registry.py`**: Define Pydantic models for all existing tool inputs.
2.  **Refactor `sam.py`**: Update the agent initialization to import tools from the registry rather than defining them inline.
3.  **Schema Validation**: Implement a decorator in the registry that validates tool outputs against the defined Pydantic models before returning them to the agent.

## Risk
**Failure Mode:** The agent may struggle to map complex nested Pydantic models if the LLM's context window is cluttered.
**Mitigation:** Keep Pydantic models flat and highly descriptive. Use `Field` descriptions to provide the LLM with clear instructions on expected values.

## Self-Correction
*Critique:* I initially considered making the registry dynamic, but that adds unnecessary runtime overhead.
*Refinement:* I will use static Pydantic models. This ensures the schema is validated at compile-time/load-time, keeping the agent loop lean and fast.

**Confidence Score: 9/10**