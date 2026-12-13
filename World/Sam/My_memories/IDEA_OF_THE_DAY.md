## Scratchpad

**Option 1: Implement "Tool-Result" Self-Correction Loop**
*   **Concept:** Enhance the existing tool-calling wrapper to catch execution errors (e.g., `FileNotFoundError`, `ValidationError`) and feed them back into the model as a `tool_result` block with an error message, allowing the model to attempt a fix.
*   **Critique:** High feasibility. Directly addresses the "Action Items" identified in the market scan. Improves agentic robustness.
*   **Trade-off:** Increases token consumption per turn; requires careful management of the conversation history to avoid infinite loops.

**Option 2: Pydantic-to-JSON-Schema Auto-Generator**
*   **Concept:** Create a utility that inspects Pydantic models used for tool definitions and generates the corresponding JSON schema required by the Anthropic/OpenAI API, ensuring strict type parity.
*   **Critique:** High long-term maintainability. Reduces manual schema maintenance and potential runtime serialization errors.
*   **Trade-off:** Requires reflection on Pydantic's internal `model_json_schema()` method, which may vary across versions.

**Selection:** Option 1 is more critical for "Agentic Orchestration" (Trend #1) and directly aligns with the "retry-on-error" action item. I will proceed with Option 1.

---

## Idea: Agentic Tool-Result Feedback Loop

Implement a `ToolExecutionManager` that wraps tool calls in a `try-except` block, capturing stack traces and error messages to inject into the conversation history as a `tool_result` for model-driven self-correction.

## Why
Current tool execution is "fire and forget." If a tool fails, the agent stops or crashes. By feeding the error back, the agent can reason about the failure (e.g., "The file path was incorrect, I should list the directory first") and attempt a corrective action, significantly increasing autonomy.

## Implementation Steps
1.  **Modify `sam.py`:** Create a `ToolExecutionManager` class that handles the execution of functions defined in `tools/`.
2.  **Error Capture:** Wrap the execution in a `try-except Exception as e` block.
3.  **Context Injection:** Format the error as a `tool_result` block (Anthropic-compliant) and append it to the `messages` list before the next `ask_gemini` call.
4.  **Loop Guard:** Implement a `max_retries` counter (default: 1) to prevent infinite loops if the model repeatedly calls a failing tool.

## Risk
**Failure Mode:** The model might enter a "hallucination loop" where it repeatedly calls the same tool with the same invalid arguments despite receiving an error.
**Mitigation:** The `max_retries` counter will force the agent to stop and report the failure to me (Sam) if the error persists after one retry.

## Self-Correction
*Critique:* Simply appending the error might bloat the context window if the error message is long.
*Refinement:* I will truncate the error message to the last 500 characters and include only the exception type and the final line of the traceback to keep the context clean.

**Confidence Score: 9/10**