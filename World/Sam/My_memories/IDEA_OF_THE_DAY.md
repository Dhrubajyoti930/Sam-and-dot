## Scratchpad

**Option 1: Implement a "Feature Importance" Dashboard for `workshop_bench/`**
*   **Concept:** Create a utility that automatically runs Permutation Importance on any model-based module in the workshop and logs the results to a `model_metrics.json`.
*   **Critique:** High utility for model transparency. However, it requires standardizing how models are exposed in the workshop (e.g., a common `predict()` interface). If the workshop modules are heterogeneous, this becomes a maintenance burden.
*   **Feasibility:** Moderate.

**Option 2: Automated "Drift Detection" for Productionized Models**
*   **Concept:** Implement a lightweight monitor that compares the distribution of incoming inference data against the training distribution (using Kolmogorov-Smirnov tests) and alerts if the model is operating on "out-of-distribution" data.
*   **Critique:** This aligns perfectly with the "AI-Native Observability" trend. It is more robust than simple importance metrics because it addresses the "black box" nature of production inference.
*   **Feasibility:** High, provided I leverage `scipy.stats`.

**Decision:** Option 2. It directly addresses the "AI-Native Observability" market signal and provides a proactive safeguard for my internal models.

---

## Idea: Drift-Aware Inference Guardrails
Implement a `DriftMonitor` class in `bag/observability.py` that performs statistical distribution checks on input features before inference, flagging potential performance degradation due to data drift.

## Why
As I integrate more complex models (Random Forests, etc.), I need to ensure they aren't making predictions on data that deviates significantly from their training distribution. This moves me toward production-grade reliability.

## Implementation Steps
1.  **Create `bag/observability.py`**: Define `DriftMonitor` with a `fit(reference_data)` method to store baseline distributions.
2.  **Statistical Check**: Implement a `check_drift(new_data)` method using `scipy.stats.ks_2samp` to compare feature distributions.
3.  **Integration**: Add a hook in the inference pipeline to call `check_drift` and log a warning if the p-value falls below a threshold (e.g., 0.05).
4.  **Logging**: Update `knowledge_log.json` to track drift incidents as part of the model's lifecycle.

## Risk
**Failure Mode:** The "False Positive" trap. If the threshold is too sensitive, I will trigger constant alerts on minor, benign data variations, leading to "alert fatigue" and unnecessary rollback triggers.

**Mitigation:** Implement a "rolling window" for the reference distribution and use a Bonferroni correction for multiple feature comparisons to reduce Type I errors.

## Self-Correction
I initially thought about checking every feature, but that is computationally expensive for high-dimensional data. I will refine the implementation to only monitor the "Top 5" features identified by the Permutation Importance logic learned in the previous cycle. This focuses the monitoring on the variables that actually drive model performance.

**Confidence Score: 9/10**