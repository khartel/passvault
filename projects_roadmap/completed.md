# Completed Work Log — PassVault

Chronological log of finished work, planning milestones, bugs caught during testing, exact verification run, and remaining caveats.

---

## 2026-12-03 — Pre-Coding Architecture Discussion, Multi-Agent Review & Roadmap Simplification

**What changed:**
- Held pre-coding product and architecture discussion with the owner, local Codex (`passvault` project, session `01a23af8-3fec-7580-ba33-7301bd81d400`), and Claude.
- Audited sibling project roadmaps (`telebackup`, `rent_webapp`, `business_webapp`, `hotel_project`) to match established documentation structure, working rules, and phase discipline.
- Created root AI entry points (`AGENTS.md`, `CLAUDE.md`) and full `projects_roadmap/` scaffold (`README.md`, `instructions.md`, `architecture.md`, `decisions.md`, `open-questions.md`, `verification-checklist.md`, `todo.md`, `completed.md`, and `phases/phase-00` through `phase-06`).
- **Second pass (incorporating Claude + Codex consensus tweaks):**
  - Simplified sync to **full-vault snapshot pulls gated by `vaultVersion`** (`unchanged` when equal) + per-record `expectedRevision`/`mutationId` writes + **permanent deletion markers** (eliminating cursors, change feeds, and expired-cursor recovery).
  - Resolved the hosting/auth contradiction by unifying on **one Supabase runtime** (Supabase CLI locally → Supabase Free in cloud; managed Supabase Auth + RLS + Postgres RPC / thin Edge Function + `devices`-table revocation on reads and writes, with abstract contract in `spec/`).
  - Moved the **Android browser origin-reporting spike (`Q-03`)** into **Phase 01** as an explicit Go/No-Go gate with pre-defined fallbacks.
  - Split **Phase 03** into three verifiable checkpoints (`03A` Brave ↔ Brave, `03B` Android joins / v1 Milestone, `03C` Recovery Kit & revocation).
  - Added **supply-chain basics** to Phase 01, **Android hardening** (`allowBackup=false` + `dataExtractionRules`, `FLAG_SECURE`, sensitive clipboard) to Phase 02, **encrypted autofill matching contract** & **versioned Secret Key slot (`ADR-007`)** to Phase 00, and a **scoped, named human/third-party crypto review (`Q-05a`)** to the Phase 05 Personal Real-Vault Readiness Gate.
  - Enforced single-source-of-truth ownership across `projects_roadmap/` files to prevent drift.

**Key decisions documented (ADRs):**
- `ADR-001` (Accepted): v1 scope locked to personal daily driver on **Brave + Android** first, with multi-user-ready vault isolation.
- `ADR-002` (Proposed): Native **Kotlin + Jetpack Compose** for Android over Flutter due to background `AutofillService` + Keystore architecture.
- `ADR-003` (Accepted): **TypeScript** for Brave Manifest V3 extension and sync/test tooling.
- `ADR-004` (Proposed): Zero-knowledge crypto using managed auth + Argon2id + Libsodium XChaCha20-Poly1305 + offline Recovery Kit + standalone encrypted export.
- `ADR-005` (Proposed): Skip Telegram; use one Supabase runtime (Local CLI → Supabase Free) + simplified `vaultVersion` snapshot sync with permanent deletion markers.
- `ADR-006` (Proposed): Automatic form detection with user-approved fill, strict origin/app identity verification, and generic locked-state unlock action.
- `ADR-007` (Proposed): Defer device-held Secret Key for v1, reserve a versioned key-wrapping scheme slot in Phase 00.

**Verification:**
- Documentation-only turn; no `spec/` files created and no application code written.
- **Git:** Initialized repository (`main`), added `.gitignore`, and pushed initial pre-coding roadmap to `https://github.com/khartel/passvault.git` per explicit user instruction.
- **Codex Review (Round 1, 2 & 3):** Returned **`SIGN OFF — the PassVault roadmap is ready for owner review before Phase 00`** with no blocking issues (2 minor ref typos caught in Round 3 fixed immediately).
- **Claude Review:** Independent read-only review + follow-up tweaks incorporated in full.

**Remaining caveats / next step:**
- Roadmap is updated and Codex-signed-off; awaiting owner review and explicit authorisation before starting **Phase 00 (spec-only)**.
