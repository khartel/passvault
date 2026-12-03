# Phase 05 — Autofill Hardening, Human Crypto Review & Personal Real-Vault Readiness

## Objective
Harden login detection and autofill for real-world websites and Android apps, complete a **scoped human/third-party crypto review**, and pass the **Personal Real-Vault Readiness Gate** before storing any real personal passwords in PassVault.

## Why this phase exists
Phases 01–04 use dummy credentials only and intentionally target ordinary top-level forms. Before trusting PassVault with real personal accounts, we need real-world form reliability, Android Digital Asset Links, and an independent human pair of eyes on the cryptography and recovery code (not just AI reviews).

## Dependencies
- Phase 04 cloud sync and Postgres restore drill verified.
- Owner names the Phase 05 human/third-party crypto reviewer (`Q-05a`) and chooses import / optional TOTP scope (`Q-07`, owner-dependent).

## Deliverables
- **Brave autofill hardening:**
  - Support multi-step login flows (email → next → password), dynamically rendered SPA forms, and password-change pages.
  - Handle navigation/origin changes between credential selection and fill safely.
  - Predictable manual fallback (quick search + copy with best-effort auto-clear clipboard) whenever automatic form detection misses.
- **Android autofill hardening:**
  - Verify Android Digital Asset Links (app-to-domain associations) before offering web credentials inside native app login forms.
  - Test against the owner's actual top 10–15 daily websites and Android apps.
- **Daily-driver migration & polish (owner-dependent per `Q-07`):**
  - Import credentials from the owner's chosen existing password manager format (e.g., Chrome CSV / Bitwarden JSON).
  - Sync status indicator ("Last synced X min ago" / "Offline") and conflict resolution UI.
  - Optional: TOTP / 2FA code storage & generation (`Q-07`).
- **Scoped human/third-party crypto review (`Q-05a`):**
  - Named reviewer (e.g., knowledgeable friend or 1 hour of paid applied-crypto review) reviews both `spec/` and actual code for 4 concrete areas: **key wrapping**, **Argon2id KDF parameters/bounds**, **Recovery Kit unwrap**, and **standalone encrypted export** (including whether `ADR-007`'s deferred Secret Key should be enabled).
  - Resolve all consequential findings before importing real credentials.
- **Personal Real-Vault Readiness Gate:**
  - End-to-end acceptance on the owner's real Brave + Android devices confirming all Section 2 & Section 3 items in [`../verification-checklist.md`](../verification-checklist.md) pass.

## Risks
- Loosening domain-matching rules too aggressively to fix edge cases, accidentally introducing phishing/subdomain fill risks — keep strict origin matching as default and require explicit user confirmation for equivalences.
- Treating the crypto review as an unnamed "someday" checkbox — keep `Q-05a` explicit as a hard gate before real personal passwords.

## Expected outcome
PassVault has cleared a human crypto review, real-device hardening, and recovery drills, and is responsibly ready to serve as your personal daily-driver password manager.
