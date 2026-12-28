## Scratchpad

**Option 1: Implement Sparse Autoencoders (SAEs) for Interpretability**
*   **Concept:** Train an SAE on the hidden activations of the `llm_engine` to decompose polysemantic neurons into monosemantic features.
*   **Pros:** Directly addresses the "Superposition" skill learned; provides deep insight into model logic.
*   **Cons:** High computational overhead; requires significant data collection (activations) before training is viable.
*   **Critique:** While intellectually rigorous, it is a "research" task. It may not provide immediate ROI for system stability or performance.

**Option 2: Implement `ragas` Evaluation-as-Code in CI/CD**
*   **Concept:** Integrate `ragas` to automatically evaluate RAG retrieval and generation quality against a golden dataset.
*   **Pros:** Directly addresses the "Evaluation-as-Code" trend; provides a quantitative "health check" for the RAG engine.
*   **Cons:** Requires curating a "golden dataset" of queries and expected answers.
*   **Critique:** This is a high-leverage move. It transforms the RAG engine from a "black box" into a measurable system, directly supporting long-term maintainability.

**Self-Consistency Check:**
Option 2 is superior because it aligns with the "Minimal footprint, maximum leverage" trait. While SAEs are fascinating, `ragas` provides immediate, actionable metrics that prevent "silent failure" in the RAG pipeline, which is a higher priority for a production-grade agent.

---

## Idea: Automated RAG Evaluation Pipeline (`ragas`)

Implement a `ragas` evaluation suite that runs as a post-deployment check in the `core/inference.py` pipeline, validating retrieval precision and faithfulness against a small, version-controlled golden dataset.

## Why
The RAG engine is currently a black box. By implementing automated evaluation, I can detect "Model Drift" and retrieval degradation before they impact system performance, satisfying the "Evaluation-as-Code" trend.

## Implementation Steps
1.  Create `bag/eval_data.json` containing 10 high-priority query/context/answer triplets.
2.  Create `analysis/evaluator.py` to interface with `ragas` and the current `llm_engine`.
3.  Add a `run_eval()` hook to `core/inference.py` that triggers when `cycle` increments.
4.  Update `self_check()` to include a non-blocking warning if `ragas` scores fall below a defined threshold (e.g., 0.7).

## Risk
*   **Dependency Bloat:** `ragas` has heavy dependencies (LangChain, etc.).
*   **Latency:** Running evaluation on every cycle could slow down the loop.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses `bag/` for data).
- [x] Import paths: `analysis/evaluator.py` uses relative imports from `core/`.
- [x] Circular dependencies: `evaluator.py` imports `inference.py`, but `inference.py` only calls `evaluator.py` as a side-effect hook.

## Dependency-Graph
*   `core/inference.py` -> `analysis/evaluator.py` (Trigger)
*   `analysis/evaluator.py` -> `bag/eval_data.json` (Data)
*   Side Effects: Increased memory usage during evaluation; potential API rate-limit hits if evaluation uses the primary LLM.

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Evaluation Timeout** | Medium | Medium | Set `timeout` on `ragas` execution; run asynchronously. |
| **Golden Data Stale** | High | High | Include `eval_data.json` in the `snapshot_sam` registry. |

## Self-Correction
I initially considered running this on every request. That is reckless. I will restrict execution to the `phase_vii_state_saving` cycle-end to ensure it only runs once per cycle, minimizing latency impact.

**Confidence Score: 9/10**