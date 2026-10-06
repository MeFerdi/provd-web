# Running a licence-readiness retro-scan for a prospect

The free offer from `strategy-2026-10.md`: a ramp or OTC desk sends its recent payouts, and Provd shows what its
history would have looked like through Provd, mapped to its obligations: the FATF Recommendations by default, or a
jurisdiction profile (`--framework kenya`).

## 1. Get the data, privately
- Ask for a CSV of the last 90 days of payouts (or counterparties): one row per payout with the destination wallet,
  plus amount, currency, date and their reference if they have them. Column names are flexible (`address`, `wallet`,
  `destination`, `to`, `recipient`). Tron and Solana are detected automatically.
- Agree in writing what you'll do with it: scan it, report back, and delete it after 30 days. Offer the data
  processing agreement (`/data-processing`). Never upload it anywhere: the scan runs on your machine.
- Keep files and reports outside the repository (for example `~/provd-scans/<client>/`).

## 2. Run the scan
```bash
cd provd/backend
# One-off: a local database with the risk lists (docker compose up postgres, or any Postgres).
.venv/bin/alembic upgrade head && .venv/bin/python -m app.indexer seed

# Sign the report with the production decision key, so it verifies against api.provd.tech/v1/proof/keys:
export DECISION_SIGNING_KEY=$(grep ^DECISION_SIGNING_KEY ~/.config/provd/production-secrets.env | cut -d= -f2)

.venv/bin/python -m app.retroscan ~/provd-scans/acme/payouts.csv --client "Acme Ramp" \
  --out ~/provd-scans/acme/report --refresh --framework kenya   # or leave out for FATF
```
- `--refresh` updates the sanctions list and the Tron and Solana freeze lists from their sources first (about a minute).
- `--deep 300` (default) gives the 300 highest-value payees full on-chain analysis (exposure to sanctioned or frozen
  wallets, poisoning bots, pass-through). Every payee gets the list and lookalike checks. Raise it for big files;
  TronGrid rate limits apply without an API key.
- Output: `report.html` (open and print to PDF), `findings.csv`, `summary.json`, `signature.json`, and `skipped.txt`
  for rows that couldn't be read.

## 3. Walk them through it (30 minutes)
1. **Findings first:** sanctioned and frozen payees are the conversation-starters. Ask what they knew about each.
2. **Lookalikes:** if two payees share their first and last characters, ask whether either was a mistaken payout.
3. **Map to the licence:** the "What the findings relate to" table. Their application has to show sanctions screening,
   transaction monitoring and records of all activity; this is the evidence gap Provd closes.
4. **Offer the 30-day shadow pilot:** Provd scores payouts before release alongside their current process, with a
   signed record for each. At the end, hand them their first evidence pack
   (`GET /v1/admin/accounts/<account>/evidence?format=html&framework=kenya` with your admin login): coverage,
   exceptions, draft suspicious-transaction reports and every signed record. Then the founder plan.

## Limits to state honestly
- The scan screens wallets, not people: name-based sanctions screening of customers happens at KYC. It doesn't use the
  platform's own fraud and reversal history or SIM-swap signals; the pilot adds both from their data.
- Findings come from public blockchain data and published lists at the time of the scan. A frozen or sanctioned
  payee is a serious risk signal for their compliance review, not a legal determination.
- Summaries of obligations are from published legal commentary, not legal advice.
