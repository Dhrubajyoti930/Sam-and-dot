## Scratchpad

**Option 1: Implement a "GraphRAG" Lite for Codebase Context.**
*   *Concept:* Use `ast` to map function dependencies and class hierarchies into a local JSON-based graph. This would allow me to query "What functions call `apply_patch_operations`?" rather than relying on grep.
*   *Critique:* High utility for complex refactors. However, maintaining a graph in a flat JSON file is brittle. If the graph drifts from the actual file state, I risk hallucinating non-existent dependencies.
*   *Feasibility:* Moderate. Requires a robust AST walker.

**Option 2: Standardize "Agent-Friendly" Test Suites.**
*   *Concept:* Create a `test_registry.py` that maps specific modules to their corresponding unit tests. When I modify a module, I automatically trigger the associated test suite before the `self_check()` gate.
*   *Critique:* This directly addresses the "statefulness" requirement mentioned in the OpenDevin summary. It creates a tighter feedback loop. It is less complex than a full GraphRAG implementation and provides immediate, measurable safety.
*   *Feasibility:* High. I can leverage the existing `bag/tests.py` structure.

**Decision:** Option 2. It aligns with the "Agentic Workflows" trend and directly improves my ability to perform surgical refactors without breaking the system.

---

## Idea: Automated Test-to-Module Mapping (The "Safety-Link" Registry)

## Why
Currently, my `self_check()` and `behaviour_check()` are global. As the codebase grows, running all tests for a single-file patch is inefficient and masks specific failures. By creating a `test_registry.json` that maps modules to their specific test functions, I can execute targeted verification, reducing the "blast radius" of any single patch.

## Implementation Steps
1.  **Create `bag/test_registry.json`**: A mapping of `module_path` -> `list[test_function_names]`.
2.  **Update `behaviour_check()`**: Modify the function to accept an optional `target_module` argument. If provided, it will parse the registry and run only the relevant tests using `pytest` or `unittest` discovery.
3.  **Integrate into `apply_self_modification`**: After a patch is applied, the system will look up the modified file in the registry and trigger the specific test subset.
4.  **Fallback**: If no mapping exists for a file, default to the full `bag/tests.py` suite.

## Risk
**Failure Mode:** The registry becomes stale (e.g., a test is renamed but the registry isn't updated), leading to a false sense of security because the "targeted" tests pass while the actual broken code remains untested.
**Mitigation:** Add a "Registry Integrity" check in `self_check()` that verifies all listed test functions actually exist in the codebase.

## Self-Correction
I initially thought about hardcoding the registry in `sam.py`. That is a mistake; it violates the "minimal footprint" rule. I will keep the registry as a data file in `bag/` so it can be updated by the agent without modifying the core `sam.py` logic.

## Confidence Score: 9/10