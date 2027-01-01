# bline

**bline** (from *bloodline*) is an AI-native control plane for coding agents:
secret-aware read/write, signed whole-workspace checkpoints and safe rewinds,
encrypted sync, and three-way merge. It is written in pure
[Blood](https://github.com/anomalyco/blood) with explicit capability
boundaries and no FFI.

> **Status: early development.** The deterministic masking core and its
> formal model are implemented and tested. Snapshot, identity, sync, store,
> engine, MCP server, agent CLI mirror, and skills are specified and under
> active implementation. Nothing here is security-production-ready; see
> **Limitations** below.

## Why bline

Existing agent checkpointing is usually tool-specific, session-bound, and
blind to secrets. Existing masking tools protect prompts but have no history,
provenance, or collaboration model. bline combines both boundaries:

- **Masking on every read**: detected secrets and PII are replaced with
  deterministic `[TAG_n]` tokens before content reaches an agent. Raw values
  never come back through a tool response.
- **Local restore on write**: agents edit masked text; writes resolve tokens
  only into files on disk, after an automatic safety checkpoint.
- **Whole-workspace snapshots**: checkpoints capture the live working tree,
  including changes made by shells and subagents, not just one tool's edits.
- **Safe rewind**: restoring a checkpoint first records the current state,
  so rewinds are append-only and themselves reversible.
- **Signed history and encrypted sync**: checkpoints are Ed25519-signed;
  trusted keys are operator-managed; work travels as recipient-encrypted,
  signed bundles through a shared directory hub.
- **Deliberate merge**: divergent peers fast-forward only when safe,
  otherwise merge three-way and resolve conflicts explicitly.
- **Agent-native protocol**: MCP tools describe preconditions and defaults,
  carry truthful annotations, return bounded deterministic JSON, and give
  sanitized recovery hints on failure.

## Agent surface

Agents and subagents use one closed contract through two adapters over a
shared dispatcher:

- **MCP stdio**: `bline mcp --root DIR`
- **Agent CLI mirror**: `bline agent <tool> --root DIR` (one JSON request
  object on stdin, identical payload JSON or sanitized error on stdout,
  exit `0` success / `1` tool error / `2` usage error)

Tools: `safe_read_file`, `safe_write_file`, `safe_delete_file`, `mask_text`,
`scan_path`, `checkpoint`, `status`, `diff`, `log`, `rewind`, `sync_push`,
`sync_pull`, `sync_merge`, `merge_commit`, `merge_abort`, `merge_take`.

There is no agent-callable raw-secret restore and no vault, trust, key, or
remote-mutation tool. Structured agent skills ship in `.opencode/skills/`.

Operator commands are separate and intentional: `init`, `import-git`,
`identity`, `trust`, `remote`, `mcp`, `lane` (`create`/`remove`/`list`),
`agents` (`add`/`revoke`/`list`), `claim` (`acquire`/`renew`/`release`/`list`),
`gc` (`--apply`; dry-run default), `events` (`list --lane LANE [--since SEQ]`),
and `worktree` (`create`/`remove`/`list`/`hook-create`/`hook-remove`). `init --key-file PATH` enables
opt-in at-rest encryption by writing a root `store.key` pointer (0600) to an
external 64-hex key file and encrypting `.bline` data files with
ChaCha20-Poly1305 (deterministic nonce; content equality leaks, and Blood
crypto is unaudited).
`lane` creates a named per-lane head ref forked from a trusted checkpoint;
`agents` registers per-agent public keys and lane grants; `claim` manages
TTL path leases; `gc` is operator-only garbage collection pinned by every lane
head and imported peer tip, retaining reachable checkpoints, manifests, and
objects while pruning unreachable data and expired claim tombstones; `events`
reads the append-only per-lane event log for checkpoints and claim lifecycle
using a `--since` cursor; `worktree` materializes a lane head into a checkout
directory with a shared `.bline` pointer, and `worktree create --masked`
writes a token-only checkout for read/review convenience (not a build/test
sandbox or security boundary). The closed agent tool set remains the 16 tools listed above;
head-scoped tools accept an optional `lane` field defaulting to `main` (responses
echo the resolved lane), while `safe_read_file`, `mask_text`, and `scan_path`
do not accept `lane`. `sync_push` and `sync_pull` currently support the `main` lane only; `sync_merge` and `merge_*` accept an optional `lane`.
`import-git` is the only operator
command that creates a baseline checkpoint: it adopts the live working tree
of an existing Git project once, never imports Git history, leaves `.git/`
and `.gitignore` untouched, and rolls back on failure.

## Workspace layout

| Path | Purpose |
| --- | --- |
| `packages/bline/mask` | Pure masking core: detectors, validators, vault, restore, scan |
| `packages/bline/snapshot` | Pure canonical manifests, paths/ignore, DAG, diff, merge planning |
| `packages/bline/identity` | Pure signing, verification, key wrapping, AEAD helpers |
| `packages/bline/sync` | Pure bundle format, trust-aware verification, line merge |
| `packages/bline/store` | Local `.bline/` store and vault adapters |
| `packages/bline/engine` | Checkpoint, rewind, sync, merge, import workflows |
| `packages/bline/mcp` | Shared dispatcher, MCP server, agent CLI call surface |
| `apps/bline` | Agent CLI mirror and operator provisioning CLI |
| `tools/wasm/probe` | Pure-core wasm32-wasi probe |
| `tools/compare` | Competitive masking/workflow comparison driver |
| `tools/bench` | Pure-Blood git-parity benchmark harness |

The workspace pins Blood toolchain **0.0.26**. Build and test from the
repository root:

```sh
blood check
blood lint
blood test
blood test --engine vm --skip-tag native
blood test docs
blood build bline.main --dev
```

First-party `.Blood` dependencies are pinned in `package.lock`: `regex`,
`mcp`/`mcp.stdio` (with transitive `jsonrpc`), and `verify` for tests.
`diff` is intentionally not used because it requires `allow_ffi`.

## Release binaries

Release builds are produced on native CI runners using the pinned Blood
0.0.26 toolchain, not by cross-compiling from Linux:

- Linux x86_64 and arm64
- macOS arm64
- Windows x86_64

macOS x86_64 is unavailable because no official Blood 0.0.26 toolchain is
published for it. Release archives include `README.md`, both licenses, and
`SHA256SUMS.txt`.

## Limitations

- Blood's `std.crypto` primitives and BLAKE3 are pre-alpha and unaudited.
  Signing and encryption are designed around them with no unsigned or
  plaintext fallback, but must not be treated as production-grade security.
- By default the local `.bline/` store and vault are not encrypted at rest;
  they rely on filesystem permissions and the tool sandbox. `init --key-file
  PATH` opts into at-rest encryption via a root `store.key` pointer (0600) to
  an external 64-hex key file: `.bline` data files use a ChaCha20-Poly1305
  envelope with deterministic nonce (content equality leaks) and unaudited
  Blood crypto. Lock markers and the root `store.key` pointer remain plaintext.
- Per-lane checkpoints and claims are available through the engine/operator
  CLI (`lane`, `agents`, `claim`) and through the closed agent tools' optional
  `lane` field (default `main`). Claims are enforced on lane-scoped safe
  writes/deletes; per-lane merge state is implemented for `sync_merge` and
  `merge_*`, while `sync_push` and `sync_pull` currently support the `main`
  lane only. The separate-UID Unix socket proxy primitive is implemented
  (`proxy serve`/`proxy call`, 0600 socket), but bline does not drop UIDs or
  enforce a container sandbox itself; masked worktrees are read/review
  conveniences, and `.bline` permissions remain 0700/0600.
- Syncing grants trusted recipients access to all tracked workspace content;
  the vault, keys, trust anchors, and config are never synced.
- The MVP remote is a file-backed shared-directory hub, not a network
  service. HTTP transport, key rotation, and alternate merge bases are
  deferred. The `worktree` command is implemented as a lane checkout backend
  (native-worktree roots resolve the shared `.bline` pointer and imply their lane; a mismatched explicit lane fails `LaneMismatch`).
  Masked worktrees are token-only read/review conveniences, not a security
  boundary.
  Operator-only `gc` is implemented with a
  dry-run default and `--apply` to prune unreachable checkpoints/objects and
  expired claim tombstones while retaining all lane heads and peer tips.
- Masking covers built-in detectors and registered custom terms; values that
  are substrings of rendered tokens and token-shaped raw input follow the
  documented protected-syntax semantics.

## License

Licensed under either of Apache License, Version 2.0 or MIT license at your
option (`LICENSE-APACHE`, `LICENSE-MIT`).
