# PassVault Vault & Cryptography Format — v1 Specification

> **Status:** Phase 00 Draft (2026-12-03, revised after Codex review). Canonical wire format and cryptographic contract shared by Brave (`extension/`, TypeScript) and Android (`android/`, Kotlin). All implementations must pass 100% of [`test-vectors.json`](./test-vectors.json).

---

## 1. Cryptographic Primitives & Canonical Encoding Rules

| Primitive / Convention | Standard | Canonical Parsing & Validation Rules |
|---|---|---|
| **KDF** | Libsodium `crypto_pwhash` (`ARGON2ID13`, RFC 9106) | 32-byte output key, exact 16-byte salt (`SALTBYTES = 16`), parallelism fixed at `1`. Reject out-of-bounds params before calling KDF. |
| **AEAD** | Libsodium `crypto_aead_xchacha20poly1305_ietf` | 32-byte key (`KEYBYTES = 32`), exact 24-byte nonce (`NPUBBYTES = 24`), 16-byte Poly1305 tag (`ABYTES = 16`) appended to ciphertext. |
| **Randomness** | OS CSPRNG (`crypto.getRandomValues` / `SecureRandom` / `randombytes_buf`) | **Production writes MUST generate a fresh random 24-byte nonce per encryption.** Fixed nonces are strictly for deterministic test vectors only. |
| **Binary in JSON** | **Canonical padded Base64** (RFC 4648 standard alphabet `+`, `/`, with `=` padding) | Clients MUST reject non-canonical Base64 (missing padding, whitespace, invalid chars, non-zero trailing pad bits) and enforce decoded byte-length bounds before KDF/decryption. |
| **IDs** | Lowercase canonical UUIDv4 (`^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$`) | Used for `vaultId`, `recordId`, `deviceId`, `mutationId`, `exportId`. |
| **Version integers (`formatVersion`, `wrapSchemeVersion`, `keyVersion`, `recoveryKeyVersion`)** | Bounded unsigned 32-bit integers (`1..2147483647`) | In AAD, `str(version)` is canonical base-10 ASCII decimal with **no leading zeros** and no `+` sign (e.g., `"1"`). |
| **Postgres `BIGINT` counters (`vaultVersion`, `revision`)** | **Decimal strings on the wire** (`"0"`, `"1"`, `"42"`, `^(0|[1-9][0-9]{0,18})$`) | Lossless across TypeScript (parsed to `BigInt`) and Kotlin (`Long`, non-negative `0..9223372036854775807`). Never serialize `BIGINT` counters as JSON numbers. |
| **Passphrase Byte Encoding** | UTF-8 after Unicode **NFC** normalization | Reject unpaired UTF-16 surrogates (`0xD800..0xDFFF`) before encoding; normalize via NFC (`passphrase.normalize("NFC")` / `Normalizer.Form.NFC`); **never** trim whitespace; enforce max **1024 UTF-8 bytes** (reject empty or >1024 bytes). |
| **Size Limits (Pre-Decrypt)** | Record plaintext ≤ **64 KiB** (ciphertext ≤ 65552 bytes); Export bundle plaintext ≤ **32 MiB** | Reject oversized envelopes before allocating KDF/AEAD buffers. |

---

## 2. Canonical Associated Data (AAD) Framing

Every AEAD encryption MUST authenticate a length-prefixed binary AAD to prevent cross-vault, cross-record, cross-version, and cross-context ciphertext swapping.

### Length-Prefixed Field Encoding `LP(s)`
For any UTF-8 string `s`:
```
LP(s) = uint32_be(byte_length(utf8(s))) || utf8(s)
```
where `uint32_be` is a 4-byte unsigned big-endian integer.

### Domain-Separated AAD Contexts

All AADs begin with `LP("passvault:v1")` followed by `LP(envelopeType)`:

