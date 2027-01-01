# bline.identity

Pure identity, signing, trust, lane/agent authorization, and bundle-crypto core.

- **Caps:** none (`[]`); depends only on `bline.snapshot`.
- **Role:** Ed25519 identity/checkpoint signing and verification, trust anchors/revocation, lane/agent record validation, `lane_authorized`, and X25519/HKDF-SHA256/ChaCha20-Poly1305 sealing helpers.
- **Security warning:** `std.crypto` and BLAKE3 are pre-alpha and unaudited; no unsigned or plaintext-fallback acceptance is intended, but this is not production-grade security.
- **Limits:** checkpoint/record formats are versioned; unsupported versions and malformed hex/ids fail closed.
- **Boundary:** pure core; operator provisioning and agent operations are exposed through other packages.
