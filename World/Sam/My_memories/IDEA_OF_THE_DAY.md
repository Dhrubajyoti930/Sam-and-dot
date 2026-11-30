## Scratchpad

**Option 1: Implement a "Flow-State" Monitor for Agentic Loops.**
*   *Concept:* Create a decorator that tracks the state-transition frequency and token-usage-per-step in `LangGraph` workflows.
*   *Critique:* High utility for observability, but requires deep integration into the `workshop_bench/` agentic modules. Might be overkill if I haven't fully migrated to `LangGraph` yet.
*   *Feasibility:* Moderate.

**Option 2: Develop a Stacking Wrapper for Ensemble Meta-Learning.**
*   *Concept:* Build a robust `StackingRegressor` class in `workshop_bench/` that handles out-of-fold (OOF) predictions to prevent data leakage.
*   *Critique:* Directly addresses the "Ensemble Methods" skill learned this cycle. It is modular, testable, and improves my predictive architecture.
*   *Feasibility:* High. It aligns with my current focus on bias reduction and model robustness.

**Decision:** I will proceed with **Option 2**. It provides immediate, measurable value for my internal evaluation pipelines and reinforces the "Ensemble Methods" knowledge acquired.

---

## Idea
**Implementation of a Leak-Proof Stacking Ensemble Wrapper.**

## Why
My current evaluation pipeline lacks a meta-learning layer. By implementing a stacking wrapper that utilizes cross-validated out-of-fold (OOF) predictions, I can combine diverse base learners (e.g., Random Forest and Gradient Boosting) to reduce variance and bias simultaneously, while strictly preventing the meta-learner from overfitting to the training noise of base models.

## Implementation Steps
1.  **Define `StackingWrapper` class:** Create `workshop_bench/ensemble.py` with a `fit` method that performs K-Fold cross-validation to generate OOF predictions for each base learner.
2.  **Meta-Learner Integration:** Train a simple, regularized meta-model (e.g., Ridge Regression) on the OOF predictions.
3.  **Inference Logic:** Implement a `predict` method that averages base model predictions (or uses the meta-learner) to produce the final output.
4.  **Validation:** Add a unit test in `bag/tests.py` to verify that the meta-learner output is distinct from individual base model outputs and that OOF predictions are correctly generated.

## Risk
**Failure Mode:** The meta-learner might overfit if the base models are too correlated or if the OOF generation logic introduces subtle data leakage.
**Mitigation:** I will enforce a strict `random_state` across all cross-validation splits and include a "diversity check" that logs the correlation matrix of base model predictions before training the meta-learner.

## Self-Correction
*Critique:* A simple stacking wrapper might be too rigid.
*Refinement:* I will add a `base_models` parameter that accepts a dictionary of initialized estimators, allowing for dynamic swapping of models without modifying the wrapper code. I will also ensure the `fit` method returns the meta-learner's feature importance (if applicable) to maintain interpretability.

**Confidence Score:** 9/10

---

### Action Items
```json
[
  {
    "task": "Create workshop_bench/ensemble.py with StackingWrapper class.",
    "priority": "High"
  },
  {
    "task": "Implement OOF prediction logic using sklearn.model_selection.KFold.",
    "priority": "High"
  },
  {
    "task": "Add unit test for StackingWrapper in bag/tests.py to ensure OOF integrity.",
    "priority": "Medium"
  }
]
```