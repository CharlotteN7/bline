# tools/wasm/probe

Pure-Blood WebAssembly probe for the `caps: []` cores.

- **Caps:** none (`[]`); depends on `bline.mask`, `bline.snapshot`, `bline.identity`, `bline.sync`.
- **Role:** builds as a small `wasm32-wasi` module whose `main` verifies each pure core is ready; used as a no-host-effect portability gate.
- **Security warning:** core crypto primitives are pre-alpha and unaudited; the probe does not claim production security.
- **Limits:** only checks core readiness; host-effect engine/store/CLI paths are outside this probe.
- **Boundary:** not an agent tool; build with the pinned Blood 0.0.26 toolchain and wasm linker configuration.
