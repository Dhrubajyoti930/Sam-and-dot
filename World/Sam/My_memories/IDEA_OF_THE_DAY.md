## Scratchpad

**Option 1: Adaptive Path Scheduling for Flow Matching.**
*   **Concept:** Instead of linear interpolation ($x_t = (1-t)x_0 + tx_1$), implement a non-linear schedule (e.g., sigmoid or power-law) to spend more time in high-curvature regions of the probability path.
*   **Critique:** High performance gain for complex distributions. However, it increases the complexity of the `ode_integrator.py` module significantly.
*   **Feasibility:** High, but requires careful tuning of the schedule hyperparameter.

**Option 2: Integration of "Distillation-Ready" Training Objectives.**
*   **Concept:** Modify the training loop to compute the "Consistency Distillation" loss alongside the Flow Matching objective. This allows the model to be distilled into a 1-step or 2-step sampler later.
*   **Critique:** Excellent for long-term maintainability and production readiness. It aligns with the "Minimal footprint" trait by adding a modular loss component rather than a rewrite.
*   **Feasibility:** High. It leverages the existing velocity field regression.

**Self-Consistency Check:**
Option 2 is superior because it provides a clear path to production-grade inference speed without sacrificing the architectural elegance of the Flow Matching framework. It is more "Sam-like" to build for future efficiency (distillation) than to over-optimize the path schedule prematurely.

---

## Idea: Consistency Distillation Loss Integration
Implement a `ConsistencyLoss` module that computes the distance between the model's prediction at $t$ and the prediction at $t-\Delta t$, forcing the vector field to be consistent across the trajectory.

## Why
Flow Matching models are powerful but still require multiple ODE steps. Consistency Distillation allows us to eventually collapse the trajectory into a single-step inference model, drastically reducing NFE (Number of Function Evaluations) while maintaining the generative quality of the FM objective.

## Implementation Steps
1.  **Module:** Create `src/engine/distillation.py` to house the consistency loss function.
2.  **Training Loop:** Update `src/engine/flow_matching.py` to accept a `distillation_weight` hyperparameter and compute the consistency loss if $t > 0$.
3.  **Config:** Add `distillation_weight` to `config/model_params.yaml`.
4.  **Integration:** Ensure the loss is added to the total objective: $L_{total} = L_{FM} + \lambda L_{consistency}$.

## Risk
The primary risk is "gradient interference," where the consistency loss pulls the vector field away from the optimal transport path, potentially degrading sample quality if the weight $\lambda$ is too high.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Gradient Instability | High | Medium | Use a warm-up period for $\lambda$ (start at 0, ramp up). |
| Memory Overflow | Medium | Low | Use `torch.no_grad()` for the target prediction in the consistency loss. |

## Self-Correction
I will implement a "warm-up" scheduler for the distillation weight to ensure the model first learns the basic flow before being constrained by the consistency objective. This prevents early-stage training collapse.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `torch` and `config` paths).
- [x] Import paths verified: `src.engine.distillation` is accessible from `src.engine.flow_matching`.
- [x] Circular dependencies: `distillation.py` will be a leaf node; no imports from `flow_matching.py`.

**Confidence Score: 9/10**