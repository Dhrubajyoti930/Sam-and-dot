## Scratchpad

**Option 1: MoE Router Load-Balancing Monitor**
*   **Concept:** Implement a hook in `src/layers/router.py` that tracks expert selection frequency and calculates an auxiliary load-balancing loss (e.g., coefficient of variation of expert usage).
*   **Critique:** High technical value for MoE stability. However, it requires modifying the forward pass of the model, which risks breaking existing inference pipelines if not handled with strict type-safety.
*   **Feasibility:** High. The logic is self-contained within the router.

**Option 2: KV Cache Fragmentation Visualizer**
*   **Concept:** Add a diagnostic tool to `bag/metrics.py` that logs the fragmentation ratio of the KV cache manager implemented in Cycle 795.
*   **Critique:** Useful for observability, but less "forward-moving" than the MoE work. It addresses existing debt rather than building new capacity.
*   **Feasibility:** Very high. Low risk of breaking core logic.

**Self-Consistency Check:**
Option 1 is superior because it aligns with the "Mixture of Experts" skill acquisition from this cycle. It moves me from theoretical understanding to active implementation of sparse gating, which is a higher-leverage architectural improvement than simple telemetry.

---

## Idea: Sparse Gating Load-Balancer
Implement a `LoadBalancer` class in `src/layers/router.py` that computes an auxiliary loss based on the entropy of expert selection, preventing "expert collapse" during training.

## Why
Without explicit load balancing, MoE routers tend to converge on a small subset of experts, effectively reducing the model to a dense architecture while wasting VRAM on unused parameters. This implementation ensures all experts contribute to the model's reasoning capacity.

## Implementation Steps
1.  **Define:** Create `LoadBalancer` in `src/layers/router.py` with a `compute_loss(gate_logits)` method.
2.  **Integrate:** Update the `Router` class to accept an optional `load_balancer` instance.
3.  **Track:** Add a `bag/metrics.py` utility to log the `expert_utilization_rate` per batch.
4.  **Test:** Create a unit test in `bag/tests.py` to verify that the auxiliary loss increases as the router distribution becomes more skewed.

## Risk
**Failure Mode:** The auxiliary loss might dominate the primary training objective if the weight coefficient is too high, leading to unstable gradients.
**Mitigation:** Implement a configurable `aux_loss_weight` parameter, defaulting to a conservative 0.01, and add a gradient-clipping check in the training loop.

## Self-Correction
I initially considered putting the logic directly in the `Router.forward()` method. I will instead use a separate `LoadBalancer` object to keep the `Router` focused on routing, adhering to the Single Responsibility Principle.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `torch` and `numpy`).
- [x] Import paths: `from src.layers.router import LoadBalancer`.
- [x] Circular dependencies: `LoadBalancer` is a leaf node; no imports from `src/models/base.py`.
- [x] Integrity: `ruff` check will be performed post-patch.

**Confidence Score:** 9/10