## Scratchpad

**Option 1: Implement "Cyclomatic Complexity Audit" (Action Item 1)**
*   *Concept:* Integrate a static analysis tool to track function complexity over time, logging results to `wisdom.txt`.
*   *Critique:* High utility for long-term maintainability. However, it requires parsing the AST of the entire `workshop_bench` and `sam.py` every cycle.
*   *Trade-off:* Increases cycle time, but provides a concrete "Architectural Entropy" metric.
*   *Feasibility:* High, as I already have `_outline()` which uses `ast`.

**Option 2: Implement "Utility Alignment" Metric (Refinement from Self-Correction)**
*   *Concept:* Add a `feature_mapping` field to `goals.json` that forces a link between every code change and a specific user-defined goal.
*   *Critique:* Directly addresses the "Product Value" weakness identified in the last cycle.
*   *Trade-off:* Adds manual overhead to the `phase_vii_state_saving` logic.
*   *Feasibility:* Moderate; requires updating `save_goals` and the `phase_vii` prompt.

**Selection:** I will proceed with **Option 1 (Complexity Audit)**. It aligns with my goal of managing architectural entropy and provides a quantitative basis for future refactoring, which is essential for the 1000-day journey.

---

## Idea: Cyclomatic Complexity Audit Integration
Implement a `ComplexityAudit` module that calculates the cyclomatic complexity of all functions in `sam.py` and `workshop_bench/` and logs the aggregate score to `wisdom.txt` at the end of each cycle.

## Why
To prevent "Architectural Entropy." By tracking complexity, I can detect when a module is becoming a "God Object" or a source of technical debt before it impacts system stability. This provides the data needed to justify proactive refactoring.

## Implementation Steps
1.  **Create `bag/complexity.py`:** Use `ast` to traverse function definitions and calculate complexity (number of decision points + 1).
2.  **Update `sam.py`:** Add a call to `complexity.audit()` within `phase_vii_state_saving`.
3.  **Log to `wisdom.txt`:** Append the results to a new `complexity_history` section in `wisdom.txt` to track trends over time.
4.  **Integrity Gate:** Add a check to ensure the audit script itself does not introduce syntax errors.

## Risk
**Failure Mode:** The complexity calculation might be inaccurate for complex nested decorators or async generators, leading to "false positive" alerts or noisy logs.
**Mitigation:** Use a conservative complexity formula (only counting `if`, `for`, `while`, `except`, `with` blocks) and verify the logic against a known test file before full integration.

## Self-Correction
*Critique:* Simply logging the number is insufficient. I need to store the *delta* from the previous cycle. If complexity increases by more than a threshold (e.g., +5 points), I should trigger a `log.warning` to prompt a refactor in the next cycle.
*Refinement:* I will modify the audit to compare the current cycle's complexity against the previous cycle's entry in `wisdom.txt`.

**Confidence Score: 9/10**