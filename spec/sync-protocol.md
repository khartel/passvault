# PassVault Sync Protocol — v1 Specification

> **Status:** Phase 00 Draft (2026-12-03, revised after Codex review). Vendor-neutral abstract sync contract for personal vault scale (hundreds of encrypted records), implemented on a single Supabase runtime (Local CLI → Supabase Free) per `ADR-005`.

---

## 1. Design Principles & Portability

1. **Vendor-neutral contract:** Clients communicate through a typed `SyncTransport` interface (`enrollVault`, `registerDevice`, `revokeDevice`, `pullSnapshot`, `pushMutation`, `updateKeyWrap`, `rotateVaultKey`). In v1, `SyncTransport` maps to Supabase Auth + Postgres RPC/RLS; moving off Supabase later requires replacing only the transport adapter.
2. **Right-sized snapshot sync (v1 ceiling):**
   - Designed for personal vaults up to **~1,000 total records** (active + permanent deletion markers). If a vault ever approaches or exceeds ~1,000–2,000 records, revisit incremental sync in a future v2 protocol rather than bloating v1.
   - Monotonic vault-level **`vaultVersion`** (`BIGINT`, serialized as decimal string on the wire).
   - Full encrypted snapshot pulls gated by `lastSeenVaultVersion` (`null` on clean install or forced full pull → always returns snapshot; matching non-null version → returns `"unchanged"`).
   - Per-record **`expectedRevision`** (`BIGINT` decimal string) optimistic concurrency and **`mutationId`** idempotency bound to a canonical request hash.
   - **Permanent deletion markers** (never expired in v1; tombstoned `recordId`s can never be resurrected).

---

## 2. Session-Bound Device Authorization & Revocation

### Why Tuple-Only `deviceId` Checks Are Insufficient
Supabase JWTs remain valid until expiry even after a device is revoked, and a revoked session could spoof another active `deviceId` if the server only checked `deviceId ∈ user.devices`.

### Mandatory Session Binding
1. Every Supabase Auth JWT carries a server-signed `session_id` claim (`auth.jwt() ->> 'session_id'`).
2. `devices` table columns:
   `device_id (uuid PK)`, `user_id (uuid NOT NULL)`, `vault_id (uuid NOT NULL)`, `auth_session_id (uuid UNIQUE NOT NULL)`, `label (text)`, `platform ('brave' | 'android')`, `created_at`, `last_seen_at`, `revoked_at (timestamptz nullable)`.
3. **Bootstrap Exceptions (`enrollVault` & `registerDevice`):**
   - These two RPCs are the **only** narrowly scoped exceptions to the "caller must already have an active device" rule. Both still require a valid `auth.uid()` and signed `session_id` and MUST reject any `session_id` already present in `devices` with `revoked_at IS NOT NULL` (`DEVICE_REVOKED`) so a revoked session can **never** re-enroll itself:
     - **`enrollVault({ vaultId, passphraseWrap, recoveryWrap, deviceLabel, platform })`:** Enforces one personal vault per user in v1 (`UNIQUE(user_id)` on `vaults`). If the user has no vault yet, atomically creates the `vaults` row (`vault_version = 0`, `key_version = 1`, validated envelopes) AND inserts the first active `devices` row bound to `(auth.uid(), vault_id, session_id)`. If retried by the **same** active session for the same `vaultId`, returns `{ vaultId, deviceId, vaultVersion: "0" }` idempotently; if called when a different vault already exists for `auth.uid()`, returns `CONFLICT`.
     - **`registerDevice({ deviceLabel, platform })`:** Used by a clean device joining an existing account. Looks up the caller's owned vault (`SELECT vault_id FROM vaults WHERE user_id = auth.uid()` — returning `NOT_FOUND` if the user has not enrolled a vault yet, so a clean device discovers its owned `vaultId` automatically without out-of-band input). Rejects if `session_id` is revoked; returns existing active `{ vaultId, deviceId }` if already bound to `session_id`; otherwise inserts a new active `devices` row bound to `(auth.uid(), vault_id, session_id)` and returns `{ vaultId, deviceId }`.
4. **Every normal sync read and write (`pullSnapshot`, `pushMutation`, `updateKeyWrap`, `rotateVaultKey`, `revokeDevice`):**
   - Server derives the caller's device **strictly from `(auth.uid(), session_id)`** — never trusting a caller-supplied `deviceId` alone.
   - Requires `devices.revoked_at IS NULL` and `devices.vault_id = target_vault_id`.
   - If revoked or unregistered, immediately returns `DEVICE_REVOKED` (`403`) even with an unexpired JWT.
