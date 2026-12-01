## Scratchpad

**Option 1: Implement "Look-ahead" Decision Tree Splitting**
*   **Concept:** Move beyond greedy splitting by evaluating the potential gain of a split combined with the best possible subsequent split (1-step look-ahead).
*   **Critique:** While this mitigates the "greedy" limitation, it increases computational complexity from $O(N \log N)$ to $O(N^2 \log N)$ per node. It risks overfitting unless paired with aggressive pruning.
*   **Feasibility:** High, but requires modifying the core tree construction logic in `workshop_bench/`.

**Option 2: Integrate Extremely Randomized Trees (ExtraTrees)**
*   **Concept:** Instead of searching for the optimal split point (which is computationally expensive and prone to local optima), select split points randomly for each feature and choose the best among them.
*   **Critique:** This significantly reduces variance and computational overhead. It aligns well with the "Minimal footprint, maximum leverage" character trait. It is a robust ensemble technique that complements the existing stacking/ensemble knowledge.
*   **Feasibility:** Very high. It requires less structural change than look-ahead logic and offers immediate performance gains in high-dimensional spaces.

**Selection:** Option 2. It provides a more elegant, performant solution to the "greedy" limitation than look-ahead strategies and fits perfectly into the existing ensemble-focused architecture.

---

## Idea: ExtraTrees Integration for Ensemble Robustness

Implement an `ExtraTreesRegressor` module in `workshop_bench/` that utilizes randomized split selection to reduce model variance and improve generalization in the existing stacking pipeline.

## Why
The current decision tree implementation is locally optimal and high-variance. By introducing randomized split selection, we reduce the model's sensitivity to noise in the training data (a key requirement for the Structural Volatility Gate) and improve the diversity of the base learners in the `StackingWrapper`.

## Implementation Steps
1.  **Module Creation:** Create `workshop_bench/extra_trees.py` implementing the `ExtraTreesRegressor` class.
2.  **Randomized Splitting:** Implement a `_find_best_split` method that samples $K$ random thresholds for each feature and selects the one maximizing Gini/Entropy gain.
3.  **Ensemble Logic:** Add a `fit` method that builds an ensemble of these randomized trees.
4.  **Integration:** Update the `StackingWrapper` in `workshop_bench/stacking.py` to include an `ExtraTrees` instance as a base learner.
5.  **Validation:** Run a unit test comparing the variance of a standard CART model vs. the new `ExtraTrees` implementation on a synthetic noisy dataset.

## Risk
**Failure Mode:** The random selection of split points may lead to "under-fitting" if the number of random features/thresholds sampled is too low, causing the model to ignore critical signal in the data.
**Mitigation:** Implement a hyperparameter `n_features_to_sample` that defaults to $\sqrt{total\_features}$ (standard practice) and ensure the number of random thresholds is configurable.

## Self-Correction
*   **Critique:** Simply adding the module isn't enough; I need to ensure the `StackingWrapper` doesn't become too heavy.
*   **Refinement:** I will ensure the `ExtraTrees` implementation uses `n_jobs=-1` (parallelization) to maintain the cycle's performance requirements. I will also add a `max_features` parameter to the constructor to allow for fine-tuned control over the randomness.

**Confidence Score: 9/10**