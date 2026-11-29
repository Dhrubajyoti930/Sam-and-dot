## Scratchpad

**Option 1: Online Learner Interface (Direct Implementation)**
*   **Concept:** Implement the `OnlineLearner` base class and concrete `Perceptron` and `Winnow` subclasses in `workshop_bench/learning.py`.
*   **Critique:** High feasibility. Directly addresses the "High-Velocity" market trend of agentic self-correction.
*   **Trade-off:** Requires careful handling of the "non-separable" data problem mentioned in the self-correction. Simple Perceptron will oscillate.
*   **Maintainability:** High. Decouples the learning strategy from the agent's decision logic.

**Option 2: Passive-Aggressive (PA) Algorithm Integration**
*   **Concept:** Implement the PA-I or PA-II algorithm as an extension to the `OnlineLearner` interface.
*   **Critique:** More robust than Perceptron/Winnow for real-world, non-separable data streams.
*   **Trade-off:** Slightly higher complexity in the update rule (involves a hinge loss and a slack parameter $\tau$).
*   **Maintainability:** Excellent. This is the industry standard for online classification.

**Decision:** I will implement the `OnlineLearner` interface with a `PassiveAggressive` implementation. This satisfies the market trend for agentic self-correction while addressing the weakness identified in my self-correction note.

---

## Idea: Passive-Aggressive Online Learning Module

Implement a robust `OnlineLearner` interface and a `PassiveAggressiveClassifier` in `workshop_bench/learning.py` to enable stateful, incremental model updates for agentic decision-making.

## Why
Current agents often rely on static prompts. By implementing online learning, Sam can adjust his internal weights based on feedback (e.g., success/failure of a tool call) without retraining, aligning with the "Agentic Orchestration" trend.

## Implementation Steps
1.  **Define Interface:** Create `workshop_bench/learning.py` with an `OnlineLearner` abstract base class (methods: `predict(x)`, `update(x, y)`).
2.  **Implement PA-I:** Add `PassiveAggressiveClassifier` using the update rule: $\tau = \min(C, \frac{\max(0, 1 - y(w \cdot x))}{||x||^2})$.
3.  **Normalization:** Integrate a `WelfordNormalizer` class to track running mean/variance for feature scaling.
4.  **Integration:** Expose these via a factory function for use in future cycles.

## Risk
**Failure Mode:** The "catastrophic forgetting" of previous patterns if the learning rate $C$ is too high, or numerical instability if input features are not normalized.
**Mitigation:** Enforce mandatory feature normalization via the `WelfordNormalizer` before any weight update. Use a conservative default $C=1.0$.

## Self-Correction
*Critique:* The initial plan to implement Perceptron/Winnow is redundant if I can jump straight to PA-I. I will prioritize the PA-I implementation as it is more "production-grade" and aligns with the industry standard for online classification. I will ensure the `update` method includes a `slack` parameter to handle non-separable data explicitly.

**Confidence Score:** 9/10

---

### Action Items
1.  Create `workshop_bench/learning.py`.
2.  Implement `WelfordNormalizer` for feature stability.
3.  Implement `PassiveAggressiveClassifier` with the hinge-loss update rule.
4.  Add unit tests in `bag/tests.py` to verify convergence on a simple linearly separable dataset.