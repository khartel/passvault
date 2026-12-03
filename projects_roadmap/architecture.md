# Architecture — PassVault (Proposed Target v1 Design)

> **Status:** Proposed target architecture (updated 2026-12-03 after Antigravity + Codex + Claude review; remains proposed until `ADR-002`, `ADR-004`, `ADR-005`, and `ADR-006` are accepted and Phase 00 spec is reviewed). No code has been written yet. Update this document whenever implementation diverges or an ADR supersedes a choice.

## 1. High-Level Overview

PassVault is an **offline-first, zero-knowledge password manager** built for daily use across two primary surfaces first:

1. **Brave Desktop Extension (`extension/`)** — TypeScript + Chrome Manifest V3 + IndexedDB + pinned Libsodium.
2. **Android Mobile App (`android/`)** — Native Kotlin + Jetpack Compose + Android `AutofillService` + Room (SQLite) + Android Keystore (`BiometricPrompt`) + pinned Libsodium.
3. **Sync Backend (`backend/` / Supabase)** — Single Supabase runtime from local to cloud: **Supabase Auth + PostgreSQL + Row-Level Security (RLS) + Postgres RPC (or thin Edge Function)**, run locally via the Supabase CLI (`localhost` + `adb reverse`) and deployed to **Supabase Free** for remote testing (`ADR-005`). The abstract HTTP/sync contract lives in `spec/sync-protocol.md` to avoid permanent vendor lock-in.
4. **Shared Spec & Golden Vectors (`spec/`)** — Single versioned vault format, crypto specification, sync protocol contract, and cross-platform test vectors shared by TypeScript and Kotlin.

Core UX principle: **automatic detection, user-approved fill, and automatic sync**. Every client can unlock, search, edit, and autofill from its local encrypted vault even when completely offline.

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│  Brave Extension (TS / MV3)  │        │ Android App (Kotlin/Compose) │
│  - Isolated Content Script   │        │ - Compose UI Screens         │
│  - Privileged SW / Popup     │        │ - AutofillService (bg-safe)  │
│  - IndexedDB (encrypted)     │        │ - Room/SQLite (encrypted)    │
│  - Pinned Libsodium          │        │ - Keystore + BiometricPrompt │
└──────────────┬───────────────┘        └──────────────┬───────────────┘
               │ HTTPS (ciphertext + metadata only)    │
               └───────────────────┬───────────────────┘
                                   ▼
                 ┌───────────────────────────────────┐
                 │  Supabase (Local CLI → Free Cloud)│
                 │  - Managed Auth (no custom auth)  │
                 │  - RLS + devices-table revocation │
                 │  - Snapshot pull (vaultVersion)   │
                 │  - Revision-checked atomic writes │
                 │  - Permanent deletion markers     │
                 └─────────────────┬─────────────────┘
                                   ▼
                 ┌───────────────────────────────────┐
                 │  PostgreSQL                       │
                 │  - Users, devices, wrapped keys   │
                 │  - Vault version + encrypted rows │
                 │  - Permanent deletion markers     │
                 └───────────────────────────────────┘
