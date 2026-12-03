# Phase 00 — Spec, Cryptography & Threat Model (Spec-Only)

## Objective
Lock down PassVault's security boundaries, versioned vault wire format, cryptography parameters, encrypted autofill matching contract, simplified sync protocol, and cross-platform golden test vectors **before** writing any client or backend code.

## Why this phase exists
In a cross-platform password manager (TypeScript in Brave + Kotlin on Android), an ambiguous crypto or sync format causes silent incompatibility or security bugs that are painful to migrate later. Writing the spec and golden test vectors first guarantees both clients produce and read byte-identical ciphertext from day one.

## Dependencies
- Explicit owner authorisation for **Phase 00 (spec-only)** — drafting `spec/` contracts and generating deterministic test-vector artifacts. (`Q-01`–`Q-03` gate Phase 01, `Q-04` gates Phase 02.)

## Deliverables
- `spec/threat-model.md`:
  - Protected assets, attacker models (breached server, stolen backup, malicious webpage, lost unlocked device), trust boundaries, explicit list of server-visible operational metadata (including whether `recordType` is visible in the outer envelope or kept inside the encrypted payload), offline Argon2id guessing trade-off (`ADR-007`), and explicit v1 non-goals/limits (including server rollback/withholding and offline-device data retention after revocation).
- `spec/vault-format.md`:
  - Exact versioned wire/envelope encodings and AAD byte encodings binding `(envelopeType, vaultId, recordId, formatVersion, keyVersion)` with explicit domain separation for key wrap vs. record encryption (keeping item subtype `kind` encrypted inside the payload).
  - **Versioned key-wrapping scheme slot** (`ADR-007`) so v1 uses a passphrase-derived key while a future v2 can add a device-held Secret Key without a breaking wire-format rewrite.
  - Passphrase UTF-8 normalization policy, provisional Argon2id KDF parameters + min/max safety bounds (kept provisional until Phase 02 benchmarks on the owner's actual Android phone), and Libsodium XChaCha20-Poly1305 AEAD layout.
  - Lifecycle rules for **passphrase changes**, **recovery-key replacement**, **vault-key rotation**, and how stale clients and older backups behave after rotation.
  - **Offline Recovery Kit** format (a second copy of the Vault Key wrapped by the high-entropy offline Recovery Key) and **standalone encrypted export** format (usable even when the sync server is permanently unavailable).
  - **Encrypted autofill matching contract:** validate requesting browser/app first; when locked, offer only a generic unlock action (revealing zero matching accounts); after unlock, decrypt locally and match in memory only (cleared on lock, no persistent plaintext domain index).
- `spec/sync-protocol.md`:
  - Abstract sync contract (vendor-neutral so PassVault can move off Supabase later without rewriting clients).
  - Account/session model (managed Supabase Auth strictly separated from vault unlock) and server-side **`devices`-table revocation** enforced on **both reads and writes** even when a revoked device still holds an unexpired JWT.
  - **Simplified snapshot sync:** single vault-level `vaultVersion` counter (`unchanged` response when `lastSeenVaultVersion == vaultVersion`), full encrypted vault snapshot pull when changed, transactional writes checking `expectedRevision` + `mutationId` idempotency and bumping `vaultVersion`, **permanent deletion markers** (never expired in v1 — no cursors or expired-cursor resync), atomic local record/outbox & snapshot/version updates preserving pending local edits, conflict-copy representation, and edit-vs-delete semantics.
  - Evaluation note comparing **Postgres RPC + RLS** vs. a thin **Supabase Edge Function** for the conditional write path.
- `spec/test-vectors.json`:
  - Deterministic cross-platform golden test vectors for Argon2id key derivation, key wrapping/unwrapping, record encryption/decryption, and AAD tamper rejection — explicitly noting that **fixed nonces are for test vectors only** and production writes must always generate fresh random 192-bit nonces.

## Risks
- Over-engineering the spec with enterprise features (shared vaults, passkeys, CRDTs, change-feed cursors) — keep v1 strictly scoped to single-owner personal vaults with snapshot pulls and permanent deletion markers.
- Choosing Argon2id parameters too heavy for older Android phones or too weak for offline guessing resistance — include explicit device benchmarking targets in Phase 02.

## Expected outcome
A crisp, reviewable `spec/` folder that TypeScript (`extension/`) and Kotlin (`android/`) can implement independently while staying 100% interoperable. No application code yet.
