# bline.store

Durable local `.bline/` store and at-rest encoding layer.

- **Caps:** `Clock`, `Fs`, `Random`; depends on `bline.mask`, `bline.snapshot`, `bline.identity`.
- **Role:** manages objects, manifests, checkpoints, lane refs, lanes/agents/claims, events, merge state, remotes, vault/keys/trust, scan cache, object index, and opt-in encrypted storage via a root `store.key` pointer to an external 64-hex key.
- **Security warning:** store contents are unencrypted by default; opt-in encryption uses a `BLINE1` ChaCha20-Poly1305 envelope with deterministic nonces (content equality leaks) and pre-alpha, unaudited Blood crypto. Lock markers and the `store.key` pointer remain plaintext; directories/files are `0700`/`0600` masked by umask.
- **Limits:** local single-host store; no network service; GC/retention and operator-only provisioning live in the engine/CLI.
- **Boundary:** no agent-callable raw-secret restore; raw store files must not be exposed through agent tools.