5. **Who may revoke, re-enrollment after revocation & boundary:** Any **active, non-revoked** device belonging to `auth.uid()` may call `revokeDevice(targetDeviceId)` (including self-revocation on sign-out). Revoking sets `devices.revoked_at = now()` and preserves the `(auth_session_id, revoked_at)` row permanently so that JWT/session can never read, write, or re-enroll.
   - *Legitimate re-enrollment path:* If a legitimate user signs out and performs a **fresh Supabase Auth sign-in** after revocation, Supabase issues a brand-new `session_id`. Calling `registerDevice` with that new session passes the revoked-session check (which only blocks the old revoked `session_id`) and binds a fresh active `device_id`. **Required Phase 03 exit test:** revoke session A → verify session A is rejected on reads, writes, and `registerDevice` → perform fresh sign-in (session B) → verify `registerDevice` succeeds and syncs cleanly.
   - *Documented limits:* (a) An already-offline device retains previously downloaded local encrypted data until wiped. (b) Because a fresh sign-in creates a new `session_id`, session revocation provides no hardware-level block if an attacker still possesses the account's Supabase Auth credentials — rotate account login credentials/MFA alongside revoking a compromised device.

### Closing Direct Table & Alternate RPC Bypass Paths
- Enable Postgres **Row-Level Security (RLS)** on all four tables (`vaults`, `devices`, `vault_records`, `processed_mutations`).
- **Revoke** `INSERT`, `UPDATE`, `DELETE` (and direct `SELECT` on `vault_records`/`processed_mutations`/`vaults`) from the `authenticated` and `anon` roles on base tables so an ordinary client JWT **cannot** bypass RPC validation or revocation checks via direct PostgREST table calls.
- Grant `EXECUTE` only on the explicit audited RPC functions (`enroll_vault`, `register_device`, `revoke_device`, `pull_vault_snapshot`, `push_vault_mutation`, `update_key_wrap`, `rotate_vault_key`) to `authenticated` (and revoke from `PUBLIC`/`anon`).
- Any `SECURITY DEFINER` RPC MUST set `SET search_path = pg_catalog, public`, explicitly verify `auth.uid()` and `auth.jwt() ->> 'session_id'` on entry, and enforce `devices.revoked_at IS NULL` (except the two explicitly scoped bootstrap RPCs above, which still reject revoked `session_id`s and require vault ownership).

---

## 3. Core Database Tables (Logical Schema)

| Table | Key Columns | Purpose |
|---|---|---|
| `vaults` | `vault_id (PK)`, `user_id`, `vault_version (BIGINT default 0)`, `key_version (INT)`, `passphrase_wrap (JSONB)`, `recovery_wrap (JSONB)`, `created_at`, `updated_at` | Vault ownership, version counter, and wrapped Vault Key envelopes. |
| `devices` | `device_id (PK)`, `user_id`, `vault_id`, `auth_session_id (UNIQUE)`, `label`, `platform`, `created_at`, `last_seen_at`, `revoked_at` | Session-bound device registry and immediate revocation check. |
| `vault_records` | `vault_id`, `record_id`, `revision (BIGINT)`, `key_version (INT nullable)`, `deleted (BOOLEAN)`, `envelope (JSONB nullable)`, `updated_at`, `deleted_at` — `PK(vault_id, record_id)` | Encrypted record envelopes and permanent deletion markers (`deleted = true`, `envelope = null`). |
| `processed_mutations` | `vault_id`, `mutation_id`, `request_hash (TEXT)`, `record_id`, `result_status`, `record_revision (BIGINT)`, `vault_version (BIGINT)`, `created_at` — `PK(vault_id, mutation_id)` | Idempotency log bound to canonical request hash (checked *inside* the vault write lock). |

---

## 4. Operations & Error Envelope

All errors follow:
```json
{
  "error": {
    "code": "UNAUTHORIZED | DEVICE_REVOKED | FORBIDDEN | VALIDATION_ERROR | CONFLICT | MUTATION_ID_REUSE | STALE_KEY_VERSION | NOT_FOUND | INTERNAL_ERROR",
    "message": "Human-readable safe error message"
  }
}
```
All `BIGINT` counters (`vaultVersion`, `revision`, `expectedRevision`, `lastSeenVaultVersion`) are serialized as **decimal strings** (or `null` for `lastSeenVaultVersion` on clean install).

