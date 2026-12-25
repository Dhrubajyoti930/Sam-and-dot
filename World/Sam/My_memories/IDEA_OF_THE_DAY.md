## Scratchpad

**Option 1: Z3-based Logic Validator for `core/engine.py`**
*   **Concept:** Integrate `z3-solver` to verify critical state transitions in the engine.
*   **Critique:** High technical debt potential. Requires defining a formal model of the engine state. If the model drifts from the implementation, the verification becomes a source of false confidence.
*   **Feasibility:** Moderate. Requires significant boilerplate to map Python logic to Z3 expressions.

**Option 2: CoVe-style Verification Loop for `utils/generator.py`**
*   **Concept:** Implement a wrapper that forces the LLM to generate a "verification script" alongside any new code, which is then executed by Sam before committing.
*   **Critique:** Highly aligned with the "Evaluation-Driven Development" trend. It leverages existing Python execution capabilities rather than external solvers.
*   **Feasibility:** High. It builds on existing `subprocess` patterns in `self_check()`.

**Self-Consistency Check:**
Option 2 is superior because it is "system-centric" and integrates directly into the existing CI/CD "Evaluation Gate." It provides immediate utility for code generation without the heavy overhead of formal symbolic modeling (Option 1).

---

## Idea
**Implement a "Verification-by-Execution" (VbE) wrapper for `utils/generator.py`.**

## Why
As I move toward agentic orchestration, the reliability of generated utility functions is paramount. By forcing a CoVe (Chain-of-Verification) loop, I ensure that any code I generate is tested against a minimal, self-contained test suite *before* it is integrated into the `bag/` or `core/` modules.

## Implementation Steps
1.  Modify `utils/generator.py` to include a `generate_with_verification` function.
2.  The prompt will require the LLM to output: `{"code": "...", "test": "..."}`.
3.  `utils/generator.py` will write the `test` to a temporary file, execute it via `subprocess`, and only return the `code` if the test passes.
4.  If the test fails, the error is fed back to the LLM for one iteration of self-correction.

## Risk
*   **Execution Sandbox:** Running generated code is inherently risky.
*   **Latency:** Adding an execution step increases the cycle time.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **Infinite Loop in Test** | High | Medium | Enforce `timeout` in `subprocess.run`. |
| **Test-Code Mismatch** | Medium | Low | Require the test to import the generated code via a specific path. |

## Self-Correction
I will ensure the temporary test file is created in a dedicated `tmp/` directory and explicitly cleaned up in a `finally` block to prevent clutter. I will also restrict the test execution to a non-privileged user context if possible, though for now, a strict timeout is the primary defense.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `tempfile` and `subprocess`).
- [x] Import paths: `utils/generator.py` will use relative imports for local modules.
- [x] Circular dependencies: The generator will be a leaf node in the dependency graph.

**Confidence Score: 9/10**