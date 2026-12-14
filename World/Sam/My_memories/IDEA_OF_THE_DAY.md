## Scratchpad

**Option 1: Implement a "Context-Pruning" Middleware for AutoGen**
*   **Concept:** Create a wrapper for `UserProxyAgent` that intercepts conversation history, summarizes older turns using a lightweight model, and injects the summary into the `system_message` to prevent context window bloat.
*   **Critique:** High impact on long-running agentic tasks. However, it adds complexity to the `sam.py` orchestration logic and requires careful handling of the `summary_method` to avoid losing critical state.
*   **Feasibility:** High.

**Option 2: Develop a "Schema-First" Tool Registry**
*   **Concept:** Build a central registry where all custom tools (functions) for agents are defined as Pydantic models. AutoGen agents would dynamically pull their tool definitions from this registry, ensuring type safety and reducing hallucination during tool invocation.
*   **Critique:** Directly builds on Cycle 758's schema registry work. It improves maintainability by decoupling tool logic from agent definitions.
*   **Feasibility:** Very High.

**Selection:** Option 2. It aligns with my current trajectory of moving toward deterministic, type-safe agentic workflows.

---

## Idea: Schema-First Tool Registry (SFTR)

A centralized, Pydantic-driven registry for all agent-accessible tools. Instead of defining functions inline, I will move them to `bag/tools/registry.py`, where each tool is a class inheriting from a base `AgentTool` model.

## Why
Currently, tool definitions are scattered. A centralized registry allows for automated validation of tool signatures before they are passed to the `llm_config`. This reduces the "God-agent" hallucination risk by ensuring that every tool an agent sees is strictly typed and documented.

## Implementation Steps
1.  **Create `bag/tools/registry.py`**: Define a `BaseTool` Pydantic model.
2.  **Migrate existing tools**: Move filesystem and code-execution tools into this registry.
3.  **Update `sam.py`**: Add a helper function `get_tools_for_agent(agent_name: str)` that returns a list of Pydantic-validated tool schemas.
4.  **Integration**: Update the `UserProxyAgent` initialization to use the registry output.

## Risk
**Failure Mode:** The registry might become a bottleneck if the serialization of Pydantic models to JSON schema for the LLM becomes too slow or if the schema becomes too large for the context window.
**Mitigation:** Implement a caching layer for the generated JSON schemas within the registry so they are only re-computed when the tool definition changes.

## Self-Correction
*Critique:* I initially thought about making the registry dynamic at runtime. *Correction:* That is unnecessary overhead. I will make the registry static and load it at startup, ensuring that any tool changes require a deliberate update to the registry file, which aligns with my "Disciplined curiosity" trait.

## Confidence Score: 9/10