### 4.1 `pullSnapshot`
- **Input:** `{ vaultId, lastSeenVaultVersion: string | null }` (device derived server-side from `auth.uid()` + `session_id`).
- **Server execution (single consistent snapshot):**
  1. Verify active non-revoked session-bound device for `(auth.uid(), vaultId)`.
  2. Read `vaults` metadata + all `vault_records` for `vaultId` in **one single SQL statement** (e.g., CTE joining `vaults` with `jsonb_agg` of `vault_records`), guaranteeing a single consistent MVCC snapshot even under Postgres default `READ COMMITTED` isolation (no torn read between `vault_version`, key wraps, and records!).
  3. Update `devices.last_seen_at = now()`.
  4. If `lastSeenVaultVersion !== null` and `vault.vault_version::text == lastSeenVaultVersion`:
     return `{ "status": "unchanged", "vaultVersion": "<decimal>" }`.
  5. Otherwise return `{ "status": "snapshot", "vaultVersion": "<decimal>", "keyVersion": 1, "passphraseWrap": {...}, "recoveryWrap": {...}, "records": [...] }`.

### 4.2 `pushMutation`
- **Input:**
  ```json
  {
    "vaultId": "<uuidv4>",
    "mutationId": "<uuidv4>",
    "recordId": "<uuidv4>",
    "expectedRevision": "2",
    "op": "upsert",
    "envelope": { "...VaultRecordEnvelope (required when op=upsert, null when op=delete)..." }
  }
  ```
- **Server transaction (strict serialization order):**
  1. Verify active non-revoked session-bound device for `(auth.uid(), vaultId)`.
  2. **Lock `vaults` row FIRST (`SELECT ... FROM vaults WHERE vault_id = $1 FOR UPDATE`)** — serializing all writes and idempotency checks for this vault so two concurrent duplicate requests can never both miss the idempotency lookup!
  3. Compute `request_hash = sha256(canonical(recordId, expectedRevision, op, envelope))`.
  4. **Idempotency check (under vault lock):** If `(vaultId, mutationId)` exists in `processed_mutations`:
     - If `stored.request_hash != request_hash`: return `MUTATION_ID_REUSE` (`409`).
     - Else return stored `{ "status": "applied", "recordRevision": "<decimal>", "vaultVersion": "<decimal>" }`.
  5. **Envelope validation (when `op == "upsert"`):**
     - Require `envelope.vaultId == vaultId`, `envelope.recordId == recordId`, `envelope.envelopeType == "vault_record"`, `envelope.formatVersion == 1`.
     - Require `envelope.keyVersion == vaults.key_version`; if mismatched, return `STALE_KEY_VERSION` (`409`) so client pulls the latest `keyVersion` first.
  6. **Target row & tombstone rules:**
     - Fetch `vault_records` row for `(vaultId, recordId)`.
     - **Permanent tombstone rule:** If row exists and `deleted == true`:
       - If `op == "upsert"`: **ALWAYS reject** with `{ "status": "conflict", "reason": "tombstoned", "vaultVersion": ..., "currentRecord": ... }` — **even if `expectedRevision == row.revision`**. Deleted `recordId`s are permanently non-resurrectable.
       - If `op == "delete"`: return idempotent `{ "status": "applied", "recordRevision": row.revision::text, "vaultVersion": vaults.vault_version::text }` (converges cleanly without bumping version).
     - **Deleting an absent record (`op == "delete"` and row does not exist):**
       - If `expectedRevision == "0"`: return `NOT_FOUND` (`404`) (nothing to delete).
       - Otherwise return `{ "status": "conflict", "reason": "not_found", "vaultVersion": ... }`.
     - **Revision check:** Let `currentRevision = row ? row.revision : 0`. If `currentRevision::text != expectedRevision`:
       return `{ "status": "conflict", "reason": "revision_mismatch", "vaultVersion": ..., "currentRecord": ... }`.
  7. **Apply write:**
     - `nextRevision = currentRevision + 1`, `nextVaultVersion = vaults.vault_version + 1`.
     - Upsert `vault_records` (or set `deleted = true, envelope = null, deleted_at = now()`).
     - Update `vaults.vault_version = nextVaultVersion`, insert `processed_mutations`, return `{ "status": "applied", "recordRevision": nextRevision::text, "vaultVersion": nextVaultVersion::text }`.