1. **Passphrase-Wrapped Vault Key (`envelopeType = "key_wrap_passphrase"`):**
   ```
   AAD = LP("passvault:v1")
      || LP("key_wrap_passphrase")
      || LP(vaultId)
      || LP(str(formatVersion))
      || LP(str(wrapSchemeVersion))
      || LP(str(keyVersion))
   ```
2. **Recovery-Wrapped Vault Key (`envelopeType = "key_wrap_recovery"`):**
   ```
   AAD = LP("passvault:v1")
      || LP("key_wrap_recovery")
      || LP(vaultId)
      || LP(str(formatVersion))
      || LP(str(recoveryKeyVersion))
      || LP(str(keyVersion))
   ```
3. **Vault Record (`envelopeType = "vault_record"`):**
   ```
   AAD = LP("passvault:v1")
      || LP("vault_record")
      || LP(vaultId)
      || LP(recordId)
      || LP(str(formatVersion))
      || LP(str(keyVersion))
   ```
   *(Specific item subtype `kind` (`"login"` / `"note"`) is encrypted inside the plaintext JSON payload so the server never learns which records are logins vs. notes; structural domain separation is enforced via authenticated `envelopeType = "vault_record"`.)*
4. **Standalone Encrypted Export (`envelopeType = "export_bundle"`):**
   ```
   AAD = LP("passvault:v1")
      || LP("export_bundle")
      || LP(exportId)
      || LP(str(formatVersion))
      || LP(str(wrapSchemeVersion))
   ```

---

## 3. Key Hierarchy & Versioned Wrapping Scheme Slot (`ADR-007`)

1. **Vault Key (`VK`):** 32 random bytes generated on the client at vault creation (`keyVersion = 1`).
2. **Versioned Wrapping Scheme (`wrapSchemeVersion`):**
   - `wrapSchemeVersion = 1` (**v1 active**): `PWK = Argon2id13(UTF8(NFC(passphrase)), salt, opslimit, memlimit)` (32 bytes).
   - `wrapSchemeVersion = 2` (**reserved slot — not active in v1**): Future passphrase + device-held Secret Key derivation without changing record format (`formatVersion = 1`). Clients on v1 MUST reject unknown `wrapSchemeVersion` values with a clear "update client" error.
