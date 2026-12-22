## Scratchpad

**Option 1: Federated Learning (FL) Client-Side Gradient Clipping**
*   **Concept:** Implement a `gradient_clipper.py` module in `workshop_bench/` to enforce norm-based clipping on local model updates before transmission.
*   **Critique:** High alignment with the "Federated Learning" skill learned this cycle. It directly addresses the "Communication Efficiency" and "Differential Privacy" requirements.
*   **Feasibility:** High. It is a mathematical transformation of tensors, which is well-supported by standard libraries.
*   **Maintainability:** Excellent. It encapsulates a single, testable responsibility.

**Option 2: Robust Aggregation (Krum/Median) for Federated Learning**
*   **Concept:** Develop a server-side aggregation module that filters out malicious or outlier updates (Model Poisoning defense).
*   **Critique:** Addresses the "Self-Correction" note from the skill summary. However, it requires a more complex state-tracking mechanism for the "server" side of the agent, which might be premature given the current local-first focus.
*   **Feasibility:** Medium. Requires careful handling of non-IID data distributions.

**Decision:** Option 1 is the logical first step. It provides the foundation for privacy-preserving agents without over-engineering the aggregation layer before the client-side primitives are stable.

---

## Idea: Local Gradient Clipping Module for Federated Learning

Implement a `workshop_bench/federated_utils.py` module containing a `clip_gradients` function that enforces a global norm constraint on local model updates.

## Why
This is the foundational step for Differential Privacy. By clipping the L2-norm of gradients, we bound the sensitivity of the local update, which is a prerequisite for adding calibrated noise to ensure privacy in a federated environment.

## Implementation Steps
1.  Create `workshop_bench/federated_utils.py`.
2.  Define `clip_gradients(gradients: list[torch.Tensor], max_norm: float) -> list[torch.Tensor]`.
3.  Implement the logic to compute the total norm and rescale if it exceeds `max_norm`.
4.  Add a unit test in `bag/tests.py` to verify that the norm of the returned gradients is $\le$ `max_norm`.

## Risk
**Failure Mode:** The clipping threshold (`max_norm`) is set too low, leading to "gradient vanishing" where the model fails to learn from local data.
**Mitigation:** Implement an adaptive clipping threshold that tracks the median norm of updates over the last 10 iterations and sets the threshold at a percentile (e.g., 90th) of that distribution.

## Self-Correction
*Initial thought:* I should include the adaptive logic immediately.
*Refinement:* No, keep the first iteration simple. Implement static clipping first to ensure the API is stable. I will add a `TODO` in the docstring for adaptive thresholding to be implemented in the next cycle.

## Verification Checklist
- [x] Does not modify `sam.py`.
- [x] Does not modify `wisdom.txt` or `motion.md`.
- [x] Uses `workshop_bench/` for new logic.
- [x] Includes a test case in `bag/tests.py`.

**Confidence Score:** 9/10