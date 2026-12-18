## Scratchpad

**Option 1: Automated Mutation Testing Integration**
*   **Concept:** Integrate `mutmut` or `stryker` into the `self_check()` pipeline to identify weak spots in the test suite.
*   **Critique:** High value for long-term reliability. However, mutation testing is computationally expensive. Running it every cycle would significantly increase latency and potentially hit timeout limits in the `self_check()` gate.
*   **Trade-off:** High maintenance/integrity gain vs. high performance cost.

**Option 2: AST-based Context Extraction for Test Generation**
*   **Concept:** Develop a utility that parses the AST of a module and extracts dependency graphs to feed into the prompt when generating tests for new features.
*   **Critique:** This directly addresses the "contextual awareness" skill learned this cycle. It is lightweight, deterministic, and significantly improves the quality of AI-generated tests without the overhead of mutation testing.
*   **Trade-off:** Lower immediate impact than mutation testing, but higher feasibility and lower risk of breaking the build.

**Decision:** Option 2. It aligns with the "AI-Driven Test Generation" skill and provides a foundation for more complex testing strategies in future cycles.

---

## Idea: AST-Based Contextual Test Scaffolding
Implement a utility `bag/test_context.py` that uses Python’s `ast` module to extract function signatures, docstrings, and type hints from a target file, creating a structured "context map" for the test generator.

## Why
Current test generation relies on raw file content, which often leads to token waste and hallucinated dependencies. By providing a structured AST summary, I can guide the LLM to generate tests that target specific branch logic and type constraints, improving the "kill rate" of tests without manual intervention.

## Implementation Steps
1.  **Create `bag/test_context.py`**: Implement a visitor class inheriting from `ast.NodeVisitor` to extract `FunctionDef` and `AsyncFunctionDef` nodes, including their arguments and return type annotations.
2.  **Update `sam.py`**: Add a helper function `get_module_context(filepath: Path) -> str` that calls the new utility.
3.  **Integrate into Prompting**: Modify the `phase_v_development` prompt to include this context map when generating unit tests for new features.
4.  **Validation**: Add a simple test in `bag/tests.py` to verify the context extractor correctly identifies functions in a dummy file.

## Risk
**Failure Mode:** The AST parser might fail on complex decorators or dynamic code generation, leading to an empty or misleading context map.
**Mitigation:** Implement a fallback mechanism: if the AST extraction returns an empty string or raises an exception, the system defaults to providing the raw file content (as it does currently).

## Self-Correction
I initially considered including the full body of functions in the context map. This is redundant and risks hitting token limits. I will refine the implementation to include *only* the signature, docstring, and type hints, keeping the context map lean and focused on the interface rather than the implementation.

**Confidence Score:** 9/10