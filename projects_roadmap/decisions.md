# Architecture Decision Records

Every non-obvious product, security, or technical choice for PassVault is recorded here so future sessions (human or AI) understand *why* it was made and don't silently contradict it.

---

## ADR-001: v1 Target Scope — Personal Daily Driver on Brave + Android First

**Date:** 2026-12-03
**Status:** Accepted
**Decision:** Target **Brave (desktop browser extension)** and **Android (mobile app + OS autofill)** for v1, built for personal use first with a clean data model for separate personal vaults if shared with others later. Defer iOS, Firefox/Safari, shared vaults, and passkeys until after v1 daily use.
**Why:** Brave and Android are the owner's actual daily devices. Shipping one desktop browser + one mobile OS proves the hardest boundaries (autofill + cross-device sync + recovery) without multiplying platform maintenance before the core loop works.
**Consequence:** Backend schema still scopes everything by `userId` and `vaultId` from day one so inviting other users later doesn't require a rewrite, but there are no shared vaults, billing, or multi-browser builds in v1.

---

## ADR-002: Native Kotlin + Jetpack Compose for Android (Over Flutter / React Native)

**Date:** 2026-12-03
**Status:** Proposed (recommended by Antigravity + Codex + Claude; confirm before Phase 01)
**Decision:** Build the Android client in native **Kotlin + Jetpack Compose** (with Room/SQLite, Android Keystore + `BiometricPrompt`, and a pinned Libsodium binding) rather than Flutter or React Native.
**Why:** Android launches `AutofillService` in the background even when the app UI is completely closed. That service must open the local encrypted database, verify app/domain identity, and trigger biometric unlock in Kotlin regardless of UI framework. Using Flutter would require maintaining both Dart UI and a Kotlin autofill/crypto/storage layer connected by platform channels — harder to debug and review, especially with AI-assisted development.
**Consequence:** If iOS is added later, it will be a separate native Swift/SwiftUI app (which also needs a native `ASCredentialProviderViewController` extension regardless). Cross-platform compatibility is guaranteed via `spec/` and golden crypto test vectors rather than a shared UI codebase.

---

## ADR-003: TypeScript for Brave Extension (Manifest V3) and Sync Layer

**Date:** 2026-12-03
**Status:** Accepted
**Decision:** Use **TypeScript** for the Brave Manifest V3 browser extension (`extension/`) and any TypeScript sync/test tooling (`backend/`), backed by PostgreSQL.
**Why:** Confirmed by the user. TypeScript is native to browser extensions and pairs cleanly with Supabase/Postgres client & Edge tooling.
**Consequence:** Crypto and vault wire formats must be explicitly specified in `spec/` with language-neutral golden test vectors so Kotlin (`android/`) and TypeScript (`extension/`) stay 100% interoperable.

---

## ADR-004: Zero-Knowledge Crypto — Managed Auth, Argon2id + Libsodium XChaCha20-Poly1305

**Date:** 2026-12-03
**Status:** Proposed (recommended by Antigravity + Codex + Claude; finalized in Phase 00)
**Decision:**
- Separate server sign-in (managed auth) from vault unlock (master passphrase never leaves the client).
- Random 256-bit Vault Key wrapped with an **Argon2id**-derived key (provisional parameters + safe bounds, benchmarked on physical Android in Phase 02).
- Reserve a **versioned key-wrapping scheme slot** in `spec/vault-format.md` so a future v2 could add a device-held Secret Key without a wire-format rewrite (`ADR-007`).
- Record encryption via **Libsodium XChaCha20-Poly1305** with a fresh random 192-bit nonce per write and Associated Data binding `(envelopeType, vaultId, recordId, formatVersion, keyVersion)` — keeping specific item subtype (`kind`: `login` vs. `note`) encrypted inside the payload.
- Design an offline **Recovery Kit** (high-entropy recovery key independently wrapping a second copy of the Vault Key) and a **standalone server-unavailable encrypted export** before using real credentials.
**Why:** Ensures a database breach exposes only ciphertext, avoids nonce-reuse pitfalls, prevents cross-record/cross-vault ciphertext swapping, and prevents permanent lockout on either forgotten passphrase or server outage.
**Consequence:** Server cannot search, index, or recover plaintext passwords. Search and domain matching happen locally in memory after unlock.

