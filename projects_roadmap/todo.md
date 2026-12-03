# Active Todo & Backlog — PassVault

Updated: 2026-12-03. Keep this focused on active actions; canonical phase details live in [`phases/`](./phases/) and unresolved owner choices live in [`open-questions.md`](./open-questions.md).

## Current Gate: Ready for Phase 01 Approval
- [x] Owner authorised **Phase 00 (spec-only)** — `spec/` contracts and deterministic `test-vectors.json` completed & Codex-signed-off.
- [ ] Before **Phase 01**: Owner reviews `spec/`, closes `Q-01`, `Q-02`, and `Q-03` in [`open-questions.md`](./open-questions.md), and gives separate implementation approval.

---

## Phase 00 — Spec, Crypto & Threat Model (Spec-Only) — ✅ Complete
- [x] Write `spec/threat-model.md` (assets, attackers, visible metadata list, `ADR-007` offline-guessing trade-off, narrow rollback/revocation limits).
- [x] Write `spec/vault-format.md` (canonical encodings, AAD framing, versioned key-wrapping scheme slot, passphrase NFC + surrogate/size rules, provisional Argon2id bounds, compromise-specific key rotation, Recovery Kit, standalone export restore policy, encrypted autofill matching & mandatory Android `signingCertSha256`).
- [x] Write `spec/sync-protocol.md` (vendor-neutral contract, session-bound `devices` revocation on reads/writes, `enrollVault`/`registerDevice` bootstrap exceptions, `vaultVersion` snapshot pull, revision-checked writes + `mutationId` request hash, permanent deletion markers, two-slot durable outbox + monotonic `server_records`, Postgres RPC + RLS).
- [x] Generate & independently verify `spec/test-vectors.json` against local `libsodium.so.23` (including 10 parser-rejection cases; fixed nonces strictly test-only).

## Phase 01 — Foundations, Supply-Chain Basics & Autofill Go/No-Go Spikes
- [ ] Initialize Git + monorepo (`spec/`, `backend/`, `extension/`, `android/`), lockfiles, pinned Libsodium smoke tests, and restrictive MV3 CSP.
- [ ] Build Brave MV3 dummy-data spike (isolated content script, extension-owned approval, origin/navigation checks, SW restart resilience).
- [ ] Build Android Kotlin/Compose + `AutofillService` dummy-data spike (app closed, bound test app package/signing verification, generic locked action).
- [ ] Run **Android browser origin-reporting Go/No-Go spike** (`Q-03`: Brave Android + Chrome Android) and verify `adb reverse`.

## Phase 02 — Local Encrypted Vault & Android Hardening
- [ ] Implement Argon2id + XChaCha20-Poly1305 vault in `extension/` (IndexedDB) and `android/` (Room/SQLite), passing `spec/test-vectors.json` + physical Android Argon2id benchmark.
- [ ] Implement Android hardening (`allowBackup=false` + `dataExtractionRules`, `FLAG_SECURE`, sensitive clipboard + best-effort timeout clear).
- [ ] Build CRUD, search, generator, lock/unlock (Brave idle lock; Android Keystore + `BiometricPrompt` with passphrase fallback), save confirmation, and server-unavailable encrypted export/restore.

## Phase 03 — Local Supabase Sync & Two-Device Loop (03A / 03B / 03C)
- [ ] **03A:** Local Supabase CLI (Auth + Postgres + RLS + RPC/Edge Function + `devices` revocation + `vaultVersion` snapshot pull + permanent deletion markers) + Brave ↔ Brave two-profile sync + RLS denial tests.
- [ ] **03B:** Android joins two-way sync over `adb reverse` + conflict preservation — **v1 Milestone** (dummy credentials only).
- [ ] **03C:** Offline Recovery Kit unwrap drill + lost-device JWT revocation + full sync edge-case exit suite.

## Phase 04 — Cloud Test Deployment (Supabase Free)
- [ ] Deploy Phase 03 Supabase stack to Supabase Free, verify anywhere-sync + sleeping/offline fallback, write `projects_roadmap/recovery-runbook.md`, and run `pg_dump` + isolated restore drill.

## Phase 05 — Autofill Hardening, Human Crypto Review & Personal Readiness
- [ ] Harden Brave (multi-step, SPA, password-change) and Android (Digital Asset Links); implement owner-chosen import / optional TOTP (`Q-07`).
- [ ] Complete named human/third-party crypto review (`Q-05a`) and pass Personal Real-Vault Readiness Gate before storing real personal passwords.

## Phase 06 — Security Audit & Sharing Readiness
- [ ] Clear Pre-Sharing Security Gate (`Q-05b`, `Q-06`, signed Android release, vulnerability policy); evaluate optional post-v1 expansion (`Q-08`).
