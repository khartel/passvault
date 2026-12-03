# Phase 01 — Foundations, Supply-Chain Basics & Autofill Go/No-Go Spikes

## Objective
Stand up the repository skeleton with supply-chain basics and prove the two riskiest platform integrations — **Brave Manifest V3 autofill** and **Android native `AutofillService` (including real Android browser origin reporting)** — using dummy credentials before investing in full vault or sync code.

## Why this phase exists
Autofill (especially how Android browsers report origins to `AutofillService`) is the #1 technical unknown most likely to break the plan. Proving Brave MV3 and physical Android autofill (app closed + real mobile browser Go/No-Go test) up front prevents building a whole vault on an unverified assumption.

## Dependencies
- Reviewed Phase 00 `spec/` documents.
- Owner confirmation of `Q-01` (`ADR-002`, `ADR-005`, `ADR-006`), `Q-02` (final Android `applicationId`), and `Q-03` (target Android browser for Go/No-Go spike), plus explicit owner approval to begin implementation.

## Deliverables
- **Repo & supply-chain basics:**
  - Git repository initialized with monorepo layout (`spec/`, `backend/`, `extension/`, `android/`) and strict `.gitignore` (`.env`, `android/key.properties`, build outputs, keystores).
  - Dependency lockfiles committed from day one; pinned & verified Libsodium artifacts smoke-tested early in both unpacked Brave and physical Android.
  - Restrictive Manifest V3 CSP in `extension/` (all executable code packaged locally; WASM permitted only if the selected Libsodium binding requires it).
- **Brave Manifest V3 spike (`extension/` — dummy credentials only):**
  - TypeScript Manifest V3 extension loaded unpacked in a dedicated Brave test profile.
  - Isolated content script detects visible top-level login fields; **session unlock material stays strictly inaccessible to content scripts**.
  - **Extension-owned approval** (popup or keyboard shortcut) ties authorization to `(tabId, frameId, document/origin)`, and performs a **fresh target & exact-HTTPS-origin check immediately before fill**.
  - Rejects mismatched origins, ambiguous frames, and **navigation changes between approval and fill**; survives MV3 service-worker termination and persisted session unlock expiry.
- **Android Kotlin/Compose spike (`android/` — dummy credentials only):**
  - Native Kotlin + Jetpack Compose project with final `applicationId`.
  - Registered `AutofillService` that returns a dummy credential via Android's system autofill picker **even when the app UI is completely closed** for an **explicitly bound test app** verified by package name + signing certificate identity.
  - Locked-state generic unlock action (reveals zero account names/domains), rejects mismatched packages/signatures, and **declines web-to-native credential matches** until Phase 05 Digital Asset Links validation exists.
- **Android Browser Origin-Reporting Go/No-Go Spike (`Q-03`):**
  - Test **Brave Android** first, then **Chrome Android** (with third-party autofill enabled in Chrome settings) on physical hardware with PassVault UI closed.
  - Record exact scheme/domain data received by `AutofillService` and verify fill is declined when origin data is missing or ambiguous.
  - **Pre-defined Go/No-Go outcomes:**
    1. *Brave Android reports origins reliably* → proceed with Brave Android in v1 milestone.
    2. *Only Chrome Android reports origins reliably* → narrow mobile browser support to Chrome Android and note Brave Android limitation.
    3. *Neither reports origins reliably* → scope Android autofill to native apps + fast manual copy fallback for mobile web logins, and update the v1 milestone wording accordingly.
- **Local USB connectivity check:**
  - Verify `adb reverse` cleanly tunnels a test health endpoint from laptop `localhost` to the physical Android phone over USB.

## Risks
- Android browser autofill quirks (Brave Android third-party autofill support or Chrome Android autofill settings) — addressed directly by making this a Phase 01 Go/No-Go test.
- Manifest V3 service worker going idle and dropping in-memory state mid-flow — design for worker restarts from day one.

## Expected outcome
Verified Brave MV3 autofill, verified physical Android `AutofillService` (app closed + bound test app + concrete Go/No-Go result for mobile browser origin reporting), pinned Libsodium smoke-tested on both platforms, and working `adb reverse`. No real encryption or sync yet.
