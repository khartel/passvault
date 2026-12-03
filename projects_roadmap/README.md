# Project Roadmap — PassVault

This folder is the living source of truth for PassVault's architecture, cryptography & sync contracts, decisions, verification status, and phased build plan.

**Single-source-of-truth rule (to prevent drift):**
- [`decisions.md`](./decisions.md) owns accepted/proposed decisions (ADRs).
- [`open-questions.md`](./open-questions.md) owns unresolved choices and their phase deadlines.
- [`phases/`](./phases/) owns phase scope, deliverables, and exit criteria.
- [`verification-checklist.md`](./verification-checklist.md) owns automated & real-device evidence.
- [`todo.md`](./todo.md) owns current active actions; [`completed.md`](./completed.md) owns dated history.
- This `README.md` owns navigation and coarse phase status — link to details instead of duplicating them.

## Documentation Map

| File | Purpose |
|---|---|
| [`instructions.md`](./instructions.md) | Standing working rules — mandatory process, security/engineering standards, verification bar, commenting, and git discipline |
| [`architecture.md`](./architecture.md) | Proposed target architecture (offline-first encrypted vaults, zero-knowledge crypto, simplified snapshot sync, Brave MV3 + Kotlin/Compose Android) |
| [`decisions.md`](./decisions.md) | Architecture Decision Records (`ADR-001`–`ADR-007`) |
| [`open-questions.md`](./open-questions.md) | Centralized tracker for unresolved owner decisions (`Q-01`–`Q-08`) |
| [`verification-checklist.md`](./verification-checklist.md) | Automated + real Brave & physical Android verification gates |
| [`phases/`](./phases/) | One file per development phase (Phases 00–06) |
| [`todo.md`](./todo.md) | Active backlog |
| [`completed.md`](./completed.md) | Chronological log of finished work, reviews, and verification notes |

## Phase Status — Coarse Summary

| Phase | File | Status | Focus |
|---|---|---|---|
| 00 — Spec, Crypto & Threat Model | [phase-00-spec-and-threat-model.md](./phases/phase-00-spec-and-threat-model.md) | ✅ Complete (Codex signed off) | `spec/threat-model.md`, `vault-format.md`, `sync-protocol.md`, `test-vectors.json` verified against `libsodium.so.23` |
| 01 — Foundations & Autofill Spikes | [phase-01-foundations-and-autofill-spikes.md](./phases/phase-01-foundations-and-autofill-spikes.md) | ⬜ Not started | Repo/supply-chain setup, Brave MV3 spike, Android `AutofillService` + mobile browser Go/No-Go spike |
| 02 — Local Encrypted Vault | [phase-02-local-encrypted-vault.md](./phases/phase-02-local-encrypted-vault.md) | ⬜ Not started | Local encrypted IndexedDB + Room/SQLite, Argon2id/XChaCha20-Poly1305, Android hardening, standalone export |
| 03 — Sync & Two-Device Loop (03A/03B/03C) | [phase-03-sync-backend-and-two-device-loop.md](./phases/phase-03-sync-backend-and-two-device-loop.md) | ⬜ Not started | Local Supabase CLI sync (03A Brave ↔ API, 03B Android two-way, 03C Recovery Kit & revocation) — **v1 Milestone** |
| 04 — Cloud Test Deployment | [phase-04-cloud-test-deployment.md](./phases/phase-04-cloud-test-deployment.md) | ⬜ Not started | Deploy to Supabase Free, verify anywhere-sync + offline fallback, Postgres backup/restore drill |
| 05 — Autofill Hardening & Personal Readiness | [phase-05-autofill-hardening-and-daily-driver.md](./phases/phase-05-autofill-hardening-and-daily-driver.md) | ⬜ Not started | Multi-step/SPA forms, Digital Asset Links, import, named human crypto review — **Real-Password Gate** |
| 06 — Security Audit & Sharing Readiness | [phase-06-security-audit-and-sharing-readiness.md](./phases/phase-06-security-audit-and-sharing-readiness.md) | ⬜ Not started | Full independent audit, signed Android release, always-on DB backups, optional iOS/Firefox expansion |

## Target v1 Milestone

> **Save a dummy login in Brave → syncs automatically over `localhost`/USB (`adb reverse`) → fills on your physical Android phone via Android's native system autofill picker while the PassVault app is closed.** *(Mobile browser scope confirmed by the Phase 01 Go/No-Go spike.)*

## How to Pick Up a Session

1. Read [`../AGENTS.md`](../AGENTS.md) and [`instructions.md`](./instructions.md) (authorisation boundary, rules, verification bar, git discipline).
2. Read [`todo.md`](./todo.md) and [`open-questions.md`](./open-questions.md) to see active work and pending owner choices.
3. Read the relevant phase file in [`phases/`](./phases/), related ADRs in [`decisions.md`](./decisions.md), and [`verification-checklist.md`](./verification-checklist.md).
4. Always verify claims against the actual source files before editing.
