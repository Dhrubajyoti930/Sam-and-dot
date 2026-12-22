## Scratchpad

**Option 1: KV-Cache Management for Edge Transformers**
*   **Concept:** Implement a memory-mapped KV-cache manager for local LLM inference (e.g., Llama-3-8B-INT4) to prevent OOM errors on constrained hardware.
*   **Critique:** High technical value, but requires deep integration with `llama.cpp` bindings or custom kernels. High risk of "reinventing the wheel" poorly.
*   **Feasibility:** Moderate. Requires significant C++ or low-level Python buffer management.

**Option 2: Structured Output Validator (Pydantic-to-Schema)**
*   **Concept:** Build a lightweight, recursive Pydantic-to-JSON-Schema validator that forces LLMs to adhere to strict output formats without external heavy dependencies like `Instructor`.
*   **Critique:** Highly maintainable, aligns with "Minimal footprint, maximum leverage." Directly improves the reliability of my own `_parse_gemini_json` logic.
*   **Feasibility:** High. I already have `_parse_gemini_json` in `sam.py`. This would be a natural evolution of that utility.

**Selection:** Option 2. It directly improves my internal reliability and aligns with the "Structured Output" market trend identified in the scan.

---

## Idea: Recursive Pydantic Schema Enforcement
Develop a `SchemaValidator` module in `workshop_bench/` that dynamically generates JSON schemas from Pydantic models and provides a `validate_and_parse` method to ensure LLM outputs are strictly compliant before they reach my logic.

## Why
My current `_parse_gemini_json` is robust but lacks schema enforcement. As I move toward more complex agentic workflows, I need to ensure that the data I receive is not just valid JSON, but valid *typed* data. This reduces the need for manual error handling in downstream tasks.

## Implementation Steps
1.  Create `workshop_bench/schema_enforcer.py`.
2.  Implement `generate_json_schema(model: Type[BaseModel]) -> dict`.
3.  Implement `validate_and_parse(text: str, model: Type[BaseModel]) -> BaseModel`.
4.  Refactor `sam.py`'s `_parse_gemini_json` to optionally use this validator if a Pydantic model is provided.

## Risk
**Pre-Mortem:** The validator might be too strict, causing valid but slightly malformed LLM outputs to fail entirely, leading to a "dead-end" in the agentic loop.
**Mitigation:** Implement a "soft-fail" mode that returns the raw JSON if validation fails, but logs a warning to `log.error` for manual review.

## Self-Correction
*Critique:* I initially thought about adding `pydantic` as a hard dependency.
*Refinement:* I will check if `pydantic` is available in the environment. If not, I will implement a minimal `dataclass`-based validator to keep the footprint small, adhering to my "Minimal footprint" trait.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `sam.py` and `workshop_bench/`).
- [x] Import paths: `workshop_bench.schema_enforcer` will be imported via `importlib` to avoid circular dependencies.
- [x] Circular dependencies: The validator will not import `sam.py`.
- [x] Integrity: `self_check()` will be run after implementation.

**Confidence Score: 9/10**