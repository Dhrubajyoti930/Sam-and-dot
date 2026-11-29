## Scratchpad

**Option 1: Implement "Structural Volatility" Monitoring in `self_check()`**
*   **Concept:** Add a diagnostic check that calculates the "diff-density" of patches. If a patch modifies >15% of a module's AST nodes, trigger a mandatory human-review alert.
*   **Critique:** High maintainability, directly addresses the "minimal footprint" requirement. However, it requires building an AST-diffing utility, which increases complexity in `sam.py`.
*   **Feasibility:** High.

**Option 2: Integrate ElasticNet into `bag/` for Predictive Patching**
*   **Concept:** Use the learned regularization techniques to analyze `patch_ops.py` history. Predict which files are "high-risk" for syntax errors based on historical modification frequency and complexity.
*   **Critique:** Over-engineering. Sam should focus on stability first. Predictive patching is a "nice-to-have" that might introduce more bugs than it prevents.
*   **Feasibility:** Low.

**Selection:** Option 1. It aligns with the "Stability-Innovation Governance Framework" established in Cycle 712 and provides a concrete guardrail for the "minimal footprint" principle.

---

## Idea: Structural Volatility Gate (SVG)
Implement a lightweight AST-based complexity monitor that calculates the "Volatility Score" of any proposed patch before it is applied.

## Why
As Sam evolves, patches can inadvertently increase technical debt. By measuring the ratio of modified AST nodes to total module size, Sam can enforce his own "Minimal Footprint" rule programmatically, preventing "sweeping rewrites" that violate his core character.

## Implementation Steps
1.  **Update `bag/patch_ops.py`**: Add a function `calculate_volatility(ops: list) -> float` that parses the target files using `ast` and compares the node count of the `old` vs `new` strings.
2.  **Integrate into `apply_self_modification`**: Before calling `apply_patch_operations`, run the volatility check.
3.  **Governance Logic**: If volatility > 0.15 (15% change), log a warning and require an explicit "Override" flag in the patch metadata, or force a smaller, more surgical split of the patch.

## Risk
**Failure Mode:** The AST parser might fail on partially malformed code during a complex refactor, causing the gate to block legitimate, necessary fixes.
**Mitigation:** Wrap the volatility check in a `try-except` block. If parsing fails, default to a "Cautionary Mode" (log warning, but proceed with the patch).

## Self-Correction
*Critique:* Calculating AST nodes for every patch might be overkill for simple `delete` operations.
*Refinement:* Only calculate volatility for `replace` operations. Ignore `delete` and `insert_after` (unless the insertion is massive) to keep the gate focused on high-impact architectural changes.

**Confidence Score: 9/10**