```

---

## 2. Zero-Knowledge Cryptography & Key Management

### Separation of Auth and Vault Unlock
- **Server sign-in (account authentication):** Managed **Supabase Auth** proves who may read/write encrypted blobs for a vault (avoiding hand-rolled password hashing/session auth).
- **Vault unlock (master passphrase):** Entered **only** inside the installed client (Brave extension or Android app) and never sent to the server.

### Key Hierarchy
1. **Vault Key (`VK`):** Random 256-bit symmetric key generated on the client when the vault is created.
2. **Versioned Wrapping Scheme Slot:** `spec/vault-format.md` reserves a versioned key-wrapping scheme field so v1 uses a passphrase-derived wrapping key while a future v2 could add a device-held Secret Key (1Password-style) without a breaking wire-format rewrite.
3. **Passphrase Wrapping Key (`PWK`):** Derived from the user's master passphrase + random salt via **Argon2id** (RFC 9106) with versioned parameters stored alongside the wrapped key and bounded to safe minimums/maximums on read (kept provisional until Phase 02 benchmarks on the owner's actual Android phone).
4. **Wrapped Vault Key:** `VK` encrypted with `PWK` using **Libsodium XChaCha20-Poly1305** with a dedicated key-wrap context in Associated Data (AAD). Stored on the server so a newly signed-in device can unwrap `VK`.
5. **Recovery Key (`RK`):** High-entropy random key printed/saved offline as a **Recovery Kit**, which independently wraps a **second copy of `VK`**. A server account reset restores sync access only — never vault decryption without either the master passphrase or the Recovery Kit.

### Record Encryption & Encrypted Matching
- Encrypt **all sensitive fields** together as an encrypted payload: usernames, passwords, URLs/domains, titles, notes, and custom fields.
- Cipher: **Libsodium XChaCha20-Poly1305** with a fresh random 192-bit nonce per write.
- **Authenticated Associated Data (AAD):** Bind `vaultId`, `recordId`, `formatVersion`, and `recordType` into the AEAD tag so ciphertext cannot be swapped across vaults, records, or types without detection.
- **Autofill matching when encrypted:** Validate the requesting browser/app first. While locked, offer only a generic unlock action (revealing zero matching account names/domains). After unlock, decrypt records locally and match in memory only (cleared on lock; no persistent plaintext domain index).
- **Cross-platform test vectors:** Published in `spec/test-vectors.json` and verified in both TypeScript and Kotlin unit tests before both clients write records.

### Local Quick Unlock & Platform Hardening
- **Android:** Optional biometric quick unlock backed by **Android Keystore + `BiometricPrompt`** (with passphrase fallback on biometric cancellation or key invalidation). Explicitly exclude vault DB, tokens, and unlock state from both cloud backup and device-to-device transfer (`dataExtractionRules` + `allowBackup=false`), apply `FLAG_SECURE` to sensitive screens, and mark copied passwords sensitive with best-effort timeout clear.
- **Brave Extension:** Session-only unlock in memory / `chrome.storage.session` (strictly inaccessible to content scripts) with an idle auto-lock timeout, restrictive MV3 CSP, and clean handling of service-worker restarts.

---

## 3. Simplified Sync Protocol & Conflict Handling

Designed for right-sized personal scale (hundreds of encrypted records per vault):

- **Offline-first local store:** IndexedDB (Brave) and Room/SQLite (Android) store encrypted records, the last seen `vaultVersion`, and a durable local **outbox** of pending mutations.
- **Snapshot pull with `vaultVersion`:** Client sends `lastSeenVaultVersion` on startup, resume, reconnect, and active sessions. If nothing changed, the server returns `unchanged` (no payload). Otherwise, the server returns a consistent full encrypted vault snapshot (including permanent deletion markers). Applying a snapshot preserves any pending local outbox edits atomically.
- **Revision-checked writes:** Client pushes encrypted mutations with a `mutationId` (idempotent retries) and `expectedRevision` (optimistic concurrency). Inside a single Postgres transaction (via Postgres RPC + RLS, or thin Edge Function), the server verifies vault ownership and active non-revoked device status, checks `expectedRevision`, writes the record or permanent deletion marker, and increments `vaultVersion`.
- **Permanent deletion markers:** Never expire deletion markers in v1 — they are tiny at personal vault scale and permanently eliminate resurrection bugs and expired-cursor recovery.
- **Conflicts:** If two devices edit the same record offline (`expectedRevision` mismatch), preserve both versions (conflict copy) and let the user resolve after client-side decryption — never silently overwrite.
- **Device revocation:** Enforced on **both reads and writes** against a `devices` table (since Supabase JWTs remain valid until expiry). Revocation cuts off future sync; an already-offline device may still retain previously downloaded local data.

---

## 4. Autofill Trust Boundaries

- **Brave (Manifest V3):**
  - Isolated content script detects visible login fields; session unlock material is never accessible to content scripts.
  - Extension-owned approval (popup/shortcut) binds authorization to `(tabId, frameId, document/origin)` and performs a fresh exact-HTTPS-origin check immediately before fill.
  - Rejects mismatched origins, ambiguous frames, and navigation changes between approval and fill; requires explicit user confirmation before filling or saving/updating.
- **Android (`AutofillService`):**
  - Runs even when the PassVault UI is completely closed — reads directly from the local encrypted Room database and triggers unlock if locked.
  - Phase 01 Go/No-Go spike tests both an explicitly bound native test app (verified by package name + signing certificate) and target Android browser origin reporting (`Q-03`), declining web-to-native matches until Phase 05 Digital Asset Links validation exists.

---

## 5. Known Limitations & Trust Model Honesty

- **Operational metadata:** The server still sees account identifiers, device activity, record counts/sizes, and sync timestamps.
- **Offline guessing on server breach:** Because v1 stores the passphrase-wrapped Vault Key on the server, a server breach allows offline Argon2id guessing against the master passphrase. Strong passphrases + Argon2id raise the cost; a versioned slot in `spec/vault-format.md` leaves room for a future device-held Secret Key (`ADR-007`).
- **Server rollback/withholding:** Authenticated encryption + revision checks protect against accidental overwrites and tampering, but a compromised server could withhold updates or replay older valid records. Clients can detect some rollback via last-seen `vaultVersion`; clean-install rollback detection is out of scope for v1 and will be documented honestly before any public security claims.
- **Endpoint compromise:** End-to-end encryption protects server-side data; an attacker who controls an unlocked device, a compromised client build, or the destination webpage after autofill can read plaintext.
