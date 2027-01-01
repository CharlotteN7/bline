# bline.sync

Pure encrypted sync-bundle codec, closure selection, verification, and three-way merge core.

- **Caps:** none (`[]`); depends on `bline.snapshot` and `bline.identity`.
- **Role:** encodes/validates recipient-encrypted signed bundles, selects checkpoint/object closure, verifies bundle headers/payloads, and computes deterministic three-way merge plans.
- **Security warning:** uses pre-alpha, unaudited Blood crypto primitives through `bline.identity`; do not treat as production-grade security.
- **Limits:** bounded bundle sizes/entry counts; recipient/trust/signature/closure failures reject the whole bundle fail-closed.
- **Boundary:** pure core; remote hub I/O and workspace application are host-effect workflows in `bline.engine`.
