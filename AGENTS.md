# Instructions for Every AI Assistant

PassVault is a zero-knowledge, cross-device password manager built primarily for personal use (Brave desktop browser extension + Android mobile app), with a path to separate personal vaults for others later.

Read these files before acting:

1. [Working instructions](projects_roadmap/instructions.md)
2. [Roadmap overview](projects_roadmap/README.md)
3. [Architecture](projects_roadmap/architecture.md)
4. [Decisions (ADRs)](projects_roadmap/decisions.md)
5. [Open questions](projects_roadmap/open-questions.md)
6. [Active todo](projects_roadmap/todo.md), [Verification checklist](projects_roadmap/verification-checklist.md), and the latest entries in [Completed work](projects_roadmap/completed.md)
7. The relevant phase file in [`projects_roadmap/phases/`](projects_roadmap/phases/) and the actual source files affected by the task.

## Current Authorisation Boundary

- **2026-12-03 (Phase 00 complete — awaiting Phase 01 approval):** The owner authorised Phase 00 (spec-only). All four `spec/` artifacts (`threat-model.md`, `vault-format.md`, `sync-protocol.md`, `test-vectors.json`) are complete, independently verified against local `libsodium.so.23`, and Codex-signed-off.
  - **Phase 01+ (implementation):** **No application code, dependencies, or new Git commits are authorised yet.** (Initial roadmap commit `f5051a0` is already pushed; committing Phase 00 or starting Phase 01 requires explicit owner approval, review of `spec/`, and closure of `Q-01`–`Q-03` in `projects_roadmap/open-questions.md`.)

## Non-Negotiable Rules (Summary)

- **Plain-English comments:** Explain *what* important functions/flows do and *why* non-obvious security, crypto, sync, or platform rules exist so the user can follow along and maintain the codebase.
- **Zero-knowledge & secrets discipline:** Never put secrets, master passphrases, vault keys, or plaintext credentials in logs, crash reports, analytics, chat, screenshots, or Git.
- **Verification honesty:** Never confuse "compiles and passes unit tests" with "verified on Brave and a physical Android phone." Record unverified hardware behavior honestly in `projects_roadmap/verification-checklist.md`.
- **Git discipline:** Never `git commit` or `git push` without an explicit instruction from the user in that turn.
- **Keep roadmap files updated:** Update `projects_roadmap/` files before ending any meaningful write/implementation/decision session (**exception:** read-only reviews and audits do not edit roadmap files).
- **Do not touch sibling projects:** Never modify files outside `/home/arinze/Desktop/personal_project/passvault`.
