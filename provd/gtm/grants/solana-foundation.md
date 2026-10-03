# Solana Foundation: convertible grant application (draft)

**Programme:** Solana Foundation Funding, milestone-based **convertible grant** (public good with a
commercial component). Apply through the form linked at https://solana.org/grants-funding. Reviews are
rolling (about 1 week), with a decision about 3 weeks later.

**What the Foundation looks for** (from their guidelines): a public good (significant open-source
contribution or a meaningful free community offering), open source, a clear answer to "why Solana", and
a clear use of funds with measurable milestones.

Fill-ins are marked `<...>`. Amounts are a proposal; adjust before submitting.

---

## Project name

Provd: open lookalike-address detection for Solana payouts

## One-line summary

An open-source detector, an open dataset and a free public check that stop payouts and P2P trades on Solana
from being sent to address-poisoning lookalikes, built by the team behind Provd's live pre-release risk checks
for stablecoin money movement.

## Problem

Address poisoning is cheap on Solana: a bot watches payments, generates an address that shares the first and
last characters of a real payee, and sends the payer a tiny amount from it so the lookalike sits in their
history. The next time someone copies an address, funds go to the attacker.

We measured it on mainnet (method, scripts and data: `research/solana-measurement`):

- Of 147 randomly sampled active wallets that had just received a USDC/USDT withdrawal, **20 (13.6%, 95% CI
  9% to 20%) were targeted within about a day**; 19 of them with a lookalike of someone they had just paid.
- The first dust arrives a **median of 5 minutes** after the real payment, often within 6 seconds: it is
  automated.
- 84 dust transfers from 37 lookalike addresses, using real USDC (43), real USDT (30) and SOL (11).
- High-volume exchange payout wallets saw **zero** attempts in 3,810 transactions. Attackers target people and
  teams who copy addresses by hand: P2P merchants, payout operations, small businesses.

Wallet-level warnings help end users. Nothing protects a **platform's payout flow**, where an operator pastes
an address into a batch, and nothing publishes open data on the attack's scale and losses on Solana.

## What we will build (the public good)

1. **An open dataset and report** on address poisoning on Solana: 90 days of attempts, the lookalike
   addresses, funding patterns of the bots, and measured losses (payments later sent to lookalikes).
   Published under an open licence with the scripts to reproduce it.
2. **An open-source detector** (TypeScript and Python packages, MIT licence): given a destination and a list
   of past payees, return whether the destination imitates a payee, how closely, and whether it shows bot
   behaviour (created minutes after a real payment, funded by known poisoning wallets, only ever sent dust).
3. **A free public check** at provd.tech/check for any Solana address: "has this address been used for
   poisoning?" and "does it imitate one of these payees?", plus a free API tier.

## Commercial component (why convertible)

Provd sells pre-release risk checks to P2P desks, ramps and payout platforms, pay as you go (300 free checks a
month, bundles from $20) and monthly plans for payout platforms. The Solana lookalike check becomes a signal in
the paid product, combined with each platform's own payout history and outcomes. The detector, dataset and
public check stay open and free.

## Why Solana

- Solana is a primary rail for stablecoin payouts and remittances to emerging markets, the flows Provd serves;
  near-zero fees make poisoning nearly free to run at scale, so the problem is sharper here than elsewhere.
- Per-transaction speed means a platform can afford a pre-release check inside its payout flow without
  slowing payouts down.
- The detection relies on Solana's account model (token accounts, owners, fast finality) and on Solana RPC data;
  the dataset is Solana-specific.

## Traction and team

- **Live product:** pre-release risk checks for USDT on Tron (P2P trades, ramps, payouts, OTC): scoring engine,
  Tether frozen-address list (7,700+ addresses), signed decision records anchored to Bitcoin, pay-as-you-go
  billing with card, M-Pesa and USDT top-ups.
- **Team:** Ferdinand, founder, security engineer based in Kenya. `<one or two lines on background>`
- **Customers:** `<pilots and conversations at time of submission>`

## Milestones and budget (proposal: USD 30,000)

| # | Milestone | Deliverables | Timing | Amount |
|---|---|---|---|---|
| 1 | Measure | 90-day poisoning dataset (attempts, lookalikes, bot funding, losses), report, reproducible scripts, open licence | Weeks 1 to 4 | $8,000 |
| 2 | Detect | Open-source detector (TypeScript + Python, tests, docs); free public Solana check on provd.tech; free API tier | Weeks 5 to 10 | $12,000 |
| 3 | Adopt | Detector running in shadow mode in 3 Solana payment or payout apps; public results (attempts caught, false-positive rate) | Weeks 11 to 16 | $10,000 |

**Use of funds:** engineering time (about 70%), Solana RPC and data costs for the 90-day study and the free
public check (about 15%), security review of the detector and the public endpoint (about 10%), community and
documentation (about 5%).

**Success measures:** dataset published and cited; detector installs; 3 apps integrated; attempts flagged
before release; false-positive rate under 1% on design-partner data.

## Open source

Detector packages, dataset, measurement scripts and report under MIT / CC BY 4.0 in a public repository
`<github.com/...>`. Provd's scoring engine and billing remain proprietary.

## Before submitting

- [ ] Get a Helius or Alchemy key and run a 7-day pilot of the loss measurement so milestone 1 is credible.
- [ ] Publish the current measurement as a short public note and link it.
- [ ] Create the public repository for the detector (even if empty with a README and licence).
- [ ] Line up at least one Solana app as a named design partner (`../outreach.md` 1d).
- [ ] Fill in the team background and current traction.
