# Phase 03 — Local Supabase Sync & Two-Device Loop (03A / 03B / 03C — v1 Milestone)

## Objective
Stand up the local **Supabase CLI** sync stack (Supabase Auth + Postgres + RLS + Postgres RPC / thin Edge Function), wire simplified snapshot sync into Brave and Android in three incremental checkpoints, implement the offline Recovery Kit and device revocation, and prove the **v1 Milestone** on real hardware over `localhost` + `adb reverse`.

## Why this phase exists
Splitting sync into three verifiable checkpoints (`03A`, `03B`, `03C`) delivers a working end-to-end sync slice early instead of waiting until everything is built at once, while validating the exact Supabase runtime that Phase 04 deploys to the cloud.

## Dependencies
- Phase 00 (`spec/sync-protocol.md`).
- Phase 02 (both clients reading/writing encrypted local vaults, hardened, and passing golden crypto vectors).

## Deliverables

### Checkpoint 03A — Local Supabase Backend & Brave ↔ Brave Sync Slice
- Local **Supabase CLI** project (`backend/`) with Postgres migrations, **Supabase Auth** (no hand-rolled password hashing/sessions), strict **Row-Level Security (RLS)** scoped by `userId` and `vaultId`, and `devices`-table revocation enforced on **both reads and writes** even when a revoked device holds an unexpired JWT.
- Transactional write path (Postgres RPC behind RLS, or thin Edge Function if RPC cannot express it cleanly) enforcing `expectedRevision`, `mutationId` idempotency, **permanent deletion markers**, and vault-level `vaultVersion` increment.
- Snapshot pull endpoint accepting `lastSeenVaultVersion` and returning `unchanged` when equal or the full encrypted snapshot + permanent deletion markers when changed.
- Key-enrollment storage holding only the passphrase-wrapped Vault Key, versioned KDF parameters, and **a second copy of the Vault Key wrapped by the offline Recovery Key**.
- Brave extension sync engine (atomic local record + outbox writes; atomic snapshot + `vaultVersion` updates preserving pending local edits).
- **03A Exit Check:** Save a dummy login in Brave Test Profile A → syncs through local Supabase → appears and fills in Brave Test Profile B. Automated cross-account denial tests pass on wrapped-key reads, snapshot pulls, and record writes.

### Checkpoint 03B — Android Joins Two-Way Sync (v1 Milestone)
- Android Room + sync engine wired to the same local Supabase endpoint over USB `adb reverse` (atomic local outbox + snapshot pull preserving pending edits).
- Conflict handling on both clients: `expectedRevision` mismatch preserves both versions (conflict copy) for post-decryption user resolution; explicit edit-vs-delete semantics.
- **03B Exit Check (v1 Milestone — dummy credentials only):** Save a dummy login in Brave → auto-syncs over `localhost`/`adb reverse` → fills on physical Android phone via Android's native credential picker with the PassVault app closed (in the bound test app and supported mobile browser per the Phase 01 Go/No-Go result), plus reverse direction, offline edits, conflicts, and permanent deletes.

### Checkpoint 03C — Clean-Device Enrollment, Recovery Kit & Device Revocation
- Offline **Recovery Kit** generation (high-entropy Recovery Key independently unwrapping the server's recovery-wrapped Vault Key copy) + tested clean-device recovery without entering the master passphrase.
- Lost-device revocation flow verified on the sync API (revoked device rejected immediately on reads and writes even with an unexpired Supabase JWT; documented that revocation cuts off future sync while an offline device may retain previously downloaded local data).
- **Phase 03 Automated Exit Suite:** Lost-response retry (`mutationId`), concurrent edits / conflict preservation, offline deletions (no resurrection), cross-account RLS denial, and revoked-device JWT rejection.

## Risks
- RLS policy mistakes silently allowing cross-account reads or writes — write dedicated automated multi-user RLS denial tests in 03A before moving to 03B.
- Supabase JWTs stay valid until expiry after sign-out/revocation — enforce `devices`-table active check inside every read/write RPC/RLS policy.

## Expected outcome
The full two-device zero-knowledge sync, conflict handling, recovery kit, and revocation loop works end-to-end on real Brave + physical Android hardware at `\$0` hosting cost using the exact Supabase stack that deploys in Phase 04. Keep your existing password manager as primary until Phase 05 passes.
