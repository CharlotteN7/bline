# bline.mcp

Closed 16-tool MCP stdio adapter over `bline.engine`.

- **Caps:** `Clock`, `Fs`, `Random`, `Stdio`; depends on `bline.engine`, `bline.mask`, `bline.store`, `mcp`, `mcp.stdio`.
- **Role:** exposes the fixed agent tool catalog with deterministic compact JSON, truthful annotations, sanitized retryable errors/hints, lane args on head-scoped tools, and no raw-secret restore tool.
- **Security warning:** MCP transport/schema correctness is not a sandbox; agent shells can still access raw files unless a separate OS/UID boundary is used. `bline proxy serve|call` provides a 0600 Unix-socket adapter over the same dispatch for separate-UID owner/worker deployment. Blood crypto is pre-alpha and unaudited.
- **Limits:** tool names/order are fixed at 16; `safe_read_file`, `mask_text`, and `scan_path` do not accept `lane`; `sync_push`/`sync_pull` currently support `main` only; `sync_merge` and `merge_*` accept `lane`.
- **Boundary:** never add admin/provisioning or raw-secret operations to the agent surface.
