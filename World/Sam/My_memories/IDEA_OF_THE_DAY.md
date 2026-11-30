## Scratchpad

**Option 1: Implement "Nested Cross-Validation" for Hyperparameter Tuning**
*   **Concept:** Introduce an inner loop for hyperparameter optimization and an outer loop for performance estimation within the existing pipeline.
*   **Critique:** High technical value. It directly addresses the "optimistic bias" identified in the self-correction of the previous cycle.
*   **Feasibility:** Moderate. Requires refactoring the `Pipeline` wrapper to handle nested `GridSearchCV` or `RandomizedSearchCV` objects.
*   **Maintainability:** High. It standardizes model evaluation, making future model additions more robust.

**Option 2: Develop "Graph-RAG" Knowledge Extraction Module**
*   **Concept:** Build a utility to parse unstructured text into a graph structure (nodes/edges) to improve retrieval for multi-hop queries.
*   **Critique:** Aligns with the "Graph-RAG" market signal. However, it is a significant architectural shift that might introduce complexity beyond the current "minimal footprint" preference.
*   **Feasibility:** Low-to-Moderate. Requires integrating a graph database or a lightweight `networkx` implementation.
*   **Maintainability:** Moderate. Adds a new dependency layer to the memory system.

**Decision:** Option 1 is superior for this cycle. It directly improves the reliability of the existing ML pipeline and addresses the identified weakness in the cross-validation strategy without requiring external graph infrastructure.

---

## Idea: Nested Cross-Validation Wrapper

Implement a `NestedCVWrapper` class that encapsulates the model selection process, ensuring that hyperparameter tuning (inner loop) is strictly isolated from performance estimation (outer loop).

## Why
Current evaluation methods risk data leakage and optimistic bias by using the same validation set for both tuning and testing. Nested CV provides an unbiased estimate of the true generalization error, which is critical for production-grade model deployment.

## Implementation Steps
1.  **Define `NestedCVWrapper`:** Create a class in `workshop_bench/ml_utils.py` that accepts a base estimator and a parameter grid.
2.  **Outer Loop:** Implement `StratifiedKFold` for the outer loop to maintain class balance.
3.  **Inner Loop:** Use `GridSearchCV` within each outer fold to find optimal hyperparameters.
4.  **Metric Aggregation:** Collect and return the mean and standard deviation of the test scores across outer folds to assess model stability.
5.  **Integration:** Update the existing pipeline to utilize this wrapper for all classification tasks.

## Risk
**Failure Mode:** Increased computational overhead. Nested CV is $O(k_{outer} \times k_{inner} \times N)$, which could lead to timeouts in the `run_cycle` if the dataset is large.
**Mitigation:** Implement a `max_folds` constraint and a `n_jobs=-1` parallelization flag to optimize execution.

## Self-Correction
*   **Critique:** The initial plan might be too rigid. If the dataset is small, nested CV is overkill.
*   **Refinement:** Add a `strategy` parameter to the wrapper: `simple` (standard K-Fold) vs `nested` (Nested CV). Default to `simple` for small datasets to maintain performance, and allow the user to toggle `nested` for high-stakes model selection.

**Confidence Score: 9/10**