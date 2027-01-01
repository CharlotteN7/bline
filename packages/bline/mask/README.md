# bline.mask

Pure masking core for bline (`caps: []`, no host effects). It detects secrets
and personal data in UTF-8 text, replaces selected spans with deterministic
reversible tokens, restores text for local writes only, and scans text without
returning raw matched values.

## Guarantees

- **Tokens**: canonical `[TAG_n]` with uppercase tag and `n >= 1`; same
  `(tag, value)` always reuses its token; new values get the next unused index
  for the tag; indices are never reused (skipped literal-avoidance indices are
  consumed permanently).
- **Tags**: custom labels `[A-Z][A-Z0-9]{0,15}` that are not built-in tags;
  built-ins are `CONN`, `SECRET`, `ID`, `CARD`, `USCC`, `PHONE`, `EMAIL`, `IP`.
- **Priority**: custom > `CONN` > `SECRET` > `ID`/`CARD`/`USCC` >
  `PHONE`/`EMAIL`/`IP`; ties by leftmost start, longest span, fixed category
  order, custom registration order. Selected spans never overlap or nest.
- **Detectors**: provider keys (OpenAI/Anthropic/Stripe/GitHub/GitLab/AWS/
  Slack/Google/npm/HuggingFace), JWT, Bearer token, PEM private-key blocks,
  sensitive `.env` assignments, credential connection strings, CN resident ID
  (GB 11643-1999 check digit), US SSN, Luhn cards, USCC (GB 32100-2015 check
  digit), CN mobile/E.164 phones, emails, strict IPv4/IPv6 (excludes
  `v1.2.3.4` and `12:34:56`).
- **Literal tokens**: token-shaped spans in input are protected syntax. When
  masking rewrites text, literal token-shaped occurrences in copied gaps get
  one added backslash; restore removes it. The allocator skips any token
  index referenced in the input and any canonical token string present as a
  substring. See the F1 proof tension in `docs/FORMAL.md`: a raw input that
  consists only of token-shaped text is treated as already masked.
- **Restore**: resolves `[TAG_n]`, `[tag_n]`, `{{TAG_n}}`, `<TAG_n>` with
  optional inner spaces in brace/angle wrappers; any unescaped unbound token
  fails with `Error.UnknownToken` and returns no output. Restore is for
  local write paths only and is never exposed as an MCP tool.
- **Scan**: `scan_text(text, vault)` is non-mutating, reports 1-based line,
  byte column, tag, and a redacted preview (`"****"` between at most the first
  two and last two characters, forced unequal to the value); vault entries are
  never returned.
- **Custom terms**: `register_custom(vault, label, value)` validates label and
  value (1..1024 bytes) and fails without mutating the vault; callers persist
  the returned vault atomically (CP4). Custom terms have highest priority and
  longest-match-first behavior. Existing custom terms are detected without
  resending them.

## Public API (`mask.blood`)

| Item | Purpose |
| --- | --- |
| `Vault { version, entries: Vec<VaultEntry> }`, `VaultEntry { tag, index, value, custom }` | Persistent pure vault value; core never reads or writes files. |
| `Vault.empty()`, `Vault.token_for`, `Vault.index_for`, `Vault.value_for`, `Vault.custom_count` | Lookup and inspection. |
| `register_custom(vault, label, value) -> Vault fails { Error }` | Validated custom-term registration. |
| `CustomTerm { label, value }` | Input pair for `mask_with_terms`. |
| `mask_text(text, vault) -> MaskResult` | Mask built-ins and existing custom terms. |
| `mask_with_terms(text, vault, terms) -> MaskResult fails { Error }` | Register terms in order, then mask. |
| `restore_text(text, vault) -> str fails { Error }` | Tolerant fail-closed restore; local callers only. |
| `scan_text(text, vault) -> ScanResult` | Non-mutating redacted scan (`Finding { start, end, line, column, tag, preview }`). |
| `MaskResult { masked, vault, bindings, changed }`, `TokenBinding { token, tag, index }` | Output plus updated vault and unique token bindings; `changed == false` means vault untouched. |
| `Error { InvalidLabel, EmptyValue, ValueTooLong, UnknownToken, InvalidText }` | Typed failures (copy/equality/show). |

Constant: `CUSTOM_VALUE_MAX_BYTES = 1024` (custom labels are 1..16 bytes
matching `[A-Z][A-Z0-9]{0,15}`; vault records carry version `1`).

## Vault isolation and storage

- The core is pure and stateless across calls; the caller supplies and
  persists the vault. CP4 stores it at `.bline/vault.json` with owner-only
  permissions, excludes it from snapshots/bundles, and never returns it over
  MCP.
- `mask_text` takes the vault by value and returns the updated vault only on
  success; invalid custom terms fail before masking. Raw matched values live
  only inside `VaultEntry.value` returned to the local caller; scan findings,
  previews, and errors never include them.
- No raw-secret restore function is exposed through MCP; `restore_text` exists
  for local write/merge resolution only. `restore_text` and `mask_text` do not
  log or return partial output on failure.

## Verification and formal checks

- Unit/vector tests: `mask_core_tests.blood` (allocation, priority, detectors,
  validators, escaping, tolerant restore, unknown tokens, scan, F1).
- Property test: 250 seeded trials of round-trip, idempotence, raw absence,
  vault uniqueness, mixed secrets/PII/custom terms (`mask_core_tests.blood`).
- Formal model: `formal_tests.blood` proves the finite vault/masking protocol
  model with `verify.Model` (exhausted state space) and catches `NoEscape`,
  `ReuseIndex`, and `LeakRaw` mutants via `verify.breaks`.
- `docs/FORMAL.md` chapter M contains definitions, theorem statements, proof
  sketches, assumptions, and the F1 universal-round-trip vs idempotence
  tension (open decision for the owner).
- Run `blood test packages/bline/mask` (and the workspace VM gate
  `blood test --engine vm --skip-tag native`); all core tests are pure and
  VM-runnable.

## Limits

- Detector recall is pattern-catalogue bounded; no finding means "not matched
  by the catalogue", not "no secret exists". Custom terms are caller-supplied;
  values are not semantically classified.
- Raw values equal to a substring of token syntax (for example `"1"`) cannot
  be guaranteed absent from masked output; test fixtures use realistic values.
- The core does not encrypt the vault; protection at rest depends on CP4 file
  permissions and sandboxing. Blood crypto (used in later cores) is pre-alpha
  and unaudited.

## Security and limits

- BLAKE3 and related Blood crypto primitives used by adjacent packages are
  pre-alpha and unaudited; do not treat the project as production-grade
  security.
- Never store real secrets, fixture secrets, or private keys in tracked files.
- This package is a pure core with no host effects and is never exposed as an
  agent-callable raw-secret restore tool.
