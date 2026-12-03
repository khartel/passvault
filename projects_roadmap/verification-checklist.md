# Verification Checklist — Automated, Brave & Physical Android Evidence

Updated: 2026-12-03.

> **Rule:** Passing TypeScript typechecks, Vitest, or Gradle unit tests proves static/unit correctness — it does **not** prove Brave Manifest V3 service-worker restarts, physical Android `AutofillService` with the app closed, `BiometricPrompt` + Keystore, or cross-device sync work on real hardware. Keep *code complete* strictly separate from *device verified*.

---

## 1. Automated Verification Baseline (Last Recorded)

| Suite | Command | Last Recorded Result | Date |
|---|---|---|---|
| Cross-platform crypto vectors (`spec/test-vectors.json`) | Independent `libsodium.so.23` (1.0.18) verification | Both Argon2id vectors (incl. NFC/NFD), all 4 AEAD decrypts, all 4 AAD tamper rejections, Recovery Kit Base32, & 10 parser-rejection fixtures verified | 2026-12-03 |
| Local Supabase RLS & sync tests (`backend/`) | *TBD in Phase 03A* | Not yet created | — |
| Brave extension (`extension/`) | *TBD in Phase 01* | Not yet created | — |
| Android app (`android/`) | *TBD in Phase 01* | Not yet created | — |

*(Re-run and update dates whenever code changes.)*

---

## 2. Phase 01–04 Dummy-Data Milestone Verification (Real Hardware & Browser)

> **Real-password gate:** Phases 01–04 use **dummy credentials only**. Real personal passwords are only permitted after passing Section 3 below (Phase 04 Postgres restore drill + Phase 05 named human crypto review + personal security acceptance check).

### Phase 01 — Supply Chain, Brave MV3 & Android Go/No-Go Spikes
- [ ] Dependency lockfiles committed; pinned Libsodium artifacts smoke-tested in unpacked Brave and physical Android; restrictive MV3 CSP verified.
- [ ] **Brave MV3:** Unpacked extension loads with 0 console/manifest errors; detects visible login form; requires extension-owned approval tied to `(tabId, frameId, document/origin)`; rejects mismatched origin, lookalike domain, ambiguous frame, and navigation change between approval and fill; survives service-worker termination & session unlock expiry with zero unlock material accessible to content scripts.
- [ ] **Android bound test app:** Debug APK installs and registers PassVault as system Autofill provider; with PassVault completely closed, fills dummy credential in explicitly bound test app after verifying package + signing identity; locked state shows generic unlock action only; rejects mismatched packages and unverified web-to-native matches.
- [ ] **Android browser Go/No-Go spike (`Q-03`):** Tested Brave Android and Chrome Android (third-party autofill enabled) on physical hardware with PassVault closed; recorded exact scheme/domain reporting behavior and locked the v1 mobile browser scope/fallback.
- [ ] USB `adb reverse` cleanly tunnels local test endpoint to physical Android phone.

### Phase 02 — Local Encrypted Vault & Android Hardening
- [ ] Both `extension/` and `android/` pass 100% of `spec/test-vectors.json` (including tamper/wrong-AAD rejection); Argon2id benchmarked on physical Android phone.
- [ ] **Android hardening:** Vault DB, tokens, and unlock state excluded from both cloud backup and device-to-device transfer (`allowBackup=false` + `dataExtractionRules` tested); `FLAG_SECURE` verified on sensitive screens; copied passwords marked sensitive with best-effort timeout clear.
- [ ] **Android biometrics & offline:** `BiometricPrompt` unlocks vault cleanly; cancelling biometrics or invalidating Keystore keys falls back cleanly to master passphrase; offline fill works in Airplane Mode.
- [ ] **Brave vault:** Idle auto-lock clears in-memory vault key; explicit confirmation required before saving/updating a credential.
- [ ] **Server-unavailable encrypted export drill:** With no sync server running, export encrypted vault on one client and restore into a clean client with byte-perfect credential recovery.

### Phase 03–04 — Simplified Snapshot Sync, Recovery & Cloud Test
- [ ] **03A (Brave ↔ Brave):** Save dummy login in Brave Profile A → syncs via local Supabase CLI → appears and fills in Brave Profile B; cross-account RLS denial verified on wrapped-key reads, snapshot pulls, and record writes.
- [ ] **03B (v1 Milestone — Brave ↔ Android):** Save dummy login in Brave → auto-syncs over `localhost`/`adb reverse` → fills on physical Android phone via system picker with app closed (bound test app + supported mobile browser per Phase 01 Go/No-Go), plus reverse direction.
- [ ] **03C (Recovery & Revocation):** Clean-device Recovery Kit drill unwraps server's recovery-wrapped Vault Key copy without master passphrase; revoked device rejected immediately on both reads and writes even with an unexpired Supabase JWT.
- [ ] **Sync edge-case suite:** `lastSeenVaultVersion` returns `unchanged` when equal; lost-response retry (`mutationId`); concurrent edit conflict preserves both versions; permanent deletion marker prevents resurrection on long-offline device; snapshot pull preserves pending local outbox edits.
- [ ] **Phase 04 cloud + restore drill:** Anywhere-sync over HTTPS on Supabase Free works (with graceful offline fallback when free tier sleeps) and a real `pg_dump` + isolated scratch restore passes.

---

## 3. Personal Real-Vault Readiness Gate (Phase 05 — Before Storing Real Personal Passwords)

- [ ] All Section 2 dummy-data checks (including Phase 04 Postgres restore drill) passed on real Brave + physical Android.
- [ ] Brave multi-step/SPA/password-change flows and Android Digital Asset Links verified on the owner's actual daily sites/apps.
- [ ] **Named human/third-party crypto review (`Q-05a`)** completed on key wrapping, Argon2id KDF bounds, Recovery Kit unwrap, and standalone encrypted export, with all consequential findings resolved.
- [ ] Personal security acceptance check completed on the owner's devices (Recovery Kit stored offline, server-unavailable export restore verified, revocation verified).

---

## 4. Pre-Sharing Security Gate (Phase 06 — Do Not Invite Other Users Until Every Box Is Checked)

- [ ] Section 3 Personal Real-Vault Readiness Gate complete and stable in daily use.
- [ ] Full independent security review (`Q-05b`) covering key handling, RLS/account isolation, autofill origin/app authorization, and release supply chain.
- [ ] Android release APK signed with private gitignored keystore (`android/key.properties`), using final non-`com.example.*` `applicationId` (`Q-02`).
- [ ] Always-on Postgres hosting with automated encrypted backups configured and isolated restore drill verified (`Q-06`).
- [ ] Zero secrets/passphrases/plaintext credentials verified absent from logs, crash reports, and build artifacts.
- [ ] Documented vulnerability reporting process and incident/key-rotation runbook in place.
