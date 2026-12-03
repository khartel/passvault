# PassVault Threat Model — v1 Specification

> **Status:** Phase 00 Draft (2026-12-03, revised after Codex review). Applies to PassVault v1 (Brave Manifest V3 extension + native Kotlin/Compose Android app + Supabase sync backend).

---

## 1. Protected Assets

1. **Stored credentials & vault payloads:** Usernames, passwords, URLs/origins, app bindings, titles, notes, and custom fields.
2. **Vault Key (`VK`):** Random 256-bit symmetric key that encrypts all records in a vault.
3. **Master Passphrase & Offline Recovery Key (`RK`):** User-held secrets that unwrap `VK`.
4. **Local unlock state:** In-memory `VK` (Brave session storage / Android memory) and Android Keystore-wrapped local unlock secret.
5. **Sync session credentials:** Managed Supabase Auth JWTs (carrying signed `session_id`), refresh tokens, and session-bound `deviceId` state.

---

## 2. Trust Boundaries

| Boundary | Trusted Side | Untrusted Side | Control |
|---|---|---|---|
| **Client ↔ Sync Server** | Installed Brave extension / Android app | Supabase Postgres, RPC/Edge runtime, network | Zero-knowledge AEAD encryption (`XChaCha20-Poly1305`) before upload; AAD binds `(envelopeType, vaultId, recordId, formatVersion, keyVersion)`; server never receives passphrase, `VK`, or plaintext. |
| **Brave Extension ↔ Webpage** | Privileged extension service worker & popup | Arbitrary web pages, iframes, DOM scripts, isolated content scripts | Session unlock material never accessible to content scripts; extension-owned user approval bound to `(tabId, frameId, origin/document)`; fresh exact-HTTPS-origin check immediately before fill. |
| **Android `AutofillService` ↔ Requesting App/Browser** | PassVault `AutofillService` + local Room DB | Requesting apps, mobile browsers, spoofed views | Locked vault returns generic unlock action only (zero account leakage); native app matching requires verified package name **and** `signingCertSha256` (never package-only); mobile browser origin reporting verified by Phase 01 Go/No-Go spike; web-to-native matches declined until Phase 05 Digital Asset Links. |
| **User A ↔ User B & Active vs. Revoked Sessions** | Authenticated `auth.uid()` + server-verified `session_id` | Other users, revoked sessions, spoofed `deviceId`s | Postgres RLS + RPCs derive the device strictly from `(auth.uid(), session_id)` and require `devices.revoked_at IS NULL` on every read/write; direct client table writes closed. |

---

## 3. Attacker Models & Mitigations

### A. Breached Database or Stolen Server Backup
- **What the attacker gets:** Account metadata, wrapped `VK` blobs, KDF parameters & salts, nonces, and encrypted record ciphertexts.
- **Mitigation:** All sensitive record fields are encrypted with `VK` (XChaCha20-Poly1305 + fresh 192-bit nonces + AAD). Plaintext cannot be read without unwrapping `VK`.
- **Honest limit (`ADR-007`):** Because v1 stores the passphrase-wrapped `VK` on the server without a separate device-held Secret Key, an attacker with a database dump can mount an **offline Argon2id brute-force attack** against the master passphrase. v1 mitigates this via strong passphrase requirements and benchmarked Argon2id parameters, and reserves a versioned wrapping-scheme slot (`wrapSchemeVersion = 2`) in `spec/vault-format.md` for a future device-held Secret Key.

