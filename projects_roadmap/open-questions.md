# Open Questions & Pending Owner Decisions

Updated: 2026-12-03. Centralized tracker for unresolved owner, product, security, and operational choices. Each question has a single canonical deadline here — other docs link to it rather than repeating it.

Do **not** invent answers or silently pick third-party services/identifiers for these — they require explicit owner input.

## Near-Term Decisions (Mapped to Phase Gates)

| ID | Question / Decision | Why it matters | Current state | Needed before |
|---|---|---|---|---|
| Q-01 | **Confirm `ADR-002` (Kotlin + Compose), `ADR-005` (Supabase CLI → Supabase Free + simplified snapshot sync), and `ADR-006` (user-approved autofill)?** | Locks mobile toolchain, single local/cloud sync runtime, and autofill trust model before scaffolding code. *(Note: `ADR-005` supersedes the earlier Fastify-vs-Supabase ambiguity unless you explicitly prefer Fastify + a named Node host.)* | Recommended by Antigravity + Codex + Claude; awaiting owner confirmation. | Phase 01 |
| Q-02 | **Android `applicationId` (package name)** — what reverse-domain package ID should PassVault use (e.g., `com.<yourhandle>.passvault`)? | Android treats `applicationId` as permanent identity (tying Keystore keys & `AutofillService` registration to it). Avoid `com.example.*` from day one. | Open. | Phase 01 |
| Q-03 | **Android mobile browser target for Phase 01 Go/No-Go spike** — confirm testing **Brave Android** first and **Chrome Android** (with third-party autofill enabled) as comparison/fallback? | Origin reporting from Android browsers to `AutofillService` is the #1 platform unknown. Testing in Phase 01 decides whether v1 supports Brave Android, Chrome Android only, or falls back to manual copy for mobile web logins. | Proposed; awaiting owner confirmation. | Phase 01 |
| Q-04 | **Default auto-lock timeout & clipboard clear policy** — e.g., lock Brave extension after 15 min idle, best-effort clipboard clear after 45s? | Balances daily convenience against someone touching an unlocked laptop or reading clipboard history. | Open. | Phase 02 |

## Personal Real-Vault & Pre-Sharing Decisions

| ID | Question / Decision | Why it matters | Current state | Needed before |
|---|---|---|---|---|
| Q-05a | **Named human/third-party crypto reviewer for Phase 05 personal-use gate** — who will review key wrapping, KDF bounds, Recovery Kit, and encrypted export (e.g., knowledgeable friend or 1 hour paid review)? | Real personal passwords should not rely solely on AI reviews. Naming a reviewer and locking the 4-item scope keeps the gate concrete. | Open (does not block Phases 00–04 dummy-data work). | Phase 05 (before real passwords) |
| Q-05b | **Full independent security review before sharing with others** — scope covering key handling, RLS/account isolation, autofill authorization, and release supply chain. | A bug in auth isolation or autofill puts other people's accounts at risk. | Deferred until personal daily-driver v1 is proven. | Phase 06 (sharing with others) |
| Q-06 | **Production always-on Postgres hosting & automated encrypted backups** — when moving beyond Supabase Free (which pauses after 7 days of inactivity)? | Free tier is fine for Phase 04 personal testing; inviting other users requires always-on DB + verified scheduled backups. | Deferred until pre-sharing. | Phase 06 (sharing with others) |
| Q-07 | **Import formats & optional TOTP / 2FA codes** — which existing manager export (e.g., Chrome CSV / Bitwarden JSON) should Phase 05 import, and should TOTP be included? | Owner-dependent daily-driver polish. | Deferred to Phase 05. | Phase 05 |
| Q-08 | **Optional post-v1 platform expansion (iOS & Firefox/Edge)** — prioritize after Android + Brave daily use? | iOS requires Mac/Xcode + Apple Developer account. Does **not** block Phase 06 sharing readiness. | Optional post-v1 expansion. | Post-v1 (optional) |

## How to Close a Question

1. Record the user's explicit decision, date, and rationale in [`decisions.md`](./decisions.md) as a new/updated ADR.
2. Mark the item resolved here with a link to the ADR.
3. Update [`todo.md`](./todo.md) and the relevant phase file in [`phases/`](./phases/) in the same turn.
