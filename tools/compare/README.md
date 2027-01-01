# tools/compare

Pure-Blood comparison driver for MaskVault, Git, and bline evidence runs.

- **Caps:** `Clock`, `Env`, `Fs`, `Process`, `Stdio`; entry `bline_compare.main`; depends on `bline.mask`.
- **Role:** runs comparison workflows over copied synthetic fixture corpora and emits provenance/feature/count evidence for internal comparison reports; builds are pure Blood with host effects in this tool adapter.
- **Security warning:** use only synthetic fixtures or redacted outputs; never include real secrets, private keys, or `.env` contents. Blood crypto is pre-alpha and unaudited.
- **Limits:** missing competitors are reported as missing, never as passes; never modify source projects; evidence is internal-only and not published in the public repo.
- **Boundary:** driver only; not part of the agent tool contract.
