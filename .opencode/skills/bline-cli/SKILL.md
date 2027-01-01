---
name: bline-cli
description: Use the bline agent CLI mirror when MCP is unavailable or from shell-only subagents; send one JSON request object and receive the same payload as MCP.
---

# bline CLI mirror

For shell-only subagents, call one bline tool per process:

```sh
printf '%s' '{"path":"src/main.blood"}' | bline agent safe_read_file --root .
```

- Request: one JSON object matching the tool's input schema on stdin.
- Response: one compact JSON payload (or structured error) on stdout.
- Exit codes: `0` success, `1` tool error, `2` usage error.

## Workflow

Use `status`, `safe_read_file`, `safe_write_file`, `safe_delete_file`, `mask_text`, `scan_path`, `checkpoint`, `diff`, `log`, `rewind`, `sync_push`, `sync_pull`, `sync_merge`, `merge_take`, `merge_commit`, `merge_abort` exactly as in the MCP tool contract. Head-scoped tools accept an optional `lane` field defaulting to `main` and echo it in the response; `safe_read_file`, `mask_text`, and `scan_path` do not accept `lane`. `sync_push` and `sync_pull` currently support the `main` lane only; `sync_merge` and `merge_*` accept lanes, with per-lane pending merge state. Native worktree roots imply their lane from the shared `.bline` pointer and fail `LaneMismatch` for a conflicting explicit lane. `rewind` and `sync_merge` default to `dry_run: true`; destructive execution requires `dry_run: false` (and `confirm: true` for rewind). `sync_merge` takes exactly one of `peer` or `checkpoint`. Retry `LaneBusy`, `ClaimConflict`, and `ClaimExpired`; diagnose lane/authorization failures (`LaneNotFound`, `LaneMismatch`, `KeyNotAuthorized`, `RevokedActor`) using the structured `code`/`hint`.

Never expect raw secrets in any response; tokens are restored only into local files by `safe_write_file` or `merge_take`. Operator/provisioning commands (`init`, `import-git`, `identity`, `trust`, `remote`, `lane`, `agents`, `claim`, `events`, `gc`, `worktree`, `proxy`) are not part of the agent mirror.
