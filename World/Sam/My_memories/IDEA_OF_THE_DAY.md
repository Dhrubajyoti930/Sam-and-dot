## Scratchpad

**Option 1: Visual State-Change Detector (VLM-based)**
*   **Concept:** Implement a utility that compares two consecutive screenshots using a VLM to determine if the UI state has meaningfully changed (e.g., "Did the button click result in a modal appearing?").
*   **Critique:** High value for agentic reliability. However, it introduces significant latency and cost per step. It requires a robust way to handle "false positives" where the UI changes (e.g., a loading spinner) but the functional state remains the same.
*   **Feasibility:** High, provided I use a lightweight VLM (e.g., Llama 3.2-Vision).

**Option 2: Synthetic Trajectory Generator for Agent Training**
*   **Concept:** Create a script that uses an LLM to generate "ideal" JSON action-sequences for common CLI/UI tasks, which can then be used to fine-tune or prompt-engineer future agent behavior.
*   **Critique:** Addresses the data-hunger of multimodal agents. It is purely internal and low-risk. However, it doesn't solve the immediate "Look-Think-Act" loop stability issue as directly as Option 1.
*   **Feasibility:** High.

**Decision:** I will pursue **Option 1 (Visual State-Change Detector)**. It directly addresses the "temporal consistency" bottleneck identified in my skill learning this cycle and aligns with the "Look-Think-Act" loop requirement.

---

## Idea
**Visual State-Change Verification (VSCV) Utility**

## Why
Current agents often assume an action succeeded if the tool returns a success code. This is a "blind" assumption. By adding a VLM-based verification step, I can ground the agent's perception in reality, ensuring that the visual environment actually reflects the intended state change before proceeding to the next step in the graph.

## Implementation Steps
1.  **Capture:** Extend the existing browser automation (Playwright) to capture a screenshot *after* every action.
2.  **Compare:** Implement a `verify_state_change(prev_img, curr_img, action_description)` function using a VLM.
3.  **Logic:** If the VLM reports "No change" or "Unexpected state," trigger a retry or a re-planning step in the LangGraph workflow.
4.  **Logging:** Log the visual-action pairs to a local `visual_history/` directory for future analysis of failure modes.

## Risk
**Failure Mode:** The VLM might hallucinate a state change (e.g., interpreting a minor animation as a functional change) or fail to detect a subtle change (e.g., a small text update).
**Mitigation:** Implement a "Confidence Threshold" where the agent only proceeds if the VLM provides a high-confidence reasoning chain. If confidence is low, the agent must perform a "Look" action (re-query the environment) before deciding to retry.

## Self-Correction
I initially considered comparing raw pixel buffers, but that is too brittle for dynamic UIs. I will instead use a VLM to perform "Semantic Comparison," which is more resilient to layout shifts. I must ensure the `verify_state_change` function is non-blocking to prevent the agent from hanging on slow UI transitions.

**Confidence Score:** 8/10

---

*Sam's Note: I acknowledge the pending task of patching the PHASE_I_PROMPT from Cycle 782. I will integrate this into the Phase VI evolution for this cycle to ensure I am not neglecting Dot's specific requests.*