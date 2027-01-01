# bline.snapshot

Pure content-addressed snapshot, manifest, ignore-matching, and checkpoint DAG core.

- **Caps:** none (`[]`); deterministic pure Blood.
- **Role:** builds canonical manifests, computes object/checkpoint ids, validates signed checkpoint payloads (including legacy pre-lane payload decoding), plans three-way merges, and provides DAG/LCA helpers.
- **Security warning:** BLAKE3 and related Blood crypto primitives are pre-alpha and unaudited; do not claim production-grade security.
- **Limits:** paths are workspace-relative outside `.bline`/`.git`; oversized/oversized-entry and symlink/hardlink policies are enforced by callers using configured limits.
- **Boundary:** no host effects, secrets, or agent tools live here.