### 4.3 `updateKeyWrap` & `rotateVaultKey` (Conditional Writes)
- **`updateKeyWrap({ vaultId, expectedVaultVersion, expectedKeyVersion, target: 'passphrase' | 'recovery', envelope })`:**
  - Locks `vaults` row, verifies `vault_version == expectedVaultVersion` and `key_version == expectedKeyVersion` (else returns `CONFLICT`), validates `envelope.vaultId` & `envelope.keyVersion`, updates wrap, bumps `vault_version`.
- **`rotateVaultKey({ vaultId, expectedVaultVersion, expectedKeyVersion, newKeyVersion, passphraseWrap, recoveryWrap, reencryptedRecords })`:**
  - Locks `vaults` row, verifies `vault_version == expectedVaultVersion`, `key_version == expectedKeyVersion`, and `newKeyVersion == expectedKeyVersion + 1` (else returns `CONFLICT` so concurrent edits are never overwritten).
  - Verifies `reencryptedRecords` covers **every** active (`deleted = false`) record in `vault_records` with matching `recordId` and `envelope.keyVersion == newKeyVersion`.
  - Atomically updates `vaults` (`key_version = newKeyVersion`, both wraps, `vault_version + 1`) and all active `vault_records` (`revision + 1`, new envelopes).

---

## 5. Client Durability, Snapshot Merging & Conflict Rules

### Critical Rule: `lastSeenVaultVersion` Advancement & Periodic Forced Full Pull
- `lastSeenVaultVersion` starts as **`null`** on a clean install (never `0`, because an empty enrolled vault is already at `vaultVersion = "0"` and still has key wraps to fetch!).
- **`lastSeenVaultVersion` MUST ONLY advance when a complete `pullSnapshot` response (`status == "snapshot"`) is atomically applied** — **NEVER** from a `pushMutation` acknowledgement!
  - *Why:* If local has snapshot `"10"`, another device writes `"11"`, and local's push returns `"12"`, setting `lastSeenVaultVersion = "12"` would cause the next pull to return `"unchanged"` and permanently hide `"11"`.
- **Periodic forced full pull:** Clients SHOULD pass `lastSeenVaultVersion: null` once per cold app start / extension browser startup (and on manual "Force Sync") so a corrupted local or server `vaultVersion` cannot hide remote edits indefinitely.
- Discard any out-of-order pull response whose `vaultVersion < lastSeenVaultVersion` (keeping local state monotonic and flagging potential server rollback).

### Durable Two-Slot Outbox & Separate Authoritative Snapshot State
To prevent `MUTATION_ID_REUSE` or lost drafts across crashes, restarts, and lost HTTP responses, clients MUST keep **authoritative server state** separate from **pending local mutations**:

1. **Authoritative Server Table (`server_records`):** Stores the latest pulled server `{ recordId, revision, deleted, envelope }` for every record. Applying a `pullSnapshot` ALWAYS updates `server_records` monotonically (even for records with pending local edits), so the client always knows the true server state. **Never regress `server_records`:** an acknowledgement (`recordRevision = R`) or conflict response (`currentRecord.revision = C`) updates `server_records` **only** if `R > existing.revision` (or `C > existing.revision`), so a retried idempotent ack (e.g., rev 4) can never overwrite a newer pulled revision (e.g., rev 5).
2. **Two-Slot Durable Outbox per `recordId`:**
   - **Slot A — Immutable `inFlightMutation` (0 or 1 per `recordId`):** Persisted atomically to IndexedDB/Room **before** the network request is sent (`{ mutationId, recordId, expectedRevision, op, envelope }`). Once marked in-flight, its `mutationId`, `expectedRevision`, `op`, and `envelope` are **strictly immutable** and MUST be retried **unchanged** across network errors and app/worker restarts until the server returns a definitive outcome (`applied`, `conflict`, `STALE_KEY_VERSION`, or terminal error).
   - **Slot B — Coalescible `pendingDraft` (0 or 1 per `recordId`):** Persists `{ baseRevision, op, envelope }` where `baseRevision` is captured when the draft is created (the `server_records` revision it was edited from, or `"pending_in_flight"` if created on top of an active `inFlightMutation`). A subsequent `pullSnapshot` MUST NEVER silently rebase `baseRevision` onto a newer remote edit.
   - **Transition on `inFlightMutation` resolution (single atomic local transaction):**
     - On `"applied"` (`recordRevision = R`): update `server_records` only if `R > existing.revision`, clear `inFlightMutation`, and if `pendingDraft` exists, promote `pendingDraft` into a new `inFlightMutation` with a **fresh `mutationId`** and `expectedRevision = R` (if `server_records` already moved to `5 > R`, pushing with `expectedRevision = R` cleanly triggers normal conflict handling instead of silently overwriting rev 5).
     - On `"conflict"`: update `server_records` only if `currentRecord.revision > existing.revision`, run conflict resolution (below) against `currentRecord`, and coalesce/preserve `pendingDraft` into the conflict copy if present.
     - On `"STALE_KEY_VERSION"`: `inFlightMutation` never committed on the server. Clear `inFlightMutation`, unwrap `VK_new` (keeping `VK_old` in memory while decrypting), decrypt the uncommitted payload (preferring `pendingDraft` if newer), re-encrypt under `VK_new` with a **fresh `mutationId`** while retaining its original `expectedRevision` precondition (or quarantine as `"unsynced_old_key"` if `VK_old` is unavailable).
