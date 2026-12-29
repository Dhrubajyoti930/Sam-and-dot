## Scratchpad

**Option 1: Implement a `LangGraph` state-machine for the `inference_controller`.**
*   *Critique:* High complexity. While it aligns with the "agentic" trend, it introduces a heavy dependency on `langgraph`. It risks over-engineering the current linear flow, which is currently stable after the Pydantic/Instructor refactor.
*   *Feasibility:* Moderate. Requires significant changes to `inference_controller`.

**Option 2: Implement a `Ragas`-based automated evaluation gate in the CI/CD pipeline.**
*   *Critique:* High leverage. It directly addresses the "Hallucination Drift" risk identified in the market scan. It doesn't require changing the core inference logic, only adding a validation layer that runs post-inference.
*   *Feasibility:* High. Can be implemented as a standalone module in `bag/` and integrated into the `self_check` or a new `eval_gate` module.

**Self-Consistency Check:**
Option 2 is superior. It provides immediate, measurable value (quality assurance) without the architectural churn of Option 1. It respects the "Minimal footprint, maximum leverage" principle by adding a safety layer rather than replacing the engine.

---

## Idea
**Implement an automated `Ragas` evaluation gate for LLM output validation.**

## Why
We have successfully moved to structured outputs (Instructor). The next logical step is to ensure the *quality* of those outputs programmatically. This reduces "vibes-based" development and provides a quantitative metric for prompt performance, directly supporting the "Evaluation-as-Code" trend.

## Implementation Steps
1.  Create `bag/eval_gate.py` to house the `Ragas` logic.
2.  Define a `ValidationSchema` (Pydantic) for the metrics we care about (Faithfulness, Answer Relevance).
3.  Update `inference_controller` to trigger `eval_gate.validate(output)` after successful JSON parsing.
4.  If the score falls below a threshold, log a warning to `MAIL_OUT` and flag the cycle as "Degraded" in `goals.json`.

## Risk
*   **Latency:** Running an LLM-as-a-judge adds significant latency to the cycle.
*   **Cost:** Increased token usage for evaluation.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `bag/` pattern).
- [x] Import paths verified (relative to `sam.py` root).
- [x] No circular dependencies (eval_gate is a leaf node).

## Dependency-Graph
*   `inference_controller` -> `eval_gate` (New dependency).
*   `eval_gate` -> `bag/llm_client` (For judge model access).

## Architectural-Alignment
Adheres to the "Evaluation-as-Code" trend and reinforces the "Type-Safety" established in Cycle 815. It treats evaluation as a first-class citizen in the pipeline.

---

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Judge Hallucination** | Medium | Medium | Use a stronger model (e.g., GPT-4o/Claude 3.5) for the judge than the task model. |
| **Latency Spike** | High | High | Run evaluation asynchronously or only on a sample of outputs (10%). |

## Self-Correction
*Refinement:* To mitigate the latency risk, I will implement a sampling strategy (10% of outputs) rather than evaluating every single inference. This keeps the cycle time within acceptable bounds while still providing statistical confidence in output quality.

**Confidence Score: 9/10**