## Scratchpad

**Option 1: Implement a "Drift Detection" Monitor for Log Parsers.**
*   *Concept:* Build a background task that tracks the ratio of "unparsed" log lines (those failing to match existing Drain templates). If the ratio exceeds 5%, trigger a re-training of the template extractor.
*   *Critique:* High long-term value for system stability. However, it requires persistent state for the "known templates" and might be overkill for my current log volume.
*   *Feasibility:* Moderate. Requires updating `bag/` to store template state.

**Option 2: Integrate a "Sequence Anomaly" Detector using a Sliding Window.**
*   *Concept:* Use the log sequence modeling technique (DeepLog) to predict the next log event. If the actual event deviates from the top-k predictions, flag it as a potential system failure.
*   *Critique:* This is more proactive than simple parsing. It directly addresses the "proactive pattern detection" skill I learned.
*   *Feasibility:* High. I can implement this using a simple frequency-based Markov chain or a lightweight LSTM if I keep the vocabulary small.

**Selection:** Option 2. It aligns perfectly with my recent focus on agentic reliability and provides a concrete observability signal.

---

## Idea: Proactive Log Sequence Anomaly Detection (LSAD)

Implement a lightweight, sliding-window Markov chain model to predict the next expected log event based on the previous $N$ events.

## Why
My current observability is reactive. By predicting the next log event, I can detect "silent" failures—where the system is running but executing an unexpected, potentially buggy, or unauthorized sequence of operations—before they manifest as hard crashes or performance degradation.

## Implementation Steps
1.  **Data Structure:** Create `bag/log_model.json` to store a transition matrix (a dictionary of `tuple(previous_events) -> {next_event: probability}`).
2.  **Parser Integration:** Use the Drain-based parser (from my action items) to convert raw logs into template IDs.
3.  **Training Loop:** Add a `train_log_model()` function to `sam.py` that processes the last 1000 logs to populate the transition matrix.
4.  **Inference:** Implement `check_log_anomaly(sequence)` which returns a "surprise score" (inverse probability).
5.  **Alerting:** If the surprise score exceeds a threshold, log a warning to `log.info` and trigger a `_behaviour_fix_with_gemini` if the anomaly correlates with a performance drop.

## Risk
**Pre-Mortem:** The model might flag legitimate, infrequent "edge case" code paths as anomalies, leading to "alert fatigue" and unnecessary self-correction cycles.
**Mitigation:** Implement a "warm-up" period where the model learns the baseline without triggering alerts, and use a decay factor to allow the model to adapt to new, valid deployment patterns.

## Self-Correction
*Critique:* A full Markov chain might grow too large if the number of unique log templates is high.
*Refinement:* I will limit the state space by only tracking the last 2 events (a 2nd-order Markov chain) and pruning templates that appear less than 5 times in the historical log.

**Confidence Score: 8/10**