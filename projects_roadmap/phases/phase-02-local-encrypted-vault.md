# Phase 02 — Local Encrypted Vault & Android Hardening

## Objective
Replace the Phase 01 dummy credentials with a real, offline-first, zero-knowledge encrypted local vault on both Brave and Android that passes 100% of `spec/test-vectors.json`, with Android OS-level hardening built in from the start.

## Why this phase exists
Sync is useless until local encryption, lock/unlock, storage durability, Android backup/screen/clipboard protections, and offline autofill are rock-solid on each device. Building the local vault first lets us thoroughly test wrong passphrases, corrupted ciphertext, service-worker restarts, and biometric fallback in isolation.

## Dependencies
- Phase 00 (`spec/vault-format.md`, `spec/test-vectors.json`).
- Phase 01 (working Brave MV3 and Android `AutofillService` spikes + pinned Libsodium smoke test).
- Owner confirmation of default auto-lock timeout & clipboard clear policy (`Q-04`).

## Deliverables
- **Shared crypto compliance:**
  - Implement Argon2id + pinned Libsodium XChaCha20-Poly1305 (with AAD binding and versioned wrapping-scheme slot) in both `extension/` (TypeScript) and `android/` (Kotlin).
  - Benchmark Argon2id parameters on the owner's actual Android phone and enforce safe parameter bounds.
  - Automated unit tests in both repos passing 100% of `spec/test-vectors.json` (including tamper/wrong-AAD rejection).
- **Encrypted local storage & in-memory matching:**
  - `extension/`: IndexedDB storing encrypted records, `lastSeenVaultVersion`, and durable local outbox (ready for Phase 03).
  - `android/`: Room (SQLite) storing encrypted records, `lastSeenVaultVersion`, and local outbox, readable directly by `AutofillService` when the app UI is closed.
  - Encrypted autofill matching per `spec/vault-format.md`: locked vault returns generic unlock action only; unlocked vault decrypts and matches in memory only (cleared on lock, no persistent plaintext domain index).
- **Android platform hardening:**
  - Explicitly exclude vault DB, session tokens, and local unlock state from **both** cloud backup and device-to-device transfer (`android:allowBackup="false"` + `dataExtractionRules` verified in test).
  - Apply `FLAG_SECURE` to sensitive screens (unlock, credential detail, password view).
  - Mark copied passwords as sensitive (`ClipDescription.EXTRA_IS_SENSITIVE`) and clear on a best-effort timeout only if PassVault's clip is still current (documenting OS clipboard-history caveats honestly).
- **Core vault UX (both platforms — dummy credentials only):**
  - Create, read, edit, delete, and search credentials locally.
  - Strong password generator (configurable length/character sets).
  - Lock/unlock flow: session-only unlock + idle auto-lock in Brave (inaccessible to content scripts); Android Keystore + `BiometricPrompt` quick unlock on Android, **with verified fallback to master passphrase on biometric cancellation or Keystore key invalidation**.
  - Explicit confirmation prompts before saving or updating a detected credential.
  - Standalone encrypted vault export and clean-device, **server-unavailable** restore drill.

## Risks
- `allowBackup=false` alone can still allow device-to-device transfer on newer Android versions — configure and test `dataExtractionRules` explicitly.
- Accidentally leaking plaintext into `chrome.storage.local`, Android SharedPreferences, or debug logs — audit storage and logging paths before finishing the phase.

## Expected outcome
Both Brave and Android work independently as real, hardened, offline-first encrypted password managers with verified cross-platform ciphertext compatibility (an encrypted export created in Brave restores cleanly on Android with no server running, and vice versa).
