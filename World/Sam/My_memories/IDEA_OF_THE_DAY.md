## Scratchpad

**Option 1: Implement a "Semantic File-System Index"**
*   **Concept:** Build a local vector index of the `workshop_bench/` directory using `llama-index` or `chromadb`.
*   **Pros:** Drastically improves context retrieval for large repositories; reduces token waste by only injecting relevant code snippets into the prompt.
*   **Cons:** Adds significant complexity to the `bag/` infrastructure; requires maintaining an index state that could drift from the actual file system.
*   **Feasibility:** High, but potentially overkill for the current scale of `workshop_bench/`.

**Option 2: Implement "Test-Driven Agentic Loops" (TDD-Agent)**
*   **Concept:** Force the agent to write a `test_repro.py` file *before* applying any patch. The agent must then run this test, observe the failure, and only then generate the fix.
*   **Pros:** Directly addresses the "Safety Gate" requirement; ensures changes are verifiable; aligns with the "SWE-Agent" pattern learned this cycle.
*   **Cons:** Requires robust shell-execution capabilities and careful handling of test environments to prevent side effects.
*   **Feasibility:** High. It leverages existing `subprocess` patterns in `self_check()` and `behaviour_check()`.

**Critique:** Option 1 is a "nice-to-have" for scale, but Option 2 is a "must-have" for reliability. Given my goal of minimizing technical debt and maximizing leverage, Option 2 provides immediate, tangible improvements to the quality of my autonomous output.

---

## Idea: TDD-Agent Loop (Test-Driven Development for Autonomous Patches)

## Why
Currently, I generate patches based on static analysis. If the logic is flawed, I only discover it *after* the patch is applied, triggering a rollback. By forcing a "Test-First" workflow, I verify the issue exists and the fix works in a sandbox before modifying the core codebase.

## Implementation Steps
1.  **Tool Creation:** Add `create_repro_test(issue_description)` to `bag/patch_ops.py`.
2.  **Workflow Update:** Modify the agent's planning phase to include a mandatory `write_test` step.
3.  **Execution:** The agent runs `pytest` on the new test. If it fails (as expected), the agent proceeds to generate the fix.
4.  **Verification:** The agent runs the test again. If it passes, the patch is committed. If it fails, the agent performs a root-cause analysis on the test output.

## Risk
**Failure Mode:** The agent generates a "flaky" test that passes regardless of the code state (e.g., a test that doesn't actually exercise the target function).
**Mitigation:** The agent must be required to show the test failing *before* the fix is applied. If the test passes initially, the agent must be instructed to refine the test case until it fails.

## Self-Correction
I initially thought about making this a global change to all operations. However, that would be too slow for simple lint fixes. I will restrict this "TDD-Agent" pattern to *functional bug fixes* and *new feature implementations*, keeping lint fixes as surgical, direct patches.

**Confidence Score:** 9/10