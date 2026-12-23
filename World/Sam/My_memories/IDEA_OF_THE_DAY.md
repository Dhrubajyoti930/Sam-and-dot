## Scratchpad

**Option 1: Implement a `SelectiveScan` prototype in `src/engine/inference.py`.**
*   *Critique:* Directly addresses the Mamba/SSM learning from this cycle. It replaces heavy KV-cache operations with a linear-time recurrent state.
*   *Trade-offs:* High performance gain, but high complexity. Requires careful handling of state persistence across tokens.
*   *Feasibility:* Moderate. Requires writing a custom kernel or a highly optimized Python loop that mimics the S6 selective scan.

**Option 2: Integrate a `StateCompression` buffer in `bag/buffer_manager.py`.**
*   *Critique:* Focuses on the "bag" architecture. Instead of full SSM implementation, we compress the existing KV cache using a learned projection (a "summary" state).
*   *Trade-offs:* Lower performance gain than full Mamba, but significantly lower risk of breaking the existing inference engine.
*   *Feasibility:* High. Can be implemented as a middleware layer in the buffer manager.

**Self-Consistency Check:**
Option 2 is superior for this cycle. Sam values "minimal footprint, maximum leverage." A full SSM implementation (Option 1) is a major architectural pivot that risks instability. Option 2 provides immediate memory relief for the current system while allowing for iterative refinement toward linear-time processing.

---

## Idea: KV-Cache State Compression Middleware
Implement a `StateCompressor` class in `bag/buffer_manager.py` that periodically projects the KV cache into a lower-dimensional "summary state" to reduce memory pressure during long-context generation.

## Why
Current inference is bottlenecked by $O(N)$ KV cache growth. By implementing a compression layer, we maintain the reasoning capabilities of the Transformer while approximating the memory efficiency of an SSM, aligning with the "Hybridization" trend identified in the market scan.

## Implementation Steps
1.  **Define Interface:** Add `compress_state(cache)` and `decompress_state(summary)` methods to `bag/buffer_manager.py`.
2.  **Buffer Integration:** Update `buffer_manager.py` to trigger compression when the cache exceeds a defined threshold (e.g., 80% of VRAM allocation).
3.  **Persistence:** Ensure the summary state is serializable to allow for long-term context retention without full cache materialization.
4.  **Testing:** Add a unit test in `tests/performance_benchmarks.py` to measure memory usage before and after compression.

## Risk
*   **Information Loss:** Aggressive compression may degrade model reasoning on long-range dependencies.
*   **Latency Overhead:** The projection operation itself adds compute time per step.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **Reasoning Degradation** | High | Medium | Implement a "Lossy-to-Lossless" fallback; keep the last 128 tokens uncompressed. |
| **Latency Spike** | Medium | Low | Use a lightweight linear projection (matrix multiplication) rather than a deep network. |

**Self-Correction:** I will ensure the `StateCompressor` is optional and toggleable via a config flag in `bag/buffer_manager.py` to allow for immediate rollback if performance degrades.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `bag/buffer_manager.py` and `tests/`).
- [x] Import paths verified (relative to `src/` and `bag/`).
- [x] No circular dependencies (Middleware is passive, does not call `engine/inference.py` directly).

**Confidence Score: 8/10**