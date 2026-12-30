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

`safe_read_file` (path), `safe_write_file` (path, content), `safe_delete_file` (path), `mask_text` (text, optional terms), `scan_path` (optional path), `checkpoint` (optional message), `status`, `diff` (optional checkpoint), `log` (optional limit), `rewind` (checkpoint, dry_run default true, confirm default false), `sync_push` (remote), `sync_pull` (remote, dry_run default false), `sync_merge` (exactly one of peer/checkpoint, dry_run default true, optional message), `merge_take` (path, side), `merge_commit` (optional message), `merge_abort`.

## Safety

- There is no raw-secret restore tool; raw values never cross the tool boundary.
- Operator commands (init, import-git, identity, trust, remote) are not agent tools.
- Never read `.bline`, `.git`, or keys directly. Never put real secrets in fixtures.
- Errors are structured `{code, message, retryable, hint}`; follow `hint` and do not echo sensitive request content.