### B. Compromised or Malicious Sync Server (Active Attacker)
- **Tampering / Ciphertext Swapping:** Mitigated by AEAD tags and AAD binding `(envelopeType, vaultId, recordId, formatVersion, keyVersion)`. Swapping a ciphertext between records, vaults, or key-wrap contexts causes decryption failure.
- **KDF Downgrade / Resource DoS:** Clients enforce strict min/max bounds on Argon2id `opslimit` and `memlimit` and reject oversized/malformed inputs before running key derivation or decryption.
- **Honest limit (Rollback / Omission / Withholding):** Because `vaultVersion` and deletion flags are server-controlled and outside record AAD, a client can flag an obvious monotonic drop (`returnedVaultVersion < lastSeenVaultVersion`), **but a malicious server can still relabel an older valid snapshot with a higher `vaultVersion`, omit records, or falsely return `"unchanged"` — for both existing clients and clean installs.** Cryptographic rollback/omission resistance (e.g., Merkle transparency logs or signed out-of-band checkpoints) is explicitly out of scope for v1 and must be disclosed honestly.

### C. Malicious Webpage, Lookalike Domain, or Phishing Frame (Brave)
- **Mitigation:** No silent autofill (`ADR-006`). Default to exact HTTPS origin matching. Approval happens in extension-owned UI (popup/shortcut), never via webpage-clickable DOM buttons. Re-verify `(tabId, frameId, origin/document)` immediately before filling; abort if navigation occurred between approval and fill.

### D. Lost or Stolen Device
- **Locked device:** Protected by OS lock screen, Android Keystore + `BiometricPrompt` (or Brave idle auto-lock clearing session `VK`), and Android backup/transfer exclusions (`allowBackup=false` + `dataExtractionRules`).
- **Unlocked device or suspected compromise:** Revoking the device immediately blocks future sync reads, writes, and re-enrollment for that session even while its Supabase JWT is unexpired.
- **Honest limit:** Revocation cuts off **future** sync only — an offline stolen device still holds whatever encrypted local copy it already downloaded (and an unlocked device exposes plaintext while unlocked). Recovery requires rotating `VK` (`keyVersion + 1`) and changing any potentially exposed site passwords.

### E. Service Outage or Forgotten Master Passphrase
- **Forgotten master passphrase (server available):** Unwrap the server's recovery-wrapped copy of `VK` using the offline **Recovery Kit** (`RK`).
- **Sync server permanently unavailable:** Restore credentials onto a clean device from a **standalone encrypted export** (`export_bundle`) with zero server dependency.
- **Both master passphrase and Recovery Kit lost (with no unlocked device):** Vault is permanently unrecoverable by design.

---

## 4. Server-Visible Operational Metadata (Explicit Inventory)

The sync server **can** see:
- `user_id` (Supabase Auth account identifier), account email, and Supabase `session_id`.
- `vault_id`, `vault_version`, `key_version`, and vault creation/update timestamps.
- Key-wrap metadata: `format_version`, `wrap_scheme_version`, `recovery_key_version`, Argon2id `alg` / `opslimit` / `memlimit` / `salt`, and 24-byte AEAD nonces.
- `device_id`, `session_id` binding, device label/platform, creation time, last sync time, and `revoked_at`.
- Per-record structural metadata: `record_id` (random UUIDv4), `revision`, `key_version`, `format_version`, 24-byte AEAD `nonce`, `deleted` boolean flag, `updated_at` / `deleted_at` timestamps, and ciphertext byte length.
- Mutation idempotency metadata: `mutation_id`, `request_hash`, `record_id`, `result_status`, and timestamps in `processed_mutations`.
- `envelopeType` is structurally known from context (`key_wrap_passphrase`, `key_wrap_recovery`, `vault_record`).

The sync server **cannot** see:
- Master passphrase, `PWK`, `VK`, or `RK`.
- **Item subtype (`kind`: `login` vs. `note`):** Stored **only inside the encrypted record payload**, never in a plaintext server column or outer envelope field.
- Usernames, passwords, URLs/origins, Android package/signature bindings, titles, notes, or conflict metadata.

---

## 5. Explicit v1 Non-Goals

- Protecting against a compromised OS, rooted/malware-infected phone, or malicious browser extension with host permissions.
- Protecting plaintext after it has been legitimately autofilled into a destination website or app.
- Detecting server rollback, snapshot relabeling, or record omission by a compromised server.
- Shared/team vaults, passkeys/WebAuthn, or hiding sync traffic patterns/record counts from the server.
