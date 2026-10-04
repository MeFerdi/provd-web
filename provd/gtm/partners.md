# Partners

Who Provd works with, and why. Status as of 2026-10-03. Organisations only; reach people through the
public channels listed, never personal details. **[verify]** marks anything not yet confirmed with the
partner or their official pages.

## How we choose partners

1. **They bring buyers or signals we can't get alone** (distribution, data, account-takeover signals).
2. **Nobody is a gatekeeper.** Provd must keep working if a partner says no; that's why the product runs on
   public chain data plus each platform's own history.
3. **Value both ways.** Every row says what we give, not just what we ask.

## Design partners (first customers)

| Who | Why | We offer | We ask | Status / next step |
|---|---|---|---|---|
| 3 to 5 P2P desks and merchants (Kenya, Nigeria) | They lose money to reversals and fake confirmations today | Free wallet review, 30-day free pilot, early pricing locked | Report outcomes; a weekly 15-minute review; a quote if it works | Not started. Outreach week 1 (`outreach.md` 1a) |
| 2 on/off-ramps | Higher volume, compliance needs signed records | Free review of 50 wallets; pilot in shadow mode | Outcome data; a referral to their compliance lead | Not started |
| 2 payout platforms | Monthly-plan buyers; amount and SIM-swap signals matter most | Shadow pilot on live payouts | Introduce us to their risk lead; a case note | Not started |
| 2 non-custodial escrows or contract-driven ramps | Shape release attestations (Provd as a release co-signer) | Free during the build; input on the attestation format | An arbiter or relayer integration in shadow mode; feedback | Not started (`outreach.md` 1e) |
| 2 Solana payment or payout apps | Shape the lookalike-destination check | Free during the build; input on design | Payout history access (their own), feedback | Not started; after the measurement note is published |

## Data and infrastructure

| Who | What we use | Status / next step |
|---|---|---|
| US Treasury OFAC (public SDN list) | Sanctioned digital currency addresses, refreshed daily | Live. Add UN, EU and UK lists before selling to licensed ramps in those jurisdictions |
| TronGrid (TRON) | Tron transfers and Tether freeze events | Live on the free tier. Get an API key before launch. Ask about a startup programme **[verify]** |
| Tether (public on-chain data) | The frozen-address list, read from the USDT contract | Live. No relationship needed; never imply endorsement |
| Solana RPC: Helius or Alchemy | Full transaction history for the Solana check and the 90-day loss study | Needed. Sign up for a free key; ask about startup credits (Colosseum lists RPC perks for its accelerator) |
| GoPlus Security | Token contract checks on ramp intents | Live on the public API. Get a key before scale |
| OpenTimestamps calendars | Bitcoin anchoring of decision batches | Live, free. Credit them in the decision-records docs |

## Payments

| Who | What for | Status / next step |
|---|---|---|
| Paystack | Card and M-Pesa top-ups (Checkout, webhooks) | Built and tested against a stub. Open the Kenya business account, set live keys and webhook, run one test payment of each. Ask about their startup programme **[verify]** |
| Safaricom M-Pesa paybill | Fallback for manual top-ups | Optional once Paystack M-Pesa works |
| USDT (Tron) deposit address | Crypto top-ups, matched on-chain | Set `USDT_DEPOSIT_ADDRESS` to a wallet you control |

## Account-takeover signal providers

Provd reads SIM-swap, device and credential timestamps that platforms already get from their providers.
Partnering lets us recommend one provider per market and make the integration a one-liner.

| Who | Why | Status / next step |
|---|---|---|
| Mobile operators' SIM-swap APIs (GSMA Open Gateway "SIM Swap", CAMARA) | The strongest takeover signal; a SIM swap plus a new payout destination is a reject | Find which operators expose it in Kenya and Nigeria and through which aggregator **[verify]** |
| Kenyan and Nigerian communications APIs (for example Africa's Talking) | Possible aggregator for SIM-swap or number-intelligence lookups | Ask whether they offer SIM-swap checks **[verify]** |
| Identity and KYC providers (for example Smile ID, Sumsub) | They verify who the customer is; Provd decides whether to release. Natural referral pair | Propose a referral swap: they send risk-at-release questions to us, we send KYC questions to them |

## Ecosystems and funding

| Who | What | Status / next step |
|---|---|---|
| Colosseum | Global online hackathons open to all chains (with Solana and other ecosystem tracks); select winners join the accelerator ($250,000 pre-seed, 12 weeks, two weeks in San Francisco) | Current hackathon (Crypto World's Fair) runs 14 Sep to 12 Oct 2026; winners chosen end of November; cohort January to March. Plan in `grants/colosseum.md`. "Eternal" (between hackathons, $25,000 award for teams without VC) is paused; next window November to March |
| Solana Foundation | Milestone-based grants for public goods; convertible grants for public goods with a commercial component | Draft in `grants/solana-foundation.md`. Rolling review (about 1 week), decision about 3 weeks later |
| Superteam (local Solana communities) | Introductions to payment teams; small grants and bounties **[verify amounts]** | Find the Kenya or Africa chapter; send `outreach.md` 2a |
| TRON DAO | Tron is our live chain; possible grants or hackathons **[verify current programme]** | Their grants page returned "not found" on 2026-10-03; ask through official channels |
| Stellar Community Fund | Funding for Stellar builds | Later: only if we build the Stellar adapter |

## Industry and community

| Who | Why | Next step |
|---|---|---|
| Blockchain Association of Kenya **[verify current name and contact]** | Members are our buyers; credibility with regulators | Offer anonymised data and free member checks (`outreach.md` 2d) |
| Nigerian blockchain industry association (SiBAN) **[verify]** | Same, for Nigeria | Same |
| Local crypto meetups and Telegram communities | Where P2P merchants are | Attend, give the 5-minute demo, never spam groups |

## Partner pipeline

| Partner | Owner | Last contact | Status | Next step | Date |
|---|---|---|---|---|---|
| | Ferdinand | | idea / contacted / talking / agreed / live | | |