3. **Provisional Argon2id Parameters & Enforced Safety Bounds:**
   - **Provisional v1 default** *(subject to Phase 02 benchmark on the owner's physical Android phone; target ~300–700 ms unlock)*:
     - `alg`: `"argon2id13"`
     - `opslimit`: `3`
     - `memlimit`: `67108864` (64 MiB)
     - `salt`: exact `16` random bytes
   - **Enforced client safety bounds on read** (reject any server/export bundle outside these bounds):
     - `alg`: must equal `"argon2id13"`
     - `opslimit`: integer in `[2, 10]` (inclusive)
     - `memlimit`: integer in `[33554432, 268435456]` (32 MiB to 256 MiB, inclusive)
     - `saltB64`: canonical padded Base64 decoding to exact `16` bytes
     - *(Low-KDF fixtures in `test-vectors.json` are marked `"testOnlyLowKdf": true` and MUST remain strictly confined to the unit-test harness — never accepted by production code.)*

---

## 4. Wire Envelopes

### 4.1 Passphrase Key-Wrap Envelope
```json
{
  "formatVersion": 1,
  "envelopeType": "key_wrap_passphrase",
  "vaultId": "<uuidv4>",
  "keyVersion": 1,
  "wrapSchemeVersion": 1,
  "kdf": {
    "alg": "argon2id13",
    "opslimit": 3,
    "memlimit": 67108864,
    "saltB64": "<canonical base64 of 16 bytes>"
  },
  "nonceB64": "<canonical base64 of 24 bytes>",
  "ciphertextB64": "<canonical base64 of 48 bytes (32-byte VK + 16-byte tag)>"
}
```

### 4.2 Recovery Key-Wrap Envelope & Offline Recovery Kit Format
A **second copy of `VK` wrapped by the offline Recovery Key (`RK`)**, stored on the sync server alongside the passphrase wrap:
```json
{
  "formatVersion": 1,
  "envelopeType": "key_wrap_recovery",
  "vaultId": "<uuidv4>",
  "keyVersion": 1,
  "recoveryKeyVersion": 1,
  "nonceB64": "<canonical base64 of 24 bytes>",
  "ciphertextB64": "<canonical base64 of 48 bytes (32-byte VK + 16-byte tag)>"
}
```
- **Offline Recovery Key (`RK`):** 32 random bytes (256 bits) generated on the client and **never** sent to the server.
- **Printable format pattern:** `PV1-` followed by 13 groups of 4 RFC 4648 Base32 uppercase characters (no `=` padding, 52 Base32 symbols total), e.g., the verified fixture value:
  `PV1-73OL-VGDW-KQZB-B7W4-XKMH-MVBS-CD7N-ZOUY-OZKD-EEH6-3S5J-Q5SU-GIIA`
- **Canonical Recovery Kit decoding procedure (strict):**
  1. Trim leading/trailing ASCII whitespace (` `, `\t`, `\r`, `\n`), then uppercase ASCII `a-z` → `A-Z`.
  2. Require prefix `"PV1-"` (or `"PV1 "` if space-separated); strip the `"PV1"` prefix and its single delimiter first — **do not** strip hyphens before validating the `PV1` prefix.
  3. On the remaining payload, strip only ASCII spaces and hyphens (`-`); reject any other separator or non-Base32 character.
  4. Require exact length **52** characters from RFC 4648 Base32 alphabet (`A-Z`, `2-7`).
  5. Decode to bytes and verify exact length **32 bytes** AND that the **4 unused trailing bits** of the 52nd Base32 symbol (`52 * 5 = 260 bits = 256 + 4`) are **all zero** (`lastSymbolValue & 0x0F == 0`). Reject non-canonical encodings.

### 4.3 Encrypted Vault Record Envelope
```json
{
  "formatVersion": 1,
  "envelopeType": "vault_record",
  "vaultId": "<uuidv4>",
  "recordId": "<uuidv4>",
  "keyVersion": 1,
  "nonceB64": "<canonical base64 of 24 bytes>",
  "ciphertextB64": "<canonical base64 of UTF-8 JSON plaintext + 16-byte tag>"
}
```

### 4.4 Decrypted Record Plaintext Schema (`schemaVersion = 1`)
```json
{
  "schemaVersion": 1,
  "kind": "login",
  "title": "Example Site",
  "username": "user@example.com",
  "password": "generated-password",
  "origins": ["https://example.com"],
  "androidApps": [
    {
      "packageName": "com.example.app",
      "signingCertSha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }
  ],
  "notes": "",
  "conflictOf": null,
  "conflictReason": null,
  "createdAt": "2026-12-03T10:00:00Z",
  "updatedAt": "2026-12-03T10:00:00Z"
}
```
- **Required fields for all records:** `schemaVersion` (`1`), `kind` (`"login"` | `"note"`), `title` (string, non-empty), `notes` (string), `conflictOf` (`null` or UUIDv4), `conflictReason` (`null` | `"concurrent_edit"` | `"edited_while_deleted"`), `createdAt` (RFC 3339 UTC), `updatedAt` (RFC 3339 UTC).
- **Additional required fields when `kind == "login"`:** `username` (string), `password` (string), `origins` (array of canonical HTTPS origins `scheme://host[:nonDefaultPort]`, lowercase, no trailing slash, no path), `androidApps` (array of `{ packageName: string, signingCertSha256: string }`).
  - **Mandatory Android signature rule:** Every entry in `androidApps` MUST carry a non-empty lowercase 64-char hex `signingCertSha256`. Clients MUST reject/ignore any entry with an omitted or malformed `signingCertSha256` — **an omitted digest MUST NEVER authorize package-only autofill**.
- **When `kind == "note"`:** `username`, `password`, `origins`, and `androidApps` are omitted (or `null`/empty) and are never offered for autofill.

### 4.5 Standalone Server-Unavailable Encrypted Export (`export_bundle`)
Self-contained file (`passvault-export-v1.json`) that restores onto a clean device with **zero sync server dependency**:
```json
{
  "formatVersion": 1,
  "envelopeType": "export_bundle",
  "exportId": "<uuidv4>",
  "wrapSchemeVersion": 1,
  "exportedAt": "2026-12-03T10:00:00Z",
  "kdf": {
    "alg": "argon2id13",
    "opslimit": 3,
    "memlimit": 67108864,
    "saltB64": "<canonical base64 of 16 bytes>"
  },
  "nonceB64": "<canonical base64 of 24 bytes>",
  "ciphertextB64": "<canonical base64 of UTF-8 JSON ExportPayload + 16-byte tag>"
}
```
- **Key derivation:** `ExportKey = Argon2id13(UTF8(NFC(exportPassphrase)), salt, opslimit, memlimit)` (32 bytes, using the export's own `salt` and KDF params within enforced safety bounds). The UI defaults `exportPassphrase` to the current master passphrase and optionally lets the user choose a separate export passphrase.
- **`exportedAt`:** Explicitly **unauthenticated display metadata** (not bound in AAD; must not be used for security decisions).
- **`ExportPayload` plaintext JSON:** `{ "exportSchemaVersion": 1, "records": [ { "recordId": "<uuidv4>", "payload": { ...DecryptedRecordPlaintext... } } ] }`.
- **Clean-device restore policy (atomic all-or-nothing):**
  1. Validate envelope, KDF bounds, AEAD decryption, JSON schema, and verify **zero duplicate `recordId`s** before touching local storage. Any failure aborts atomically with zero partial writes.
  2. Generate a **fresh local `vaultId`** and a **fresh 256-bit `VK`** (`keyVersion = 1`), wrapped with the user's chosen local master passphrase.
  3. Preserve each imported `recordId` and any `conflictOf` references (re-encrypting every record under the new local `VK` and `vaultId` with fresh nonces).
  4. If the user later connects this restored vault to a sync server, it enrolls as a new vault (or merges explicitly if importing into an existing unlocked vault, assigning fresh `recordId`s on collision).

---

## 5. Key Lifecycle & Rotation Semantics

1. **Master Passphrase Change (Conditional Write, No Re-Encryption Needed):**
   - Generate a fresh 16-byte salt and derive `PWK_new` via Argon2id.
   - Re-wrap existing `VK` (same `keyVersion`) with a fresh 24-byte nonce under `PWK_new`.
   - Upload via `updateKeyWrap` guarded by `expectedVaultVersion` and `expectedKeyVersion`.
   - *Historic backups:* Any previously saved backup of the old `key_wrap_passphrase` remains decryptable with the old passphrase and yields `VK_old`, which still decrypts any historic records encrypted under `VK_old`'s epoch.
2. **Recovery Key Replacement (Conditional Write):**
   - Generate new 32-byte `RK_new`, increment `recoveryKeyVersion`, wrap existing `VK` under `RK_new`, and upload via `updateKeyWrap` guarded by `expectedVaultVersion` and `expectedKeyVersion`.
   - *Historic backups:* Even after replacing `RK` or rotating `VK`, an old Recovery Key can still unwrap `VK_old` from any historic database backup taken prior to replacement, and `VK_old` still decrypts records from that historic epoch.
3. **Vault Key Rotation (`keyVersion` Increment — Conditional Write):**
   - **Distinguish what was compromised:**
     - *If only `VK_old` (e.g., an unlocked device) may have been exposed:* Generate `VK_new` (`keyVersion = oldKeyVersion + 1`) and wrap `VK_new` under fresh nonces using the existing uncompromised passphrase (`PWK`) and `RK`.
     - *If the master passphrase and/or Recovery Key may have been exposed:* **MUST replace each affected unlock secret** (`PWK_new` from a new master passphrase + fresh salt, and/or `RK_new` with `recoveryKeyVersion + 1`) and install both fresh wraps for `VK_new` atomically in the same conditional `rotateVaultKey` call. Reusing a compromised passphrase or Recovery Key to wrap `VK_new` immediately exposes `VK_new` to anyone who obtains the new wrap.
   - Pull latest snapshot (`baseVaultVersion`), verify local outbox is empty (or include pending edits cleanly), re-encrypt all active records under `VK_new` (fresh nonces, updated `keyVersion` in AAD), and commit atomically via `rotateVaultKey` guarded by `expectedVaultVersion == baseVaultVersion` and `expectedKeyVersion == oldKeyVersion`. If another write arrived concurrently, server rejects with `CONFLICT` so the client re-pulls and retries rather than overwriting the concurrent edit.
   - *Historic epoch limit:* Rotation protects **future** records and updates; it cannot retroactively un-expose historic database backups encrypted under `VK_old`, so any potentially exposed site passwords must also be changed.
   - **Stale clients with pending old-key outbox entries:**
     - When a client holding `VK_old` pulls a snapshot with `keyVersion > localKeyVersion`, it MUST **never** discard `VK_old` before inspecting its local outbox.
     - If the local outbox is empty: drop `VK_old`, lock the vault, and prompt the user to unwrap `VK_new`.
     - If the local outbox has pending entries encrypted under `VK_old`: keep the pending ciphertext intact and resolve in strict order:
       1. For any **already-sent `inFlightMutation`**, retry it **unchanged** first (per `spec/sync-protocol.md` Section 5). If the server confirms it already committed before rotation (`applied`), acknowledge it and migrate only any unsent `pendingDraft`.
       2. If the server returns `STALE_KEY_VERSION` (confirming the old-key request never committed), and for any unsent `pendingDraft`, unwrap `VK_new` while `VK_old` is still in memory, decrypt with `VK_old`, re-encrypt under `VK_new` (fresh nonces, updated `keyVersion`, and a **fresh `mutationId`** while retaining its original `baseRevision`/`expectedRevision` conflict precondition), and only then wipe `VK_old`.
     - If `VK_old` is already unavailable (e.g., app restarted while locked before re-encryption): **retain** the old-key outbox ciphertext in an explicit `"unsynced_old_key"` quarantined state and surface it clearly to the user (never silently drop unsynced user edits).
   - **Older standalone exports:** Remain self-contained and decryptable with their own export passphrase.

---

## 6. Encrypted Autofill Matching Contract

1. **Validate destination first:**
   - **Brave:** Verify top-level HTTPS origin (`scheme://host[:port]`) and `(tabId, frameId, document)` identity. Decline `http://` (except explicit `localhost` debug harness), ambiguous frames, or mismatched origins.
   - **Android:** Verify requesting package name **and** `signingCertSha256` (or verified Digital Asset Links in Phase 05, or verified mobile browser origin per Phase 01 Go/No-Go result). Decline unverified web-to-native matches and reject any record missing `signingCertSha256`.
2. **Locked vault behavior (zero-leakage rule):**
   - Never decrypt or leak whether matching credentials exist. Return **only** a single generic `"Unlock PassVault"` action.
   - **Android explicit rule:** When locked, `AutofillService` MUST return the generic `"Unlock PassVault"` prompt for **every** eligible autofill request — **not** only when a matching credential exists — so the mere appearance of the unlock prompt never leaks whether the user has an account for that app or website.
3. **Unlocked vault matching (in-memory only):**
   - Decrypt active (non-deleted) `kind == "login"` records in memory using `VK`.
   - Match against the verified destination, present matching records in extension-owned UI (Brave) or Android's system autofill picker, and inject **only** the single credential the user explicitly selects.
   - Re-verify destination immediately before fill (aborting on navigation/origin change).
4. **Memory hygiene:**
   - Keep decrypted records and any in-memory lookup index strictly in RAM while unlocked.
   - Wipe/drop decrypted data and `VK` immediately on lock or idle timeout. **Never** write a plaintext domain or username index to IndexedDB, Room, SharedPreferences, or logs.
