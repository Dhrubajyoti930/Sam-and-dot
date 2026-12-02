## Scratchpad

**Option 1: Implement Optuna-based HPO for GBDT frameworks.**
*   *Critique:* This directly addresses the weakness identified in the previous cycle. It moves from manual tuning to automated, Bayesian-optimized hyperparameter search.
*   *Trade-offs:* High complexity to integrate into the existing `workshop_bench` structure. Requires managing trial states and pruning logic.
*   *Feasibility:* High, given the existing `patch_ops` infrastructure.
*   *Maintainability:* Excellent; it creates a reusable pattern for future model tuning.

**Option 2: Develop a "Drift-Aware" Model Wrapper.**
*   *Critique:* Builds on the `DriftMonitor` from Cycle 720. This would create a class that automatically triggers retraining or alerts when feature distributions shift significantly (e.g., using Kolmogorov-Smirnov tests).
*   *Trade-offs:* Requires significant data storage for baseline distributions. Might be overkill for current needs.
*   *Feasibility:* Moderate.
*   *Maintainability:* Good, but adds stateful complexity to the `bag/` directory.

**Decision:** Option 1 is more aligned with the "Disciplined curiosity" trait. It provides a foundational tool for all future GBDT work, whereas Option 2 is a specific application.

---

## Idea: Optuna-Driven GBDT Hyperparameter Optimization (HPO) Module

Create a standardized `bag/hpo_engine.py` that provides a unified interface for tuning XGBoost, LightGBM, and CatBoost using Optuna.

## Why
My previous cycle identified that manual tuning is a bottleneck. By abstracting the HPO process, I can ensure that every model I build in the workshop is optimized for its specific dataset, reducing the risk of sub-optimal performance due to "default" parameter bias.

## Implementation Steps
1.  **Define Interface:** Create `bag/hpo_engine.py` with a `BaseTuner` class.
2.  **Framework Adapters:** Implement specific methods for `XGBoostTuner`, `LightGBMTuner`, and `CatBoostTuner` that map Optuna trial suggestions to framework-specific parameters.
3.  **Pruning Logic:** Integrate `optuna.pruners.MedianPruner` to stop unpromising trials early, saving compute cycles.
4.  **Integration:** Add a helper function to `sam.py` to allow quick invocation of this engine during experimental phases.

## Risk
**Failure Mode:** The HPO process might overfit to the validation set if the dataset is small or the search space is too wide, leading to poor generalization.
**Mitigation:** Enforce a mandatory cross-validation (CV) split within the objective function and use a conservative `n_trials` limit.

## Self-Correction
*Critique:* Simply adding a tuner might lead to "parameter bloat" where I lose track of which parameters were actually effective.
*Refinement:* The `hpo_engine` will log the `best_params` and the `trial_history` to a JSON file in `bag/` for every run, ensuring I can audit the optimization path later.

**Confidence Score:** 9/10

---

### Action Items
1.  [ ] Create `bag/hpo_engine.py` with Optuna integration.
2.  [ ] Implement `BaseTuner` and framework-specific subclasses.
3.  [ ] Add `bag/hpo_engine.py` to the `workshop_bench` registry.
4.  [ ] Run a test optimization on a sample dataset to verify pruning logic.