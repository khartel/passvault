# PassVault

A zero-knowledge, offline-first password manager designed for personal daily use across **Brave (desktop browser extension)** and **Android (native app + OS autofill)**, with a clean path to separate personal vaults for others later.

> **Project Status (2026-12-03): Phase 00 Complete (Spec-Only)**
> Phase 00 produced a reviewed threat model, vault format, sync protocol, and golden test vectors (`spec/`). The cryptographic vectors were independently checked with `libsodium.so.23` (1.0.18), and the parser-rejection fixtures were checked against the specified rules. Application implementation, live sync testing, and verification on Brave and physical Android are still pending. Phase 01 requires owner review of `spec/`, closure of `Q-01`–`Q-03`, and separate owner approval.

---

## Planned v1 Behavior

- **Zero-knowledge storage:** The sync server receives encrypted vault records and wrapped vault keys. The master passphrase and raw vault key stay client-side, and approved autofill passes only the selected credential to the destination site or app. All sensitive fields (usernames, passwords, URLs/origins, Android app bindings, titles, notes, and item subtypes `kind`) are encrypted client-side before sync.
- **Offline-first & cross-device sync:** Every device keeps a local encrypted vault (`IndexedDB` in Brave, `Room/SQLite` on Android) so search and autofill work offline. Edits sync automatically via a single Supabase runtime (local Supabase CLI + `adb reverse` for dev → Supabase Free for remote testing).
- **Safe, user-approved autofill:** Automatic login form detection with explicit user approval before filling or saving — strict exact-HTTPS-origin matching in Brave, and verified package + `signingCertSha256` matching on Android (`AutofillService`). Mobile browser coverage depends on the Phase 01 Go/No-Go spike, and a locked vault offers the same generic `"Unlock PassVault"` action for every eligible request so it never leaks whether an account exists.

---

## Planned Stack

| Surface | Proposed Technology |
|---|---|
| **Brave Extension** | TypeScript, Chrome Manifest V3, IndexedDB, pinned Libsodium |
| **Android App & Autofill** | Kotlin, Jetpack Compose, `AutofillService`, Room (SQLite), Android Keystore + `BiometricPrompt`, pinned Libsodium |
| **Sync Backend** | Supabase Auth + PostgreSQL + Row-Level Security (RLS) + Postgres RPC (local via Supabase CLI → Supabase Free) |
| **Shared Contract** | Language-neutral specification & golden crypto test vectors (`spec/`) |

---

## Planned Cryptography & Sync Summary

- **Key Derivation:** Argon2id (`libsodium` `crypto_pwhash` `ARGON2ID13`) with NFC-normalized UTF-8 passphrases and enforced client parameter bounds.
- **Authenticated Encryption:** `XChaCha20-Poly1305` (`crypto_aead_xchacha20poly1305_ietf`) with fresh 24-byte random nonces per write and length-prefixed AAD binding `(envelopeType, vaultId, recordId, formatVersion, keyVersion)` on **vault records**, with separate length-prefixed AAD contexts for key wraps and exports.
- **Recovery & Portability:**
  - Offline **Recovery Kit** (`PV1-...` Base32 key that unwraps the server-held recovery copy of the Vault Key).
  - **Standalone encrypted export** (`export_bundle`) that restores onto a clean device even when the sync server is unavailable.
- **Simplified Snapshot Sync:** Designed for roughly **1,000 total records** (active + permanent deletion markers). Uses a vault-level `vaultVersion` counter (`unchanged` when matching a non-null version; clients request a full snapshot at cold start and on manual Force Sync), revision-checked writes (`expectedRevision` + `mutationId` idempotency), permanent deletion markers (no cursors or tombstone expiry), a two-slot durable outbox, conflict-copy preservation, and session-bound device revocation on both reads and writes.

---

## Known Security Limits (v1)

The sync server still sees operational metadata (account/vault/device IDs, KDF parameters & salts, nonces, record sizes, and sync timestamps). Because v1 stores the passphrase-wrapped Vault Key on the server (`ADR-007`), a database breach permits offline Argon2id guessing, so v1 relies on a strong master passphrase and benchmarked Argon2id parameters. A compromised server can replay, omit, or withhold records. Device revocation blocks future sync for the revoked session, leaves previously downloaded local data on that device until wiped, and cannot block a fresh sign-in by someone who still controls the account's auth credentials. See [`spec/threat-model.md`](./spec/threat-model.md) for full trust boundaries.

---

## Repository Layout

```text
passvault/
├── AGENTS.md                  # Standing AI assistant rules & authorisation boundaries
├── CLAUDE.md                  # Pointer to canonical project instructions
├── README.md                  # You are here
├── spec/                      # Phase 00 specifications & golden crypto vectors
│   ├── threat-model.md        # Assets, trust boundaries, attacker models & honest limits
│   ├── vault-format.md        # Wire envelopes, AAD framing, KDF bounds, rotation & export
│   ├── sync-protocol.md       # Vendor-neutral snapshot sync, RPC/RLS & conflict rules
│   └── test-vectors.json      # Deterministic vectors verified against libsodium.so.23
└── projects_roadmap/          # Living roadmap, ADRs, open questions & verification gates
    ├── README.md              # Roadmap overview & phase status table
    ├── instructions.md        # Engineering, security, commenting & verification rules
    ├── architecture.md        # Proposed target architecture
    ├── decisions.md           # Architecture Decision Records (ADR-001–ADR-007)
    ├── open-questions.md      # Pending owner decisions (Q-01–Q-08)
    ├── verification-checklist.md
    ├── todo.md
    ├── completed.md
    └── phases/                # Phase 00 through Phase 06 plans
```

---

## Security & Verification Gates

- **Phases 01–04:** Dummy credentials only.
- **Phase 05 (Personal Real-Vault Gate):** Requires passing the Phase 04 Postgres backup/restore drill, a named human/third-party crypto review (`Q-05a`), and real-device security acceptance on Brave + physical Android before storing real personal passwords.
- **Phase 06 (Pre-Sharing Gate):** Requires a full independent security review (`Q-05b`), signed Android releases, and always-on Postgres with automated encrypted backups before inviting other users.

---

## Roadmap & Next Steps

1. Review the Phase 00 specs in [`spec/`](./spec/).
2. Confirm open near-term decisions [`Q-01`–`Q-03`](./projects_roadmap/open-questions.md):
   - **`Q-01`:** Confirm Kotlin/Compose (`ADR-002`), the Supabase + snapshot-sync approach (`ADR-005`), and user-approved autofill (`ADR-006`).
   - **`Q-02`:** Choose the final Android `applicationId`.
   - **`Q-03`:** Confirm testing Brave Android first and Chrome Android as comparison/fallback (the physical-device spike determines which browser, if any, v1 can safely support for mobile web autofill).
3. Authorise **Phase 01** to begin the Brave MV3 and Android `AutofillService` spikes.
