# Marketing system

How Provd gets found, earns trust and turns interest into paying platforms, run by one founder in a few hours
a week. The engine is **real data, shown openly**: the scanner, the verifier and our measurements do the
convincing; messages and posts point people at them.

## 1. Positioning

**One line:** Provd scores money movement before it's released.

**For** platforms that release stablecoins against local payments (P2P desks, on/off-ramps, payout and OTC
teams) **who** lose money after release (reversals, fake confirmations, SIM-swap takeovers, poisoned
addresses), **Provd is** a pre-release check that returns a score, the reasons and a signed record in seconds.
**Unlike** wallet screening tools that look only at the chain, Provd learns from each platform's own history
and keeps proof of every decision.

## 2. Who we sell to

| Priority | Segment | Their pain | What Provd does for it | Trigger to buy | Where they are |
|---|---|---|---|---|---|
| 1. First revenue | **Professional P2P desks** (market makers on Binance, Bybit, Noones and their own channels, in Africa, LatAm, Southeast Asia) | Reversed mobile-money or bank payments, fake confirmations, SIM-swap takeovers; thin margins, so one large reversal can erase days of profit (ask desks for their numbers; don't assert them) | Tainted-wallet exposure (Tether frozen list, OFAC sanctions); the desk's own reversal history; amount spikes against its per-currency baselines; SIM-swap signals if the desk has a provider. Check trades above a threshold rather than every trade, since a check takes a few seconds | A recent loss; an exchange account frozen for receiving tainted USDT | Telegram and X, local crypto meetups, exchange merchant programmes |
| 2. Strategic story | **Non-custodial and hybrid platforms** (P2P escrows, contract-driven ramps) | Once the contract releases, funds are gone: no freeze, no clawback | The check runs before the release: the arbiter or relayer only signs when Provd says release. Lookalike-destination detection. Release attestations a contract verifies on-chain before paying out (Solidity verifier included; `frontend/src/content/docs/non-custodial.mdx`) | Launching or moving to non-custodial escrow; a disputed release | Colosseum, Superteam, Solana and EVM builder communities |
| 3. After a few references | **Licensed on/off-ramps** that depend on a bank partner | Losing the bank account if the bank sees exposure to fraud or illicit funds | OFAC sanctions and frozen-wallet screening before release, and a verifiable audit trail of every pre-release check (signed, anchored to Bitcoin). This is evidence of a screening process, not a full compliance programme: no KYC, Travel Rule or suspicious-activity reporting | Licensing, a bank's due-diligence questionnaire, an audit | LinkedIn, fintech events, associations |
| 4. Opportunistic | **Payout platforms** (remittance, payroll) | Account takeovers, payouts to wrong or poisoned addresses | Amount and SIM-swap signals, lookalike destinations, sanctions | Fraud spike; new corridor | LinkedIn, stablecoin and remittance events |

**Precise words for risks:** "tainted" or "exposed" for wallets that dealt with frozen or sanctioned addresses;
"address poisoning" only for the lookalike-address scam; "audit trail" or "evidence of screening", never "proves
you aren't laundering money".

## 3. Message house

**Headline:** Score money movement before it's released.

| Pillar | What we say | Proof |
|---|---|---|
| Catch it before it leaves | One call before release; hold or reject the risky ones. For contracts that can't claw back, it's the only check that matters | Frozen wallet scores 1000 (reject); exposed wallet 540 (hold); sanctioned address 1000, named; lookalike payout 1000 (reject), real payee 0 |
| Screen what banks ask about | Sanctions (US Treasury OFAC) and issuer-frozen wallets on Tron and Solana, refreshed daily | `SANCTIONED_ADDRESS`, `SANCTIONS_EXPOSURE` in every response |
| Know why | Every score lists the signals that moved it | Explanations in every API response and on /check |
| Prove it later | Each decision is signed and anchored to Bitcoin; anyone can verify it | provd.tech/verify, the standalone verifier |
| Pay for what you use | 300 free checks a month, then from $20 | Pricing page |

**Words we use:** release, hold, payout, P2P, ramp, reversal, signed record, your own history.
**Words we avoid:** "AI-powered", "revolutionary", "guaranteed", "100% safe", "compliance shield", "proves you
aren't laundering", "poisoned wallets" (for frozen-list exposure), em dashes.

## 4. Channels

| Channel | Role | Cadence | Owner |
|---|---|---|---|
| Direct outreach (`outreach.md`) | Main source of first customers | 20 messages a week | Ferdinand |
| Public scanner (provd.tech/check) | Lead magnet; every result has a shareable link | Always on; share 2 interesting results a week (no owner names) | Ferdinand |
| Data notes (site + LinkedIn + X) | Credibility; reasons for people to talk to us | 1 short post a week, 1 note a month | Ferdinand |
| Ecosystem and communities (Superteam, Colosseum, associations, meetups) | Introductions and trust | 2 touchpoints a month | Ferdinand |
| Partners (`partners.md`) | Referrals from KYC, SIM-swap and payment providers | Monthly check-in | Ferdinand |
| Paid ads | None until a paying customer comes from organic channels and we know what converts | Not now | |

## 5. Content engine

Every piece starts from data we already have; nothing is written from opinion alone.

| Piece | Source | Cadence | Format |
|---|---|---|---|
| Weekly data point | Indexer (new Tether freezes on Tron), scanner results, pilot numbers | Weekly | 1 chart or number + 3 sentences + link to /check |
| Monthly risk note | Freezes this month, exposure patterns, poisoning stats, what we learned | Monthly | 600 to 900 words on the site; summary on LinkedIn and X |
| Research releases | `research/solana-measurement` and follow-ups (the 90-day loss study) | Quarterly | Report + open data + method |
| Case notes | Pilots, anonymised and with permission | When available | "What we caught in 30 days at a P2P desk" |
| Docs as marketing | Quickstart, decision records, verify page | Keep current | Linked from every post |

**First four posts:**
1. "We measured address poisoning on Solana: 13.6% of active payers targeted within a day."
2. "Tether has frozen 7,700+ USDT addresses on Tron. Here's how often P2P desks trade with them." (from scanner data)
3. "How to prove why you released a payment: signed, Bitcoin-anchored decision records in 5 minutes." (/verify)
4. "What a P2P reversal costs, step by step." (the trade-loop diagram)

**Post template (LinkedIn / X):**

> <the number, plainly>
>
> <what it means for a desk, ramp or payout team, in two sentences>
>
> <what to do about it, one sentence>
>
> Check any Tron wallet free: provd.tech/check

## 6. Funnel and metrics

| Stage | Definition | Week-4 target | Where to read it |
|---|---|---|---|
| Visitors | Unique visitors to provd.tech | 300 | Site analytics (not installed yet; see section 8) |
| Scanner checks | Public counterparty checks run | 150 | API logs / analytics event |
| Conversations | Replies that lead to a call | 15 | Outreach tracker |
| API keys issued | New clients with a key | 8 | `api_keys` table |
| Active integrations | Accounts with 50+ scored checks | 3 | `decisions` table |
| Paying accounts | Accounts with a confirmed top-up or plan | 1 | `credit_purchases`, `accounts` |
| Revenue | Confirmed top-ups this month | First $20 | `credit_purchases` |

**Weekly numbers straight from the database** (run against production Postgres):

```sql
-- New API keys this week
SELECT count(*) FROM api_keys WHERE created_at >= now() - interval '7 days';

-- Accounts that scored 50+ checks in the last 30 days (active integrations)
SELECT account_id, count(*) AS checks FROM decisions
WHERE created_at >= now() - interval '30 days'
GROUP BY account_id HAVING count(*) >= 50 ORDER BY checks DESC;

-- Usage by what paid for it, last 30 days (free, prepaid, plan, overage)
SELECT source, count(*) AS checks FROM usage_events
WHERE created_at >= now() - interval '30 days' GROUP BY source;

-- Confirmed top-ups this month, by currency
SELECT currency, count(*) AS purchases, sum(amount_due::numeric) AS amount FROM credit_purchases
WHERE status = 'confirmed' AND confirmed_at >= date_trunc('month', now()) GROUP BY currency;

-- Accounts that hit the free limit (got a 402) are visible as free usage at the cap; check who's close:
SELECT account_id, count(*) AS free_checks_this_month FROM usage_events
WHERE source = 'free' AND created_at >= date_trunc('month', now())
GROUP BY account_id HAVING count(*) >= 250 ORDER BY 2 DESC;
```

## 7. Weekly rhythm (about 6 hours)

| Day | What | Time |
|---|---|---|
| Monday | Pick 20 targets, send first messages (`outreach.md`) | 90 min |
| Tuesday to Thursday | Calls, wallet reviews, demos; follow-ups due | as booked |
| Wednesday | Publish the weekly data point | 45 min |
| Friday | Update the tracker; run the SQL above; note one lesson; plan next week | 60 min |
| Last Friday of the month | Monthly risk note; investor or grant update (`outreach.md` 3b) | 2 h |

## 8. Tools (free or cheap)

| Need | Tool | Status |
|---|---|---|
| CRM / tracker | A spreadsheet with the tracker columns from `../research/p2p-payouts/outreach.md` | To set up |
| Site analytics | A privacy-friendly analytics tool (for example Plausible or Umami), with events for "check run" and "API key requested" | Not installed; worth adding before posting |
| Link tracking | UTM tags on every link we post: `?utm_source=<linkedin|x|telegram|email>&utm_campaign=<post-or-campaign>` | Use from the first post |
| Email | The founder's mailbox; plain text, no newsletters until there's an audience | Ready |
| Design | The site's mascot, the trade-loop diagram, screenshots of /check and /verify | Ready |

## 9. Brand rules

- **Voice:** plain, specific, calm. Numbers over adjectives. Short sentences.
- **No em dashes** anywhere we publish.
- **Visuals:** the scoresheet mascot with the Tether coin, the USDT/KSh trade loop, real product screenshots,
  credited photos only. Keep the light, editorial look: white, black type, Tether green and success green
  as the only accents.
- **Claims:** only what is live or measured; link the evidence. Never name a flagged wallet's owner.
- **Tether's mark** names the asset; never suggest Tether endorses or partners with Provd.
