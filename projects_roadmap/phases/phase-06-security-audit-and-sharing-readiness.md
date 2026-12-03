# Phase 06 — Security Audit, Sharing Readiness & Optional Expansion

## Objective
Complete the full independent security, operational, and release-engineering bar required before inviting other people to use PassVault for their own separate personal vaults, with optional post-v1 platform expansion tracked separately.

## Why this phase exists
Running a password manager for yourself carries personal risk; inviting friends or other users makes you responsible for their account isolation, uptime, updates, backups, and data recovery. This phase ensures PassVault clears a real Pre-Sharing Security Gate first.

## Dependencies
- Phase 05 Personal Real-Vault Readiness Gate passed and stable in personal daily use.
- Owner decisions on `Q-05b` (full independent security review) and `Q-06` (always-on production Postgres hosting & automated backups). *(Optional platform expansion in `Q-08` does **not** block Phase 06 sharing readiness.)*

## Deliverables
- **Pre-Sharing Security Gate** (every item in [`../verification-checklist.md`](../verification-checklist.md) Section 4):
  - Full independent security review covering key handling, RLS/account isolation, autofill origin/app authorization, and release supply chain.
  - Signed Android release APK workflow using gitignored `android/key.properties` and private keystore.
  - Always-on Postgres hosting with automated encrypted backups and verified restore drill (`Q-06`).
  - Clear privacy/security documentation (honest disclosure of metadata visibility and threat model limits) plus a vulnerability reporting channel.
- **Optional post-v1 expansion (separate sub-phases when prioritized — not blockers):**
  - iOS native Swift/SwiftUI app + `ASCredentialProviderViewController` reusing `spec/` and Supabase backend (`Q-08`).
  - Firefox / Edge extension packaging.
  - Push notifications as empty sync-fetch signals.
  - Passkeys / WebAuthn or shared vaults (explicitly deferred until core password vault is mature).

## Risks
- Sharing early before recovery drills, automated backups, and independent security review are complete — treat the Pre-Sharing Security Gate as a hard blocker.

## Expected outcome
PassVault is audited, backed up, cleanly signed, and responsibly ready to onboard other users into their own isolated personal vaults — with a clear, non-blocking path to iOS and additional browsers.
