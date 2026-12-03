# Working Rules for This Project — Read This First

Living rulebook for PassVault. Applies to every session, human or AI, before changing a single line of code.

> **If you are an AI assistant picking up this project:** read this file, [`README.md`](./README.md), [`architecture.md`](./architecture.md), [`todo.md`](./todo.md), [`open-questions.md`](./open-questions.md), [`verification-checklist.md`](./verification-checklist.md), and the latest entries in [`completed.md`](./completed.md) before doing anything else. Documentation is context, not proof — verify current behavior against the actual source files once code exists.

---

## 1. Purpose & Right-Sized Scale

PassVault is a **zero-knowledge password manager** built primarily for the owner's daily personal use across **Brave (desktop browser extension)** and **Android (native app + OS autofill)**, with a clean path to invite others into **separate personal vaults** later.

Design for **real daily-driver security and reliability** (client-side encryption, offline-first local storage, strict autofill domain/app checks, conflict-safe sync, tested recovery) — **not** enterprise bloat. Do not introduce Kubernetes, microservices, Redis, or complex real-time brokers unless real usage proves the thin TypeScript API + Postgres setup has outgrown its limits.

---

## 2. Mandatory Process Before Touching Code

1. Check the **Current Authorisation Boundary** in [`../AGENTS.md`](../AGENTS.md). Do not jump ahead into later phases without explicit user approval.
2. Read the relevant phase file in [`phases/`](./phases/) and related ADRs in [`decisions.md`](./decisions.md). Don't silently contradict an ADR — if you believe a past decision should change, say so and propose a new ADR.
3. Read affected source files **in full** before editing them — never act on assumptions or partial guesses.
4. Be **at least 95% confident** you understand the existing code, blast radius, crypto compatibility, and migration impact before writing code.
5. If something is genuinely ambiguous — especially around **cryptography, key wrapping, autofill origin/app trust boundaries, recovery flows, auth, or hosting/paid services** — **ask rather than assume**. Check [`open-questions.md`](./open-questions.md) first so you don't re-ask settled or explicitly deferred questions.

---

## 3. Security & Production-First Engineering Standards

Every feature lands with these guarantees from its first iteration (not deferred to a later polish pass):

- **Zero-knowledge boundary:** The server must never receive the master passphrase, raw vault key, or plaintext credentials (usernames, passwords, URLs, titles, notes). All encryption/decryption happens exclusively on the client.
- **Use maintained cryptography only:** Never invent custom crypto primitives or protocols. Use Argon2id for key derivation and Libsodium XChaCha20-Poly1305 with fresh random nonces and authenticated associated data (AAD). Keep cross-platform golden test vectors passing between TypeScript and Kotlin.
- **Automatic detection, user-approved fill:** Detect login forms automatically, but never silently inject passwords into a page or app without explicit user approval. Match exact HTTPS origins in Brave and verified app/domain identities on Android; decline ambiguous targets.
- **Server-side auth & vault scoping:** Every sync API query scopes strictly by authenticated `userId` and `vaultId` — never trust client-supplied user IDs. Validate all inputs at the API boundary (Zod) with consistent `{ error: { code, message } }` responses.
- **Schema changes via migrations:** Never hand-edit Postgres tables. Review migrations carefully and preserve backward compatibility with encrypted client records.
- **Safe error handling & structured logging:** No silent empty `catch` blocks on user-visible paths. Never log passphrases, keys, tokens, cookies, or decrypted vault fields.
- **Simplicity over premature abstraction:** Prefer the clearest, smallest clean design; avoid unnecessary layers or bridges.

---

## 4. Secrets & Credentials Discipline

- **Nothing secret ever enters source files, extension bundles, APKs, screenshots, logs, chat, or Git.**
- Server secrets live exclusively in environment variables (`.env` gitignored; `.env.example` holds placeholders only).
- Android release signing stays in gitignored `android/key.properties` and the owner's private keystore.
- Never use real personal passwords during Phases 01–04 — use dummy credentials only. Real personal credentials require passing the **Phase 04 Postgres restore drill**, the **Phase 05 named human/third-party crypto review (`Q-05a`)**, and the **Phase 05 personal security acceptance check** on the owner's actual Brave + Android devices. Inviting other users additionally requires clearing the **Phase 06 Pre-Sharing Security Gate**.
- If a secret or key is ever accidentally exposed, rotate it immediately rather than merely deleting the line.

---

## 5. Comments — Explain What's Going On, Not Just Why

The user is following along to understand and maintain the system (especially on Android/Kotlin and crypto). Whenever writing or modifying code:
- Explain **what** important functions, modules, crypto steps, sync transactions, and Android/MV3 lifecycle flows do and **why** non-obvious security checks or platform constraints exist.
- Keep comments concise and plain-English (a line or two near the code, not line-by-line syntax narration).
- Update or remove comments whenever behavior changes so they never go stale. Do not annotate generated files or applied migrations.

---

## 6. Verification Discipline (Non-Negotiable)

Never confuse **"compiles and passes unit tests"** with **"verified working on real Brave + physical Android hardware"**:

- **Sync backend (`backend/`):** run typecheck, build, and automated tests (including auth/isolation, revision conflict, and tombstone tests).
- **Browser extension (`extension/`):** run typecheck, build, unit tests (including cross-platform crypto vectors), and verify unpacked in a dedicated Brave test profile.
- **Android app (`android/`):** run Gradle lint, unit tests (including cross-platform crypto vectors), and assemble debug APK (`./gradlew assembleDebug`).
- **Real-device checks:** Android `AutofillService` with the app closed, `BiometricPrompt` + Keystore unlock, `adb reverse` sync, and Brave MV3 service-worker restart behavior **must** be verified on real hardware/browser before being marked verified.
- **Honest reporting:** If something could not be verified on a physical Android device or live Brave profile, explicitly record it as *code complete, device verification pending* in [`verification-checklist.md`](./verification-checklist.md) and [`completed.md`](./completed.md). Never claim unverified behavior works.

---

## 7. Git Discipline

- **Never commit or push without an explicit instruction from the user in that turn.** Prior approval for one commit does not carry over to future changes.
- Create logical, atomic commits explaining *why*, not just *what*. Never amend published commits unless explicitly requested.

---

## 8. Keep the Roadmap Honest (Part of Every Deliverable)

Update the relevant files in `projects_roadmap/` **before ending the turn** after any meaningful implementation, bug fix, or decision (**exception:** read-only reviews and audits do not modify files):
- [`todo.md`](./todo.md) — check off completed items, add newly discovered work.
- [`completed.md`](./completed.md) — dated summary: what changed, why, bugs caught, exact verification run, and remaining caveats.
- [`README.md`](./README.md) & [`phases/phase-NN-*.md`](./phases/) — keep phase status accurate.
- [`decisions.md`](./decisions.md) — add an ADR for any non-obvious architectural/technical trade-off.
- [`open-questions.md`](./open-questions.md) & [`verification-checklist.md`](./verification-checklist.md) — update when decisions close or real-device checks pass.