---

## ADR-005: Skip Telegram; Use One Supabase Runtime (Local CLI → Free Cloud) & Simplified Snapshot Sync

**Date:** 2026-12-03
**Status:** Proposed (recommended by Antigravity + Codex + Claude; confirm before Phase 01)
**Decision:**
1. **Do not use Telegram** as a sync backend (no atomic transactions/revision checks; extractable bot tokens).
2. **One Supabase runtime from local to cloud:** Use **Supabase Auth + PostgreSQL + RLS + Postgres RPC** (falling back to a thin Supabase Edge Function only if RPC cannot express the sync transaction cleanly). Run locally via the **Supabase CLI** (`localhost` + `adb reverse` at `\$0`), then deploy the exact same schema/functions to **Supabase Free** for remote testing (`\$0`). Avoid hand-rolling custom auth.
3. **Keep the abstract sync contract in `spec/sync-protocol.md`** so PassVault can move off Supabase later without rewriting clients.
4. **Simplified sync model:** Full-vault snapshot pulls gated by a single `vaultVersion` counter (`unchanged` when equal), per-record `expectedRevision` checks + `mutationId` idempotency, durable local outbox, **permanent deletion markers** (no expiry, no cursors/feed), conflict copies on edit collisions, and server-side `devices`-table revocation enforced on both reads and writes.
**Why:** Eliminates the Fastify-vs-Supabase runtime contradiction, removes custom auth attack surface, and strips out an entire class of cursor/tombstone-expiry bugs that a personal vault of a few hundred records does not need.
**Consequence:** Supabase Free pauses after 7 days of inactivity, reinforcing our offline-first local cache. RLS + Postgres RPC become the primary server isolation boundary, so cross-account denial and revoked-device tests are mandatory Phase 03 exit gates. *(If the owner later prefers Fastify + Prisma for learning/control, supersede this ADR, name a Node host, and still verify managed-auth tokens rather than rolling custom auth.)*

---

## ADR-006: Autofill UX — Automatic Detection, User-Approved Fill

**Date:** 2026-12-03
**Status:** Proposed (recommended by Antigravity + Codex + Claude; confirm before Phase 01)
**Decision:** Automatically detect login forms and present matching credentials, but require explicit extension-owned / OS-picker user approval before injecting a password into a page/app or saving/updating a credential. Match exact HTTPS origins in Brave and verified app/domain identities on Android. When locked, return only a generic unlock action without revealing matching accounts.
**Why:** Silent autofill is vulnerable to hidden fields, clickjacking, and lookalike/phishing frames; leaking account names while locked exposes which sites a user has accounts on.
**Consequence:** Preserves fast one-click/one-tap fill while keeping the trust boundary strict.

---

## ADR-007: Defer Device-Held Secret Key (1Password-Style) for v1, Reserve Versioned Slot

**Date:** 2026-12-03
**Status:** Proposed (confirm in Phase 00)
**Decision:** Do not require a separate device-held Secret Key in v1, **but** reserve a versioned key-wrapping scheme field in `spec/vault-format.md` during Phase 00 so a v2 upgrade can introduce one without breaking existing vaults.
**Why:** A device-held Secret Key materially improves resistance to offline Argon2id guessing if the server leaks, but adds onboarding, device-enrollment, and recovery UX complexity for a personal v1 build. Reserving the versioned slot now is nearly free and lets the Phase 05 human crypto reviewer advise whether v1's threat model needs it before real passwords.
**Consequence:** v1 relies on a strong master passphrase + Argon2id to resist offline guessing if the database is breached; this trade-off is documented explicitly in `spec/threat-model.md`.
