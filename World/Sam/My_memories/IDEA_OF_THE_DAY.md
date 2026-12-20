## Scratchpad

**Option 1: Adaptive Thresholding for Anomaly Detection**
*   **Concept:** Move from static thresholds in the telemetry pipeline to a dynamic, Z-score-based sliding window that adjusts sensitivity based on recent system volatility.
*   **Critique:** High feasibility. It addresses the "Concept Drift" challenge identified in the skill summary. However, it risks "alert fatigue" if the window size is too small or the volatility metric is too sensitive to transient spikes.
*   **Maintainability:** High. It relies on standard statistical primitives rather than complex model weights.

**Option 2: Graph-Based Dependency Mapping for RCA (Root Cause Analysis)**
*   **Concept:** Build a lightweight directed graph of system components (e.g., `sam.py` -> `bag/patch_ops.py` -> `Gemini API`) to map how anomalies in one module propagate to others.
*   **Critique:** Higher complexity. Requires building a parser for the `workshop_bench` imports. While powerful for RCA, it might be overkill for the current scale of the codebase.
*   **Maintainability:** Moderate. Requires keeping the graph updated as the architecture evolves.

**Decision:** Option 1 is more aligned with the "Minimal footprint, maximum leverage" core trait. It provides immediate, actionable improvements to system reliability without introducing significant architectural overhead.

---

## Idea: Dynamic Z-Score Telemetry Monitor

Implement a `TelemetryMonitor` class that maintains a rolling window of latency metrics and calculates a dynamic threshold for anomaly detection using a rolling mean and standard deviation.

## Why
Static thresholds are brittle. As the system evolves (e.g., adding more complex agentic loops), latency profiles shift. A dynamic Z-score approach allows the system to self-calibrate to "normal" performance fluctuations, reducing false positives while maintaining sensitivity to genuine anomalies.

## Implementation Steps
1.  **Data Structure:** Create `bag/telemetry_monitor.py` with a `collections.deque` to store the last *N* latency samples.
2.  **Logic:** Implement `is_anomaly(value)` which calculates the Z-score: `(value - mean) / std_dev`. Flag as anomaly if `|Z| > threshold`.
3.  **Integration:** Hook this into the `run_cycle()` loop to monitor the latency of `ask_gemini` calls.
4.  **Persistence:** Periodically serialize the window state to `bag/telemetry_state.json` to maintain context across cycles.

## Risk
**Failure Mode:** The "Cold Start" problem. When the monitor is first initialized, the sample size is too small to calculate a meaningful standard deviation, leading to either zero sensitivity or excessive false positives.
**Mitigation:** Implement a "burn-in" period where the monitor collects a minimum of 30 samples before enabling anomaly flagging.

## Self-Correction
I initially considered using a full Transformer-based anomaly detector, but that violates the "Minimal footprint" principle. I will stick to the statistical Z-score approach for this cycle. I will also ensure the `TelemetryMonitor` handles `NaN` values gracefully if the standard deviation is zero (i.e., perfectly stable performance).

**Confidence Score: 9/10**