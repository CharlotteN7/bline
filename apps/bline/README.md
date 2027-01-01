# bline CLI

Operator CLI and MCP launcher (`bline`).

- **Caps:** `Clock`, `Env`, `Fs`, `Random`, `Stdio`; entry `bline.main`; depends on `bline.identity`, `bline.store`, `bline.engine`, `bline.mcp`.
- **Role:** runs `proxy serve|call` (0600 Unix socket closed-tool proxy for separate-UID owner/worker isolation), `mcp --root DIR`, the machine-readable agent mirror `agent <tool> --root DIR`, and operator-only commands (`init` including `--key-file`, `import-git`, `identity`, `trust`, `remote`, `lane`, `agents`, `claim`, `events`, `gc`, `worktree`, `proxy`).
- **Security warning:** `init --key-file PATH` opts into at-rest ChaCha20-Poly1305 encryption using an external 64-hex key and unaudited Blood crypto; default store is plaintext. Agent shells and `.bline` access require OS/container isolation (not yet implemented).
- **Limits:** operator commands are separate from the closed 16 agent tools; no raw-secret restore is exposed; remote is a file-backed hub; native-worktree roots resolve the shared `.bline` pointer and imply their lane (mismatched explicit lane fails `LaneMismatch`); per-lane merge state is implemented for `sync_merge`/`merge_*`, while `sync_push`/`sync_pull` remain `main` only.
- **Boundary:** keep MCP and CLI agent mirror payloads/exit codes (0 success, 1 tool error, 2 usage error) in lockstep.
