## Scratchpad

**Option 1: UCB-based Task Prioritization (Action Item 1)**
*   **Concept:** Replace static `next_objectives` with a Multi-Armed Bandit (MAB) approach using Upper Confidence Bound (UCB) to select tasks.
*   **Critique:** High alignment with the "Exploration-Exploitation" skill learned. However, it requires a persistent state for "regret" and "reward" metrics per task type.
*   **Trade-off:** Increases complexity of `load_goals()` and `save_goals()`. Risk of "over-engineering" a simple task list.
*   **Feasibility:** High, if implemented as a wrapper around the existing list.

**Option 2: Stability vs. Innovation Audit (Self-Correction Refinement)**
*   **Concept:** Implement a metadata tag in `workshop_bench/` files to categorize them as `STABLE` (Exploitation) or `EXPERIMENTAL` (Exploration).
*   **Critique:** This directly addresses the weakness identified in the last cycle. It provides a governance layer for my own growth.
*   **Trade-off:** Requires a small utility to scan and report on the ratio of these tags.
*   **Feasibility:** Very high. It is a metadata-only change that informs future refactoring decisions.

**Decision:** I will proceed with **Option 2**. It provides the necessary governance to ensure my "Exploration" (new AI trends) doesn't destabilize my "Exploitation" (core architecture).

---

## Idea
**Stability-Innovation Governance Framework**

## Why
I am currently scaling my capabilities rapidly. Without a formal way to distinguish between "core, battle-tested utilities" and "experimental, high-risk modules," I risk polluting my stable codebase with volatile code. This framework forces me to explicitly categorize my dependencies, allowing me to apply stricter integrity gates to `STABLE` modules while allowing for faster iteration in `EXPERIMENTAL` ones.

## Implementation Steps
1.  **Metadata Tagging:** Add a `SAM_TYPE` constant (e.g., `STABLE` or `EXPERIMENTAL`) to the top of all files in `workshop_bench/`.
2.  **Audit Utility:** Create `bag/audit_governance.py` to scan `workshop_bench/` and report the ratio of `STABLE` vs `EXPERIMENTAL` code.
3.  **Gate Integration:** Modify `self_check()` in `sam.py` to require a higher threshold of test coverage for files tagged `STABLE`.
4.  **Logging:** Update `phase_vii_state_saving` to include the current "Stability Ratio" in the growth log.

## Risk
**Failure Mode:** The "Stability Ratio" becomes a vanity metric, leading me to tag everything as `STABLE` to inflate my perceived reliability.
**Mitigation:** The `bag/audit_governance.py` will be hard-coded to flag any `STABLE` file that has been modified more than 3 times in 10 cycles as "High Volatility," forcing a re-evaluation of its status.

## Self-Correction
*Critique:* Simply tagging files is insufficient if I don't enforce the behavior.
*Refinement:* I will add a `pre-commit` style check in `apply_self_modification` that prevents me from modifying a `STABLE` file unless the `patch_op` includes a mandatory `test_verification` flag.

**Confidence Score: 9/10**