# Provd positioning: how to win in a weak crypto market (research as of 5 October 2026)

Three research passes (the investment climate, competitors and pricing, and buyer pain) plus Provd's own research
in `research/`. Web search was unavailable for this round. Every claim comes from a page fetched directly; sources
are linked inline. **[U]** marks what couldn't be verified.

## The answer in one paragraph

Stop selling "risk checks" in general. Sanctions and frozen-wallet lookups are free elsewhere, and "pre-transaction
decisions" is already the language of Notabene and Range. Sell **the release-decision and evidence layer for
stablecoin to mobile-money ramps and OTC desks getting licensed in Kenya**: every payout is screened against the
risks that actually hit them (Tron freeze exposure, sanctions including Kenya's lists, SIM swap, reversals,
lookalike destinations), and every decision is kept as a signed record they can show the CBK, the CMA, the FRC or a
bank. The licensing deadline (**4 Nov 2026**) makes the purchase urgent. Pricing they can afford (well below
Chainalysis-class contracts) makes it possible. Licensed customers, paying, with screened volume, is what investors
are funding right now.

## What the market rewards now

- **Funding hasn't disappeared, but seed money is scarce and goes to revenue.** 2025 crypto VC: $20B+, the most
  since 2022. Q2 2026: $5.68B, but seed and pre-seed got about 7% of the money (39.8% of deals). Valuations fell
  sharply in H1 2026, and new crypto funds are the fewest since 2019.
  ([Galaxy Q2 2026](https://www.galaxy.com/insights/research/crypto-blockchain-venture-capital-q2-2026-deal-count-fundraising),
  [Galaxy Q4 2025](https://www.galaxy.com/insights/research/crypto-blockchain-venture-capital-q4-2025))
- **Compliance and risk is the one category whose valuations are rising.** TRM Labs went from a $70M Series C (Feb
  2026) to a $2B valuation (Sep 2026).
  ([TRM](https://www.trmlabs.com/resources/blog/trm-labs-announces-series-c-expansion-at-usd-2-billion-valuation-to-continue-building-crimefighting-ai))
  Blockaid ($50M), Sardine ($70M) and Hypernative ($40M) raised in 2025.
- **Stablecoin rails are being bought by incumbents:** Stripe–Bridge (Feb 2025), Mastercard–BVNK (up to $1.8B, 2026).
  ([BVNK](https://www.bvnk.com/press/mastercard-to-acquire-bvnk-to-connect-on-chain-payments-and-fiat-rails))
- **Stated theses:** a16z names on/off-ramps to local rails as the unsolved stablecoin problem, and compliance as
  "the challenging part" ([a16z, Dec 2025](https://a16zcrypto.com/posts/article/big-ideas-things-excited-about-crypto-2026)).
  YC asks for stablecoin apps and ramps, and for "AI-native compliance infrastructure" with audit trails
  ([YC RFS](https://www.ycombinator.com/rfs)).
- **Africa:**
  - Blockchain startups raised $90.1M in 2025, down 27% on 2024
    ([TechCabal](https://techcabal.com/2026/09/25/the-vacuum-lisks-exit-leaves-in-africas-web3-funding/)).
  - Recent stablecoin raises: Yellow Card $40M (SC Ventures, Polychain…), Checker $8M seed (Galaxy Ventures,
    Framework), Daya $2.4M pre-seed (Hivemind, Alliance DAO), Stabyl $2.7M pre-seed, and Tether's investment in
    Kotani Pay.
  - Alliance DAO: $400K on entry, with a median graduate raise of $3.5M at a $25M post-money valuation
    ([alliance.xyz](https://alliance.xyz/)).

**What this means:** an investable story here is "licensed African ramps pay us to stay licensed", backed by paying
customers and screened volume. A clever tool or a big addressable-market slide won't be enough.

## Who has the sharpest problem

| Segment | Urgency | Budget | Can integrate an API | Short sales cycle | Regulatory pressure | Total (out of 25) |
|---|---|---|---|---|---|---|
| **Kenyan / African stablecoin↔M-Pesa ramps and OTC desks seeking licences** | 4 | 3 | 5 | 4 | 5 | **21** |
| Exchanges (Binance, Luno, VALR, Busha) | 3 | 5 | 5 | 1 | 4 | 18, but they already buy Chainalysis or TRM |
| Payout / B2B stablecoin platforms | 3 | 4 | 5 | 2 | 3 | 17 |
| Non-custodial escrows | 3 | 2 | 4 | 3 | 2 | 14 |
| Individual P2P merchants | 5 | 1 | 1 | 5 | 1 | 13 |

Why ramps lead:

- **The deadline.** The VASP Act's transition ends **4 Nov 2026**; operating unlicensed after that is a criminal
  offence. What the Regulations (LN 134/2026) require:
  - "record all activity on its platform";
  - 7-year retention;
  - transaction monitoring;
  - sanctions screening;
  - suspicious-transaction escalation.

  The revised targeted-financial-sanctions rules (7 Sep 2026) require freezes "within a matter of hours" and
  reports within 24 hours, with fines up to KSh20M. Payment-processor and broker licences need only KES 10M of
  capital, so smaller ramps are in scope.
  (`research/vasp-compliance/kenya-research.md`;
  [TechTrendsKE](https://techtrendske.co.ke/2026/09/18/kenya-terror-financing-regulations-fines/))
- **Firms that say they're applying:** Yellow Card, Kotani Pay ("we will apply"), Luno, VALR and Binance
  ([TechCabal](https://techcabal.com/2026/08/07/firms-lining-up-for-crypto-licences-in-kenya/)).
  Also in scope, with no public statement: HoneyCoin ($150M a month, self-reported), Pretium, Fonbnk and Swypt.
- **Their pain is P2P pain at institutional scale.** In Kenya the DCI froze Binance accounts, and investigators ask
  for "transaction histories… links to other flagged accounts"
  ([TechCabal, Apr 2026](https://techcabal.com/2026/04/22/techcabal-daily-kenya-freezes-binance-wallets/)).
  Kenya's High Court held a bank and a telco liable (40:60) for a SIM-swap theft: "A bank cannot hide behind a
  customer's PIN" when transactions are "glaringly out of the ordinary"
  ([TechCabal, Jul 2026](https://techcabal.com/2026/07/13/kenyan-court-holds-banks-telcos-liable-over-sim-swap-fraud/)).
  Luno's Kenya manager says P2P traders get "arrested or taken to court because they innocently transacted with bad
  actors" ([TechCabal, Jul 2025](https://techcabal.com/2025/07/04/luno-targets-kenyans-who-find-p2p-risky/)).
- **Freeze risk sits on Tron.** In 30 days to 8 May 2026: 328 Tron addresses ($505.9M) frozen, against 42 on
  Ethereum ([Cointelegraph / BlockSec](https://cointelegraph.com/news/tether-freezes-over-500m-usdt-30-days-blocksec-data-show)).
  On 30 Sep 2026 OFAC designated 7 Tron addresses
  ([TRM](https://www.trmlabs.com/resources/blog/treasury-sanctions-tren-de-aragua-atm-jackpotting-network-including-seven-tron-addresses)).
  Recipients who say they were innocent are suing Tether
  ([Cointelegraph](https://cointelegraph.com/news/thai-sue-tether-freezing-61m-pig-butchering-case)).
- **Individual P2P merchants** have the most acute pain (bank freezes in Nigeria, chargebacks; platforms like
  Noones put all liability on the trader), but they can't pay or integrate, and regulators are squeezing them out
  (Quidax closed its P2P marketplace). They're a free-tier funnel and a source of outcome data, not the first
  customer.

## Where Provd can win against the competition

**Commoditised, so not the headline:**
- **OFAC and Tether/Circle freeze lookups are free:** the 0xB10C daily OFAC lists, Scorechain's free API and
  MistTrack's USDT banned list.
- **Basic poisoning detection is sold by others:** Webacy, Hypernative and Blockaid.
- **Others own the "pre-transaction decision" language:** Notabene ("The Crypto Pre-Transaction Decision-Making
  Platform", free up to $10k a month) and Range (allow/block/review).

([Notabene](https://notabene.id/pricing), [Range](https://www.range.org/pricing), [MistTrack](https://misttrack.io/usdtbannedlist/),
[Scorechain](https://www.scorechain.com/developers/free-sanction-api), [Webacy](https://docs.webacy.com/address-poisoning.md))

**Real openings:**
1. **One decision combining on-chain and local-rail signals:** Tron freeze exposure plus SIM swap plus M-Pesa
   reversal history plus the customer's own fraud outcomes. Chain-analytics vendors don't take account-takeover or
   SIM-swap inputs, and fraud platforms don't cover Tron freeze exposure.
2. **Evidence a regulator or bank can check:** a signed record for every decision. No vendor reviewed offers signed
   per-decision records. This maps directly onto "record all activity", 7-year retention and investigators'
   requests.
3. **Price and how they buy:** the majors sell by demo only, MistTrack starts at $229 a month or $1 per API call,
   and AMLBot hides its prices. Provd's $0.007 to $0.02 per check, self-serve sandbox and KES pricing fit a ramp
   with KES 10M of capital.
4. **Tron-first destination checks run by the platform:** Trust Wallet's poisoning protection excludes Tron, and
   Webacy's Tron support is "Limited". Wallet-side protection never covers a platform paying out to a
   user-supplied address.
5. **Kenya-specific compliance:** Kenya's domestic and UN targeted-sanctions lists, FRC/goAML-ready exports,
   KES pricing and local support. Global vendors treat Kenya as a footnote. [U: check how well the majors cover
   Kenya's domestic lists.]

## Positioning

**Decision (5 Oct 2026): the positioning stays global.** Kenya's deadline makes it the first market, not the
identity. The product maps to the FATF Recommendations by default, the baseline for VASPs everywhere, with
jurisdiction profiles (Kenya first) for local instruments.

**Category:** release controls and audit evidence for stablecoin money movement.

**One line:** *Release stablecoins safely, and prove it to your regulator.*

**For:** ramps, OTC desks, payment processors and payout platforms anywhere a regulator, a bank or a partner asks how
they screen releases. **First market:** stablecoin↔mobile-money ramps getting licensed in Kenya (then Nigeria and
South Africa).

**Against:** spreadsheets plus free checkers (too manual to show a regulator), or enterprise analytics (too
expensive, blind to SIM swap and M-Pesa, and no evidence of each decision).

**Proof points:**
- the live API;
- the public /check and /verify tools;
- the 13.6% address-poisoning measurement;
- a signed record for every check;
- a free retro-scan that finds real exposure in their own history.

**Keep, but don't lead with:**
- address poisoning: top-of-funnel content and the free tool;
- escrow release attestations: a feature for non-custodial platforms;
- "agent-ready".

## The offer that gets the first five paying customers

1. **Free licence-readiness retro-scan.** The ramp exports 90 days of payout and counterparty wallets. Provd
   returns Tron freeze exposure, OFAC and Kenyan-list hits, lookalikes and amount outliers. Each finding is
   mapped to the VASP Regulations clause it evidences, as an appendix for the licence application.
2. **30-day shadow pilot:** pre-release scoring alongside their current flow, signed records, exports for STR
   drafting, and local signals (SIM swap, reversals).
3. **Founder plan:** KES-priced, about $300 to $1,000 a month, locked for 12 months for the first five.
4. **Channels:**
   - the Africa Blockchain Festival, Nairobi, 15 to 17 Oct 2026;
   - the Virtual Assets Association of Kenya (about 50 members);
   - direct outreach to the named compliance leads in `research/vasp-compliance/targets.md`.
5. **Go or stop:** go if 3 or more firms ask for a demo or pilot within 3 weeks, stop if they're all covered and
   satisfied (`research/vasp-compliance/README.md`).

## What to build for this (in order)

1. **Retro-scan** (built: `python -m app.retroscan`, see `retro-scan-playbook.md`): a CSV of payout wallets in, a
   signed report out, with findings mapped to obligations. This is the sales tool.
2. **Evidence packs** (built: `GET /v1/evidence`, docs page "Compliance evidence packs"): coverage, exceptions, draft
   STRs and the full signed record set for any period, mapped to FATF or a jurisdiction profile.
3. ~~Kenyan targeted-sanctions and UN list screening~~: dropped. Those lists name people and companies (almost no
   wallet addresses), which is screened at KYC by vendors like Sumsub and Smile ID. Partner, don't rebuild.
4. **Bulk outcome and history import** (SIM swap, reversals, fraud), so local signals work from day one.
5. **Production hosting:** always-on, ideally in-region, with a data-processing agreement and data-residency
   answers for licensed firms.

## Risks to plan for

- **Kenya may restrict foreign stablecoins.** Licensed exchanges can't list stablecoins the CBK hasn't approved, and
  the CBK can restrict USDT and USDC
  ([TechCabal](https://techcabal.com/2026/07/29/kenya-crypto-rules-could-force-exchanges-to-delist-foreign-stablecoins/)).
  Keep the decision layer asset- and chain-neutral, so approved local stablecoins slot in.
- **Verified payment names replace raw addresses.** Mastercard Crypto Credential went live with Busha in Nigeria
  (Sep 2026)
  ([TechCabal](https://techcabal.com/2026/09/10/mastercard-and-busha-bring-trusted-and-simpler-digital-asset-transfers-to-nigeria/)).
  This weakens address poisoning as a lead story over time.
- **Incumbents moving down-market:** TRM, Hypernative, Webacy, MistTrack (x402 per-call pricing). Provd's defence
  is the local-signal combination, the evidence records and Kenya-specific compliance, not the list lookups.
- **Investors discount solo founders.** Paying licensed customers, an advisor with compliance credibility (a
  former FRC, CMA or bank AML officer) and an accelerator (Alliance DAO, DFS Lab, the Visa Africa FinTech
  Accelerator) offset it.

## Fundraising path

- **Now to December 2026:** 3 to 5 paying ramps and screened volume. Apply to Alliance DAO and DFS Lab.
- **Pre-seed target** in line with recent African comparables: $1.5M to $2.7M.
- **Likely investors**, based on recent African stablecoin deals: Alliance DAO, Galaxy Ventures, Framework,
  Hivemind, Blockchain Capital, DFS Lab. Strategic: Tether, SC Ventures, Visa and Mastercard programmes.
- **Metrics to report:** paying customers, screened volume in USD, findings per 1,000 checks, losses avoided
  (released vs. held outcomes), and time to integrate.

## Open items to verify

- The split of supervision between the CBK and the CMA in LN 134.
- Any Kenyan Travel Rule threshold.
- The FRC's 2-day STR wording, from the FRC directly.
- How well Chainalysis, TRM and Elliptic cover Kenya's domestic sanctions lists.
- Binance and Bybit P2P merchant-protection terms.
- AMLBot per-check pricing.
- Any African screening startups.
