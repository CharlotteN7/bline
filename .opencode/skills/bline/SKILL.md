---
name: bline
description: Use bline's MCP tools to read and edit workspace files without exposing secrets, checkpoint safely, diff changes, rewind, and sync/merge with trusted peers.
---

# bline (MCP-first)

Bline exposes one closed set of agent tools over MCP stdio (`bline mcp --root DIR`). Raw secrets never come back through a tool response.

## Workflow

1. Start with `status` to see head, dirty files, and merge state.
2. Read a file with `safe_read_file` before editing it. Detected secrets appear as `[TAG_n]` tokens.
3. Edit the masked text and write it with `safe_write_file`; tokens are restored locally and a restore point is created before mutation. Delete only with `safe_delete_file`. Never bypass bline for edits.
4. Call `checkpoint` at meaningful boundaries and before risky work. Inspect with `diff` (masked, bounded), `log`, and `status`.
5. `rewind` defaults to `dry_run: true`. Review the plan, then call with `dry_run: false` and `confirm: true`. History is append-only (pre_restore and rewind checkpoints).
6. `sync_push` publishes missing history to a configured remote; `sync_pull` verifies imports (dry_run supported) and only fast-forwards a clean workspace. Use `sync_merge` with `dry_run: true` first, then execute. Resolve conflicts with `merge_take` (`side`: `ours` or `theirs`), then `merge_commit` or `merge_abort`.
7. If a merge is pending, checkpoint/rewind/push/merge are blocked until you finish or abort it.

## Tools

`safe_read_file` (path), `safe_write_file` (path, content, optional lane default main), `safe_delete_file` (path, optional lane default main), `mask_text` (text, optional terms), `scan_path` (optional path), `checkpoint` (optional message, optional lane default main), `status` (optional lane default main), `diff` (optional checkpoint, optional lane default main), `log` (optional limit, optional lane default main), `rewind` (checkpoint, dry_run default true, confirm default false, optional lane default main), `sync_push` (remote, optional lane default main), `sync_pull` (remote, dry_run default false, optional lane default main), `sync_merge` (exactly one of peer/checkpoint, dry_run default true, optional message, optional lane default main), `merge_take` (path, side, optional lane default main), `merge_commit` (optional message, optional lane default main), `merge_abort` (optional lane default main).

Head-scoped tools accept an optional `lane` field defaulting to `main`; responses echo the resolved `lane`. `safe_read_file`, `mask_text`, and `scan_path` do not accept `lane`. `sync_push` and `sync_pull` currently support the `main` lane only; `sync_merge` and `merge_*` accept lanes. Pending merge state is per-lane. In a native worktree, the lane is implied by the shared `.bline` pointer; an explicit mismatched lane fails `LaneMismatch`.

## Safety

- There is no raw-secret restore tool; raw values never cross the tool boundary.
- Operator/provisioning commands (`init`, `import-git`, `identity`, `trust`, `remote`, `lane`, `agents`, `claim`, `events`, `gc`, `worktree`, `proxy`) are not agent tools.
- Never read `.bline`, `.git`, or keys directly. Never put real secrets in fixtures.
- Lane and claim errors are structured `{code, message, retryable, hint}`: retry `LaneBusy`, `ClaimConflict`, and `ClaimExpired`; check lane existence/key/actor authorization for `LaneNotFound`, `LaneMismatch`, `KeyNotAuthorized`, `RevokedActor`; resolve lane conflicts before `merge_commit`/`merge_abort`. Follow `hint` and do not echo sensitive request content.
