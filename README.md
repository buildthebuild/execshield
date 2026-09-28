# ExecShield OS

A start-today B2B privacy-operations platform. Add people, capture consent, scan published people-search sources, generate official opt-out packets, track evidence, and run the exception queue.

This is not a consumer “we removed you from 400 sites” product. Status language is a state machine: **submitted is not removed**.

## Start today

```bash
cd execshield
npm install --ignore-scripts
npx prisma generate
npx prisma db push
npx tsx prisma/seed.ts
npm run dev
```

Open http://localhost:3000

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Customer admin (Northstar Wealth Advisory) | admin@northstar.demo | ShieldDemo2026! |
| Platform operator | ops@execshield.local | ShieldOps2026! |

## What you can do this afternoon

1. Sign in as the customer admin and click **Launch Protection** or open a person and **Run baseline scan**.
2. Confirm or reject low-confidence matches. Approve high-confidence packets.
3. Sign in as the operator and clear the exception queue. That is the daily 15–30 minute job.
4. Use **Get a Snapshot** on the marketing site to run a consent-based 3-person lead scan.

Live scans use official search URLs and DuckDuckGo HTML `site:` queries. They do **not** solve CAPTCHAs or bypass access controls. If a source blocks automation it flips toward `blocked` and lands in the operator queue.

## Before the first paid customer

- Engage privacy counsel to review opt-out templates (they ship as `draft_pending_counsel`).
- Replace the local SQLite/`AUTH_SECRET`/`FIELD_ENCRYPTION_KEY` with Postgres + KMS in production.
- Connect Stripe (UI already tracks seats and plans).
- Put `XAI_API_KEY` in `.env` if you want Grok-assisted classification (optional; deterministic scoring always runs).

## Guardrails encoded in software

- No scan or submission without a consent artifact on that person.
- Low-confidence matches cannot auto-submit.
- No evidence, no status change to submitted / acknowledged / not-found-on-rescan.
- Official opt-out URLs and emails only.
