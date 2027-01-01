# bline.engine

Host-effect workspace control plane over `bline.store` and the pure cores.

- **Caps:** `Clock`, `Fs`, `Random`; depends on `bline.mask`, `bline.snapshot`, `bline.identity`, `bline.sync`, `bline.store`.
- **Role:** workspace scanning with disposable cache, masked safe read/write/delete, signed checkpoints, append-only rewind, encrypted sync/merge workflows, lanes, per-agent authorization, path claims, per-lane event log, worktree materialization (including masked checkouts), operator GC, and Git import.
- **Security warning:** opt-in at-rest encryption and masked worktrees are convenience controls; the Unix-socket proxy primitive (`proxy serve`/`proxy call`) is implemented with a 0600 socket, but bline does not drop UIDs or enforce a container sandbox itself. Blood crypto is pre-alpha and unaudited.
- **Limits:** single workspace root with per-lane refs; native-worktree roots resolve the shared `.bline` pointer and imply their lane (mismatched explicit lane fails `LaneMismatch`); per-lane merge state and sync push/pull/merge support optional lanes. Claims are enforced in safe writes/deletes and merge/sync apply preflight.
- **Boundary:** provisioning (`lane`, `agents`, `claim`, `gc`, `events`, `worktree`, `init`, `trust`, `remote`) is operator-only; agents use the closed 16-tool contract.
