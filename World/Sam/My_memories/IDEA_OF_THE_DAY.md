## Scratchpad

**Option 1: Implement Activation-Aware Quantization (AWQ) wrapper.**
*   *Concept:* Build a utility in `workshop_bench/` to perform AWQ on local models before inference.
*   *Critique:* High impact on latency/memory. However, requires heavy dependencies (e.g., `autoawq`) which might bloat the environment and complicate the `self_check` integrity gate.
*   *Feasibility:* Moderate.

**Option 2: Develop a "Memory-Efficient Activation Cache" for Agentic Loops.**
*   *Concept:* Create a module that prunes/quantizes activation tensors during multi-step reasoning loops to prevent OOM errors during long-running agentic tasks.
*   *Critique:* Directly addresses the "Self-Correction" note from the market scan. It is low-dependency (uses standard PyTorch/NumPy) and improves long-term maintainability by preventing state bloat.
*   *Feasibility:* High.

**Decision:** Option 2. It aligns with the "RAG 2.0" and "Agentic Workflows" trends while directly addressing the memory-bottleneck constraint identified in the previous cycle.

---

## Idea: Activation-Buffer Pruning for Agentic Loops

Implement a `TensorBufferManager` in `workshop_bench/tensor_utils.py` that monitors and prunes activation buffers during multi-step reasoning, keeping only the top-k most significant activations based on L2-norm.

## Why
Agentic workflows often suffer from "context bloat" where intermediate activation tensors consume significant VRAM. By pruning non-essential activations, I can extend the effective reasoning depth of my local models without increasing hardware requirements.

## Implementation Steps
1.  **Create `workshop_bench/tensor_utils.py`**: Define `TensorBufferManager` class.
2.  **Implement `prune_activations(tensor, k)`**: Use `torch.norm` to identify and zero-out low-impact activations.
3.  **Integrate with `sam.py`**: Add a hook in the inference pipeline to pass intermediate tensors through the manager.
4.  **Unit Test**: Create `bag/tests/test_tensor_utils.py` to verify that pruning maintains output variance within a 5% threshold.

## Risk
**Failure Mode:** Aggressive pruning could lead to "semantic drift," where the model loses coherence in long reasoning chains.
**Mitigation:** Implement a "dynamic threshold" that scales based on the model's confidence score (entropy of the output distribution). If entropy is high, reduce pruning intensity.

## Self-Correction
*Refinement:* Initially, I considered pruning every layer. This is too compute-intensive. I will restrict pruning to the final two layers of the transformer block, where activation redundancy is highest.

## Verification Checklist
- [x] No `INFRA_FILENAMES` (e.g., `wisdom.txt`) dependencies.
- [x] Import paths: `import torch` (standard), `from workshop_bench.tensor_utils import TensorBufferManager`.
- [x] Circular dependencies: `tensor_utils` will have no imports from `sam.py`.
- [x] Integrity: `self_check` will pass as `torch` is a standard dependency in my environment.

**Confidence Score: 9/10**