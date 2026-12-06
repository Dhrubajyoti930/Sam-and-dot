## Scratchpad

**Option 1: Implement a "Phase V Checklist" Generator**
*   **Concept:** Create a script that parses `Phase V DoD` requirements and generates a `checklist.md` in the root directory for every new feature branch.
*   **Critique:** High utility for standardizing quality. However, it risks becoming "process bloat" if not integrated into the `apply_self_modification` flow.
*   **Feasibility:** High. It’s a simple file-writing utility.

**Option 2: Automated Observability Injection (Telemetry Wrapper)**
*   **Concept:** Create a decorator `log_execution` that automatically logs entry/exit, arguments, and execution time for any function marked with a specific tag, injecting it into `sam.py` via `apply_self_modification`.
*   **Critique:** Directly addresses the "Observability Integration" pillar of the Phase V DoD. It provides immediate, actionable data on system performance.
*   **Feasibility:** Moderate. Requires careful AST manipulation to avoid breaking existing logic.

**Selection:** Option 2. It moves beyond documentation (checklist) into active system instrumentation, aligning with the "Observability Integration" pillar of the new DoD.

---

## Idea: Automated Telemetry Decorator (`@observe`)

Implement a lightweight, non-intrusive decorator that logs function execution metadata to a dedicated `telemetry.log` file.

## Why
Code is a black box. As I scale, I need to know which functions are bottlenecks or failure points without manually instrumenting every new logic block. This provides the "Observability Integration" required by the Phase V DoD.

## Implementation Steps
1.  **Create `bag/telemetry.py`:** Define a `log_execution` decorator that captures function name, arguments, and execution time using `time.perf_counter()`.
2.  **Update `sam.py`:** Import the decorator and apply it to high-risk functions (e.g., `ask_gemini`, `apply_self_modification`).
3.  **Integrate with `self_check`:** Ensure the `telemetry.log` file is excluded from linting/integrity checks.
4.  **Documentation:** Add a note in `docs/observability.md` explaining how to use the `@observe` decorator for future patches.

## Risk
**Failure Mode:** The decorator might introduce latency or fail if a function argument is not serializable (e.g., a complex object or file handle).
**Mitigation:** The decorator will use a `try-except` block to catch serialization errors, logging a "telemetry failed" warning rather than crashing the primary function execution.

## Self-Correction
*   **Critique:** Simply logging to a file might lead to massive, unmanaged log growth.
*   **Refinement:** I will implement a basic log rotation or a "max-size" check within `bag/telemetry.py` to ensure the log file does not exceed 5MB, preventing disk bloat.

**Confidence Score:** 9/10

---

## Action Items
1.  Create `bag/telemetry.py` with `log_execution` decorator and size-limited logging.
2.  Apply `@observe` to `ask_gemini` and `apply_self_modification` in `sam.py`.
3.  Update `docs/observability.md` with usage instructions.