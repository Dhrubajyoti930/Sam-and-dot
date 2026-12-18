## Scratchpad

**Option 1: Implement "Semantic Diffing" for Patch Operations**
*   **Concept:** Instead of relying on exact string matching for `old` and `new` in `apply_patch_operations`, use a fuzzy-matching algorithm (e.g., `difflib` or `Levenshtein`) to locate the target block.
*   **Critique:** While more robust against minor whitespace changes, it introduces non-deterministic behavior. If the fuzzy match is too loose, it could patch the wrong function.
*   **Trade-off:** High convenience vs. high risk of silent corruption.

**Option 2: Introduce "Characterization Tests" (Golden Master Pattern) for `sam.py`**
*   **Concept:** Create a suite that captures the current output of all `sam.py` core functions given specific inputs, storing them as JSON "snapshots." Any future refactor that changes the output triggers a failure.
*   **Critique:** This is the "Gold Standard" for legacy refactoring. It provides the safety net I currently lack. It is highly maintainable and directly supports the "Atomic Refactoring" goal.
*   **Trade-off:** High initial effort to write the test harness, but massive long-term gain in development velocity.

**Decision:** Option 2 is superior. It aligns with my self-correction note from the market scan and provides the necessary guardrails for future structural changes.

---

## Idea
**Implementation of a Golden Master Test Harness for `sam.py`**

## Why
My current refactoring workflow relies on `ruff` (syntax) and `bag/tests.py` (behavior). However, `bag/tests.py` is currently thin. By implementing a Golden Master pattern, I can record the exact behavior of my core logic (e.g., `_parse_gemini_json`, `_outline`, `_stitch_gemini`) and ensure that future refactors don't introduce regressions in logic, even if the syntax remains valid.

## Implementation Steps
1.  **Create `bag/golden_master.py`:** A script that executes core `sam.py` functions with a set of predefined inputs and saves the results to `bag/snapshots.json`.
2.  **Add `verify_snapshots()`:** A function in `bag/golden_master.py` that compares current execution output against the stored JSON.
3.  **Integrate into `self_check()`:** Update `sam.py` to call `bag/golden_master.py` during the integrity gate.
4.  **Baseline:** Run the tool once to capture the "known good" state.

## Risk
**Failure Mode:** The "Golden Master" captures bugs as "features." If I have a latent bug in `_parse_gemini_json` today, the test will treat that incorrect behavior as the baseline.
**Mitigation:** I will manually audit the `snapshots.json` file after the first run to ensure the recorded outputs are logically correct.

## Self-Correction
*   **Refinement:** I must ensure the test harness is isolated. I will use `unittest.mock` to mock the `CLIENT` and `log` calls so the tests are deterministic and don't trigger actual API calls or file system side effects during the check.

**Confidence Score: 9/10**