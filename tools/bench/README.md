# `tools/bench` — pure-Blood git-parity benchmark harness

`bline_bench` is the CP6 benchmark harness (performance-parity spec, design
D11/D13). It generates a deterministic 2,000-file corpus (text + binary), runs
equivalent git and bline workflows natively, and emits per-workflow median and
p95 latency plus git/bline ratios as machine-readable JSON and Markdown.

It is **pure Blood** (no FFI, no foreign tooling in the build). The only host
effects are `std.sys.Fs` (scratch workspaces), `std.sys.Process` (running
`git`, `cp`, and the `bline` binary — `cp -a` is used only to copy the corpus
template and restore the bline baseline snapshot, outside the timed region),
`std.sys.Clock` (timing), and `std.sys.Stdio` (report output) — all explicit
adapters, matching the harness package caps.

## Build

```sh
BLOOD_TOOLCHAIN=0.0.26 ~/.blood/bin/blood build bline_bench.main
# produces ./bline_bench
```

Run from the repository root so the default `workloads/bin/bline_prod`
(and fallback `workloads/bin/bline`) resolve. Use `--bin` or `BLINE_BIN` to
point at a specific binary otherwise.

## Usage

```sh
./bline_bench [flags]
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `--files N` | `2000` | corpus size (text + binary split ~4:1) |
| `--seed N` | `0x9E3779B97F4A7C15` | deterministic corpus seed |
| `--warmups N` | `3` | warmup iterations per workflow |
| `--iterations N` | `15` | measured iterations per workflow |
| `--bin PATH` | env `BLINE_BIN` / `workloads/bin/bline_prod` / `workloads/bin/bline` | bline binary |
| `--workdir DIR` | `/tmp/opencode/bline_bench_<pid>` | scratch directory |
| `--help` | — | usage text |

Reports are written to `<workdir>/bench_report.json` and
`<workdir>/bench_report.md`; the Markdown report is also printed to stdout.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | run completed and every threshold was met |
| `1` | run completed but a threshold was **not** met (gate failure) or a tool call failed |
| `2` | usage error |
| `3` | missing baseline: `git` or the bline binary could not run (never reports a pass) |

A missed threshold is reported honestly (`gate_passed: false`, nonzero exit);
it is never silently recorded as a pass. No fake baselines: if `git` or the
bline binary is absent, the run refuses and exits `3` before measuring.

## What is measured

Equivalent workflows, one git CLI command vs one `bline agent` CLI-mirror
call, each timed end-to-end with `std.sys.Clock` (monotonic nanoseconds):

| Workflow | Git | Bline |
| --- | --- | --- |
| `status_clean` | `git status --porcelain` | `bline agent status {}` |
| `status_dirty` | `git status --porcelain` (one file modified) | `bline agent status {}` (same file modified) |
| `checkpoint` | `git add -A && git commit -m bench` | `bline agent checkpoint {"message":"bench"}` |
| `diff` | `git diff` (one file modified) | `bline agent diff {}` (masked diff) |
| `log` | `git log -n 20 --oneline` | `bline agent log {"limit":20}` |
| `rewind` | `git restore .` (revert dirty worktree to HEAD) | `bline agent rewind {dry_run:false,confirm:true}` to the baseline checkpoint |

The corpus is generated once from the seed and written identically into the
`git/` and `bline/` scratch workspaces (each workspace is populated from a
one-time template via the host `cp -a`; the corpus itself is never re-written).
`status_clean`, `status_dirty`, `diff`, and `log` are read-only, so the
workspace state is identical across iterations by construction. The `log`
workflow builds a small fixed history (5 commits / 5 checkpoints) in both
systems so the comparison exercises multi-entry history, not a single entry.
`checkpoint` and `rewind` mutate history; between iterations the workspaces are
reset to the identical baseline:

- git: `git reset --hard HEAD~1` (checkpoint) / re-modify the same file
  (rewind — `git restore .` returns to the clean baseline exactly);
- bline (append-only history): the warm baseline workspace (corpus + `.bline/`
  after the initial checkpoint) is snapshotted once, and each iteration restores
  that snapshot with `cp -a` before re-dirtying one file, so the measured
  checkpoint/rewind runs against an identical, warm (objects present) starting
  state rather than re-hashing all 2,000 files.

Reset time is never part of the timed region. The same dirty marker file
(`src/d00/file0000.txt`) is modified in both systems.

### Statistics

Medians and p95 are computed from the collected nanosecond samples. p95 uses
the nearest-rank method (`ceil(0.95 * n) - 1`). Ratios are `bline / git`.
Acceptance per the spec:

- `all_median_le_git`: every workflow's bline median `<=` git median;
- `hot_paths_strictly_faster`: `status_clean`, `status_dirty`, and `checkpoint`
  bline medians are strictly `<` git medians.

## Documented deviation: CLI mirror, not persistent MCP

The spec allows measuring bline through "the bline binary/MCP or CLI via
`std.sys.Process`". This harness measures bline through the **agent CLI
mirror** (`bline agent <tool> --root DIR`), one JSON request per process. A
full persistent MCP stdio client (which would hold a warm session and amortize
process startup and JSON dispatch) was judged too large for a bounded,
robust first implementation and is **not** implemented here.

Consequences, stated explicitly so results are not misread:

- Every timed bline operation includes OS process startup, JSON stdin/stdout,
  and CLI argument dispatch — the same per-call overhead that the git baseline
  also pays, so the comparison is process-vs-process, not persistent-vs-CLI.
- The persistent-MCP numbers in `docs/BENCHMARKS.md` are therefore **not**
  directly comparable to this harness's CLI numbers; the CLI mirror is
  consistently slower than persistent MCP (documented in
  `docs/ARCHITECTURE_REVIEW.md`). This harness is the required pure-Blood gate
  artifact; the persistent-MCP measurement path remains future work.

## Corpus

- 1 in 5 files is binary (`bin/dNN/fileNNNN.bin`, deterministic pseudo-random
  bytes, first byte NUL so content is never valid UTF-8); the rest are text
  (`src/dNN/fileNNNN.txt`, deterministic ASCII lines).
- The corpus is secret-free by construction (synthetic benchmark fixtures
  only); bline's `diff` still runs its full masked-diff pipeline, which is a
  no-op pass over secret-free content but still measures the scan + line-diff
  cost.
- `seed` and a BLAKE3 content hash (hex) are recorded in the report for
  reproducibility.

## Limitations

- p95 is nearest-rank, not linear-interpolated (documented above).
- CLI-mirror measurement includes process startup (documented above).
- Blood's BLAKE3/`std.crypto` primitives are pre-alpha and unaudited; the
  harness only *hashes* synthetic corpus content and never touches secrets.
- On the local dev host, bline's `checkpoint` and `rewind` (signed, append-only,
  durable) remain slower than git; the harness records this honestly and the
  gate fails rather than fabricating a pass.
