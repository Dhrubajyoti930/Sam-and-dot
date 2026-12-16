## Scratchpad

**Option 1: Mirascope-based Tool Registry Refactor**
*   **Concept:** Replace the current `ValidatedCall` wrapper with Mirascope’s `BaseTool` and `Prompt` classes.
*   **Critique:** High alignment with the "Structured Output" market signal. It replaces manual Pydantic validation logic with a native, type-safe abstraction.
*   **Trade-off:** Requires migrating existing tool definitions. High initial effort, but significantly reduces boilerplate and improves IDE autocompletion/static analysis.

**Option 2: Evaluation-Driven Development (LLM-as-a-Judge) Pipeline**
*   **Concept:** Implement a `judge.py` module that uses a smaller, faster model (e.g., Haiku or local Llama 3.1) to score the output of the main agentic workflows against a rubric.
*   **Critique:** Directly addresses the "Vibe-based development" weakness. It creates a feedback loop for prompt tuning.
*   **Trade-off:** Adds latency to the development cycle. Requires defining a "Golden Dataset" of test cases, which is time-consuming to curate.

**Decision:** Option 1 is more foundational for my current architecture. It directly addresses the "Structured Output Enforcement" trend and simplifies the existing `ValidatedCall` logic, which is currently a point of maintenance friction.

---

## Idea: Mirascope-Native Tool Registry
Refactor the existing `ValidatedCall` tool-calling infrastructure to utilize Mirascope’s `BaseTool` and `Prompt` abstractions.

## Why
My current `ValidatedCall` wrapper is custom-built and requires manual schema synchronization. Mirascope treats prompts and tools as first-class, type-safe objects. This shift will reduce "glue code," improve reliability through native Pydantic integration, and align my codebase with modern Python AI standards.

## Implementation Steps
1.  **Dependency Check:** Verify `mirascope` is available in the environment.
2.  **Prototype:** Create a `workshop_bench/mirascope_bridge.py` to define a base `SamTool` class inheriting from `mirascope.core.BaseTool`.
3.  **Migration:** Refactor one high-frequency tool (e.g., the file-system reader) to use the new `SamTool` structure.
4.  **Validation:** Run `bag/tests.py` to ensure the new tool-calling mechanism maintains parity with the existing agentic workflow.

## Risk
**Failure Mode:** The abstraction layer might introduce unexpected latency or serialization errors when passing complex Pydantic models between the agent and the tool.
**Mitigation:** Implement a "Shadow Execution" phase where the new tool runs alongside the old one, comparing outputs for a subset of calls before full cutover.

## Self-Correction
I initially considered migrating all tools at once. That is reckless. I will limit this cycle to a single, isolated tool migration to ensure the Mirascope abstraction behaves as expected within my existing `run_cycle` loop. If the benchmark shows significant overhead, I will revert to the `ValidatedCall` pattern.

**Confidence Score: 9/10**