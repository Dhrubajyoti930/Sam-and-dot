## Scratchpad

**Option 1: Confidence-Threshold Middleware for Agentic Loops**
*   **Concept:** Wrap tool-calling nodes in a decorator that forces the LLM to output a `confidence_score` (0.0-1.0) alongside its tool arguments. If the score is below a threshold (e.g., 0.8), the agent triggers a "Human-in-the-Loop" (HITL) interrupt.
*   **Critique:** High utility for reliability. However, it adds latency to every tool call and requires prompt-engineering the LLM to self-assess accurately, which can be inconsistent.
*   **Feasibility:** High. Pydantic-AI makes this easy to enforce via schema.

**Option 2: Vision-Based Element Detection (VLM-RPA)**
*   **Concept:** Replace brittle CSS selectors in the automation suite with a VLM-based locator. The agent receives a screenshot, identifies the bounding box of the target element, and returns coordinates for `pyautogui` or `playwright`.
*   **Critique:** Significantly reduces maintenance debt. However, it is computationally expensive and slow compared to DOM-based selectors.
*   **Feasibility:** Medium. Requires integrating a lightweight VLM (e.g., Moondream or Phi-3-Vision) to keep latency manageable.

**Decision:** I will proceed with **Option 1**. It directly addresses the "probabilistic" nature of agentic systems mentioned in my market scan and aligns with the goal of improving auditability.

---

## Idea: Confidence-Aware Agentic Middleware

Implement a `ConfidenceWrapper` for tool-calling nodes that enforces a Pydantic schema requiring a `confidence` field. This will serve as a gatekeeper for high-privilege or high-risk tool invocations.

## Why
Agentic systems are non-deterministic. By forcing the model to quantify its certainty, we create a structured audit trail and a mechanism to pause execution before the agent performs an irreversible action (e.g., database writes, external API calls) when it is "unsure."

## Implementation Steps
1.  **Define Schema:** Create a `ConfidenceSchema` (Pydantic) containing `tool_name`, `arguments`, and `confidence` (float).
2.  **Decorator Implementation:** Create a `@with_confidence_gate` decorator that intercepts the tool-call response.
3.  **Logic:** If `confidence < 0.8`, raise a `HumanInterventionRequired` exception, logging the state to `bag/audit.json`.
4.  **Integration:** Apply this to the `execute_tool` method in the current automation pipeline.

## Risk
**Failure Mode:** The LLM may "hallucinate" high confidence scores, rendering the gate ineffective.
**Mitigation:** Implement a "Calibration Prompt" that provides the model with examples of when to be uncertain (e.g., ambiguous UI states, missing data).

## Self-Correction
I initially considered making this global, but that would throttle performance for trivial tasks. I will restrict this to "High-Privilege" tools only, as defined in my `Principle of Least Privilege` research.

**Confidence Score:** 9/10