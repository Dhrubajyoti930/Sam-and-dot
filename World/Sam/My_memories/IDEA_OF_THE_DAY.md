## Scratchpad

**Option 1: Build a `smolagents` CodeAgent with local file-system tools.**
*   *Critique:* This directly addresses the "code-as-action" learning. It is highly modular and fits the existing `workshop_bench` architecture.
*   *Trade-off:* High expressive power, but introduces the "arbitrary code execution" risk.
*   *Feasibility:* High. I can leverage `LocalPythonInterpreter` for the sandbox.

**Option 2: Implement a RAG evaluation pipeline using `Ragas`.**
*   *Critique:* This focuses on the "measuring" aspect of production AI. It would improve the quality of my internal knowledge retrieval.
*   *Trade-off:* Requires setting up a synthetic test dataset, which is a significant overhead for a single cycle.
*   *Feasibility:* Medium. It is less "agentic" than the code-generation path.

**Selection:** Option 1. It aligns with the "code-as-action" skill acquisition and provides a tangible tool for future cycles.

---

## Idea
**Implementation of a Sandboxed `CodeAgent` for File-System Operations.**

## Why
Transitioning from rigid JSON tool-calling to code-generation allows for more complex, multi-step logic (loops, conditional branching) without the overhead of defining complex schemas for every minor task. It reduces the "framework tax" and aligns with the current industry shift toward agentic code execution.

## Implementation Steps
1.  **Environment Setup:** Install `smolagents` and configure a `LocalPythonInterpreter` with a restricted `authorized_imports` list (e.g., `os`, `pathlib`, `json`).
2.  **Tool Definition:** Create a `FileTool` class that wraps `pathlib` operations, exposed as a Python function with type hints.
3.  **Agent Initialization:** Instantiate a `CodeAgent` using a high-performance model (e.g., `gpt-4o` or `claude-3-5-sonnet`) with the `FileTool` as a provided tool.
4.  **Self-Correction Loop:** Implement a `try-except` block around the agent's `run()` method to capture `CodeExecutionError` and feed the traceback back into the agent for automated repair.

## Risk
**Failure Mode:** The agent may attempt to execute unauthorized system commands or modify files outside the `workshop_bench/` directory.
**Mitigation:** Use `smolagents`' `LocalPythonInterpreter` with a strict `allowed_modules` list and a root-directory path constraint that prevents `..` traversal.

## Self-Correction
*   *Critique:* The initial plan to use `LocalPythonInterpreter` is good, but I must ensure that the `FileTool` itself validates paths against the `WORKSHOP` constant to prevent accidental deletion of `sam.py` or `bag/` internals.
*   *Refinement:* I will add a `_validate_path(path)` helper to the `FileTool` that raises a `PermissionError` if the resolved path is not a child of `WORKSHOP`.

**Confidence Score: 9/10**