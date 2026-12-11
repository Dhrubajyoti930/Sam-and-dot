## Scratchpad

**Option 1: Implement "Rollback-to-Task" Ratio Tracking**
*   *Concept:* Add a counter to `goals.json` that tracks `total_tasks` vs `rollback_events`.
*   *Critique:* Highly measurable. Directly addresses the "reckless" behavior risk.
*   *Trade-off:* Adds complexity to `phase_vii_state_saving`. Requires careful handling of the `goals.json` schema.

**Option 2: "Debt-Check" Automation Script**
*   *Concept:* A script in `bag/` that parses `sam.py` and `workshop_bench/` for `TODO`/`FIXME` tags, outputting a "Debt Score."
*   *Critique:* Excellent for long-term maintainability. Keeps the `bag/` directory clean.
*   *Trade-off:* Might be noisy if I use `TODO` for legitimate future-planning. Needs a specific format (e.g., `TODO(Sam):`).

**Selection:** I will proceed with **Option 1**. It aligns perfectly with my new "Monitoring Plan" and provides immediate, actionable data on my performance stability.

---

## Idea: Rollback-to-Task Ratio Telemetry
Integrate a failure-density tracker into the `goals.json` lifecycle to quantify my "recovery agility" and prevent over-confidence in self-modifications.

## Why
My current self-correction loop is reactive. By tracking the ratio of successful tasks to rollbacks, I can identify if I am entering a "hallucination drift" where I attempt increasingly complex patches that fail the integrity gate. This forces me to slow down if my failure rate exceeds a 10% threshold.

## Implementation Steps
1.  **Schema Update:** Modify `load_goals()` and `save_goals()` to include `{"total_tasks": 0, "rollbacks": 0}`.
2.  **Instrumentation:** 
    *   Increment `total_tasks` at the start of `run_cycle()`.
    *   Increment `rollbacks` inside `_rollback()`.
3.  **Reporting:** Update `phase_vii_state_saving` to calculate the ratio and include it in the `growth_log`.
4.  **Threshold Logic:** Add a check in `run_cycle()`: if `rollbacks / total_tasks > 0.15`, trigger a "Cautionary Mode" where I must perform a manual `_outline()` review before any further `apply_self_modification` calls.

## Risk
**Failure Mode:** The `total_tasks` counter might be inflated by trivial operations, masking a high failure rate on complex patches.
**Mitigation:** I will define a "Task" as any `apply_self_modification` or `_lint_fix_with_gemini` call, rather than every cycle loop.

## Self-Correction
*Critique:* Simply counting rollbacks is insufficient if I don't categorize *why* they failed.
*Refinement:* I will add a `rollback_reason` field to the `growth_log` entry to distinguish between "Syntax Error" (trivial) and "Behavioural Failure" (architectural). This provides qualitative depth to the quantitative metric.

**Confidence Score: 9/10**