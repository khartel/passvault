# Phase 04 — Cloud Test Deployment (Supabase Free) & Backup Runbook

## Objective
Deploy the proven Phase 03 Supabase schema, RLS policies, and RPC/Edge Function to **Supabase Free** (`\$0`) so Brave and Android sync automatically over HTTPS from anywhere, and complete a real Postgres backup & isolated restore drill.

## Why this phase exists
USB `adb reverse` proves sync mechanics safely, but daily use requires automatic HTTPS sync over Wi-Fi and cellular networks. Deploying the exact same Supabase stack to Supabase Free validates remote sync and proves offline-first caching still works smoothly if the free tier pauses after inactivity.

## Dependencies
- Phase 03 (`03A`, `03B`, `03C`) exit checks passed locally on Brave + physical Android (dummy credentials only).

## Deliverables
- Supabase Free project configured with the exact Phase 03 Postgres migrations, RLS policies, Auth settings, and RPC/Edge Function (secrets configured in host dashboard only, never in Git).
- Client environment configuration cleanly switched from local Supabase CLI URL to HTTPS Supabase Free URL (retaining local/debug profile support for development).
- Verified anywhere-sync (dummy credentials only) over cellular/Wi-Fi between Brave and physical Android, including graceful "Offline — showing last synced vault" behavior if Supabase Free sleeps.
- `projects_roadmap/recovery-runbook.md` documenting Postgres backup (`pg_dump`), isolated scratch restore drill, secrets inventory, and vault-key rotation procedure.

## Risks
- Supabase Free pauses after 7 days of inactivity — ensure clients surface offline status cleanly and keep full offline autofill working.
- Losing database state without a tested backup — this phase's real `pg_dump` + scratch restore drill is a mandatory prerequisite (along with the Phase 05 named crypto review and security acceptance check) before storing any real personal credentials.

## Expected outcome
Brave and Android sync encrypted credentials automatically over HTTPS from anywhere at `\$0`, gracefully handle offline/sleeping states, and have a verified backup/restore runbook. Still dummy credentials only until Phase 05 clears.