3. **Required Phase 03 Exit Tests:**
   - *Lost ack + remote write + restart + pull:* Simulate mutation A committing at rev 4 (HTTP response lost) → remote device commits rev 5 → local user creates `pendingDraft` B → app/worker restarts → `pullSnapshot` installs rev 5 → retry of immutable A returns idempotent rev 4 (must NOT regress `server_records` below rev 5) → B promotes with `expectedRevision = "4"` and triggers normal conflict preservation against rev 5 without `MUTATION_ID_REUSE`.
   - *Lost ack followed by key rotation:* Simulate an old-key `inFlightMutation` whose ack was lost before another device rotated `VK`, proving the client retries the immutable request first (acknowledging if already committed, or re-encrypting under `VK_new` with a fresh `mutationId` on `STALE_KEY_VERSION`).

### Conflict Resolution Rules (Post-Decryption)
1. **Concurrent edit (`op == "upsert"` vs. remote active `currentRecord`):**
   - Decrypt local pending draft and remote `currentRecord`. Create a new local record (fresh `recordId`, `conflictOf = originalRecordId`, `conflictReason = "concurrent_edit"`) containing the local draft and enqueue it as a new insert (`expectedRevision = "0"`). Adopt `currentRecord` into `server_records` for `originalRecordId` and clear the conflicting outbox entry — all in one atomic local transaction.
2. **Local edit vs. remote permanent delete (`op == "upsert"` vs. `currentRecord.deleted == true`):**
   - Preserve the local draft as a new record (`conflictOf = originalRecordId`, `conflictReason = "edited_while_deleted"`, `expectedRevision = "0"`) and adopt the permanent deletion marker into `server_records` for `originalRecordId`.
3. **Local delete vs. remote edit (`op == "delete"` vs. remote active `currentRecord` with higher revision):**
   - Because a pending delete has no plaintext payload to duplicate, adopt the remote edited `currentRecord` into `server_records` (so the other device's newer edit is never silently destroyed), clear the pending delete outbox item, and surface a clear non-destructive notice (`"Record was updated on another device — delete again if still unwanted"`).
4. **Local delete vs. remote delete:** Converge cleanly by adopting the permanent deletion marker into `server_records` and clearing the outbox item.
5. **Atomic snapshot pull merge:** Applying a `"snapshot"` updates `lastSeenVaultVersion`, key wraps, and `server_records` inside one local transaction while **preserving** both `inFlightMutation` and `pendingDraft` slots untouched (and keeping any old-key outbox entries per `spec/vault-format.md` Section 5 if `keyVersion` advanced). The UI renders `pendingDraft ?? inFlightMutation ?? server_records` per `recordId`.

---

## 6. Implementation Path: Postgres RPC + RLS vs. Edge Function

- **Primary path (Phase 03A):** Audited **PostgreSQL RPC functions** with base-table writes revoked from `authenticated`/`anon`, RLS enabled on all tables, and `auth.uid()` + `auth.jwt() ->> 'session_id'` + `devices.revoked_at IS NULL` enforced inside every RPC.
- **Fallback:** Wrap the identical SQL RPCs behind a thin Supabase Edge Function if external rate-limiting or webhook hooks are ever needed — without changing the client `SyncTransport` contract.
