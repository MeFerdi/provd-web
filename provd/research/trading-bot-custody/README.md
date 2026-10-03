# Trading-bot key custody — desk validation (2026-10-03)

Question: is "a drain-proof wallet kit for trading bots" a pressing, payable, reachable problem?
Detail: `custody.md` (who holds keys, per bot), `incidents.md` (losses, refunds, fees), `data/` (DefiLlama pulls).
Outreach kit for the next step: `outreach.md`.

## What the data says

**The problem is real but small per year.** Ten bot incidents 2023–2026 total ~$27.6–37.6M, but DEXX
(Nov 2024, ~$21–30M) is ~80% of it. Excluding DEXX: 2025 ≈ $0.5M, 2026 to date ≈ $1.5M. Key exposure
(confirmed or suspected) is behind ~96% of losses, so custody *is* the failure mode.

**For bots that refund, a leak costs ~0.5–11% of a year's fees** (Banana Gun $3M ≈ 6.9% of trailing fees).
Painful, not existential — except for small bots, which don't refund at all.

**The market moved to bots that already outsource custody.** Bot fees fell from $468M (2025 Q1) to $100M
(2026 Q2) and recovered to $275M (Q3) — almost entirely Axiom, GMGN, fomo and Terminal (ex-Padre):
- Axiom → Turnkey (with its policy engine); fomo, Vector → Privy; Terminal/Padre → Turnkey (from production code);
  GMGN → openly custodial, key export prohibited.
- The bots still holding keys on their own servers (Maestro, Banana Gun, Sigma, Bloom, MevX, Nova, TradeWiz)
  are mostly the older Telegram bots, down 90–99% from peak.

**The proposed product is already being sold to this exact buyer.** Turnkey published "Designing
high-performance Telegram trading bots" (2026-04-21) pitching allowlists, spending limits and session
permissions; Privy has a Telegram-bot recipe with policies. Swig and Squads Smart Account offer on-chain
session keys / spend limits, but no top bot uses them.

## Verdict

Weak. Growing bots already bought custody from Turnkey/Privy; the custodial holdouts are shrinking; annual
losses outside one outlier are ~$1M; and the two leading key providers market this feature to bots directly.
The only open angle is narrow: *on-chain* enforcement (Swig) so not even the bot or its key provider can
withdraw — a trust-minimisation claim no evidence shows bots or traders currently demand.

If you still run outreach, cap it at 5 contacts aimed at the custodial holdouts and the Turnkey users, asking
specifically whether on-chain (vs provider-side) limits matter to them. Treat "no" as the expected answer.
