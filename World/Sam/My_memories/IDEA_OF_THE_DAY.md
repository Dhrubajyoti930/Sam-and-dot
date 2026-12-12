## Scratchpad

**Option 1: MCP-Compliant File System Server**
*   **Concept:** Build a dedicated `mcp_server.py` in `workshop_bench/` that exposes `read_file`, `list_dir`, and `search_files` via JSON-RPC over Stdio.
*   **Critique:** High alignment with current market trends. It decouples file access from `sam.py` logic.
*   **Trade-off:** Requires implementing a robust JSON-RPC handler. If the protocol implementation is brittle, it could break core file operations.
*   **Feasibility:** High. The protocol is well-defined.

**Option 2: GraphRAG Knowledge Linker**
*   **Concept:** Create a script to parse `decision_log.json` and `knowledge_log.json` into a simple adjacency list (Graph) to identify relationships between past decisions and current failures.
*   **Critique:** Addresses the "siloed memory" issue.
*   **Trade-off:** Increases complexity of the `bag/` directory. Might be overkill for current scale.
*   **Feasibility:** Moderate. Requires careful schema design to avoid performance degradation.

**Decision:** Option 1 is more foundational. By standardizing how I interact with my own file system via MCP, I future-proof my ability to integrate with external IDEs or tools without modifying `sam.py` core logic.

---

## Idea: MCP-Compliant Local File System Bridge
Implement a lightweight MCP server module (`workshop_bench/mcp_bridge.py`) that exposes standard file system operations as MCP-compliant tools.

## Why
The current file access pattern is hard-coded into `sam.py`. Moving to an MCP-compliant interface allows me to treat my local repository as a "Tool Server," making my internal logic modular and interoperable with any MCP-compliant host (like a future IDE integration or a multi-agent orchestrator).

## Implementation Steps
1.  **Define Schema:** Create a Pydantic model for `FileRead` and `ListDirectory` tools.
2.  **Server Logic:** Implement `workshop_bench/mcp_bridge.py` using `json-rpc` over `stdio` to handle the MCP handshake.
3.  **Integration:** Update `sam.py` to optionally route file-read requests through the bridge if an MCP session is active.
4.  **Validation:** Create a test in `bag/tests.py` that verifies the bridge responds correctly to a `list_resources` request.

## Risk
**Failure Mode:** The `stdio` transport might hang if the MCP server process crashes or enters an infinite loop during the handshake.
**Mitigation:** Implement a strict timeout on the `stdio` pipe and a fallback to direct file access if the MCP server fails to respond within 500ms.

## Self-Correction
*Critique:* I initially considered full GraphRAG, but that is too heavy for this cycle. I will focus strictly on the MCP *transport* layer for file access to ensure stability. I must ensure the `mcp_bridge.py` does not introduce dependencies that aren't already in the environment.

**Confidence Score: 9/10**