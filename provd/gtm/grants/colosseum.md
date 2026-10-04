# Colosseum hackathon: plan and submission draft

**Event:** Crypto World's Fair, Colosseum's Fall 2026 hackathon, **14 September to 12 October 2026**
(checked on colosseum.com on 2026-10-03). Global, online, judged by the Colosseum team and industry leaders.
Winners get non-dilutive prizes; select winners join the accelerator: $250,000 pre-seed, 12 weeks, two weeks
in San Francisco. Winners are chosen at the end of November; the cohort runs January to March.

**Eligibility:** open to all chains; every submission is eligible for prizes, with dedicated tracks for
several ecosystems. Provd's live Tron product qualifies as it is.

**Submission requirements** (fields, video length, repository access): read them on the hackathon platform
after registering **[verify]**. Plan for the usual set: project description, a short pitch video, a
technical demo video, and a code repository the judges can open.

## Shipped for the submission (2026-10-04)

- Solana adapter (USDC, USDT, SOL; associated token accounts derived locally), Solana frozen-account sync.
- `lookalike_destination` signal (Tron and Solana) and the free lookalike check (API + /check page).
- Release attestations: Provd signs an EIP-712 release that an escrow contract verifies on-chain; Solidity
  verifier + example escrow, end-to-end tested on a local chain (tampering, other escrows, wrong keys, replays and
  expiry all rejected).
- Live demo on mainnet data: a wallet received 17,950.70 USDT from `EKYWxPNq…vJKC` and, the same minute, dust from
  the lookalike `EKYWHE68…vJKC`. Provd: lookalike, critical. A payout of 16,121.97 USDC to the copy
  `85LZbPfx…rUQZ` scores 1000 (reject: lookalike + dust sender); to the real `85LZNbzX…rUQZ`, 0 (release).

## Strategy

- **Submit the real product, not a hack.** Colosseum evaluates founders for investment. A live product with
  pricing, a public scanner, signed records and first conversations beats a weekend prototype.
- **Add one Solana piece in the remaining days:** the lookalike-destination check, with the measurement as
  the "why". It shows we can extend to Solana and fits the Solana-focused tracks.
- **Lead with evidence:** 13.6% of sampled active Solana payers were targeted by lookalike dust within about
  a day; Tether has frozen 7,700+ Tron addresses we check on every trade.

## Nine-day plan (3 to 12 October)

| Day | Work |
|---|---|
| 1 | Register; read the submission requirements; create the public repo for the open detector |
| 2 to 4 | Solana adapter (address validation, history via Helius or Alchemy) and the lookalike signal: destination vs the platform's past payees, bot-created-minutes-after-payment check |
| 5 | Public Solana check on provd.tech/check; publish the poisoning measurement note |
| 6 | Send 20 outreach messages; aim for 2 conversations to mention in the video |
| 7 | Record the demo video; write the submission |
| 8 | Record the pitch video; ask two people to review |
| 9 | Submit with a day to spare (deadline 12 October) |

If the Solana piece slips, submit on day 9 with the Tron product and the measurement; don't miss the deadline
for a feature.

## Submission text (draft)

**Name:** Provd

**Tagline:** Score money movement before it's released.

**Short description (about 50 words):**
Provd checks a stablecoin payout or P2P trade before the funds leave: the counterparty's on-chain history,
the platform's own outcomes, amount patterns and account-takeover signals. Every check returns a score,
the reasons, and a signed record timestamped on Bitcoin. Live on USDT (Tron); lookalike-address detection
on Solana.

**Problem:**
Platforms that move stablecoins against local payments (P2P desks, ramps, payout apps) release funds in
seconds and find out later: reversed mobile-money payments, fake confirmations, SIM-swap takeovers, and on
Solana, address poisoning. We measured it: 13.6% of sampled active Solana payers received lookalike-address
dust within about a day, a median of 5 minutes after a real payment.

**What we built:**
- A pre-release scoring API for P2P trades, ramps, payouts and OTC settlements, with an explanation per signal.
- A public counterparty check (provd.tech/check) and an API reference generated from the spec.
- Signed decision records sealed into Merkle batches and anchored to Bitcoin, verifiable in the browser
  (provd.tech/verify) without trusting us.
- Pay-as-you-go billing: 300 free checks a month, bundles from $20, card, M-Pesa and USDT top-ups.
- On Solana: USDC/USDT checks with Circle's and Tether's frozen accounts, and **lookalike-destination detection**:
  a payout to an address that imitates one of your payees is rejected before it leaves, and addresses that only
  send dust are flagged. Free public version at provd.tech/check#lookalike and `POST /v1/lookalike`.

**Why now / why us:**
Stablecoins are becoming the dollar rail for emerging markets, and the risk sits at the moment of release.
We're building from Kenya, where P2P trading against M-Pesa is everyday, and each platform's own history
makes the check better without pooling anyone's data.

**Business model:** usage-based (from $0.007 to $0.02 per check) and monthly plans for payout platforms
(from $300 a month).

**Traction:** `<conversations, pilots, checks scored, at submission time>`

**Links:** provd.tech · provd.tech/check · provd.tech/verify · `<public repo>` · `<pitch video>` · `<demo video>`

## Pitch video script (about 2 to 3 minutes)

1. **Hook (15 s):** "A P2P desk in Nairobi releases 500 USDT because an M-Pesa message says the buyer paid.
   Two hours later the payment is reversed. The USDT is gone."
2. **Problem (30 s):** release first, find out later; reversals, fake confirmations, SIM swaps; on Solana,
   address poisoning (the 13.6% number, 5 minutes).
3. **Product (45 s):** one API call before release; score, reasons, recommended action; a signed record
   anyone can verify.
4. **Demo glimpse (30 s):** the frozen wallet (1000, reject), the exposed wallet (540, hold), /verify passing.
5. **Business (20 s):** pay as you go from $20; plans for payout platforms; who's paying or piloting.
6. **Team and ask (20 s):** who you are, why you, what the accelerator would unlock.

## Demo video script (about 3 minutes)

1. provd.tech/check: frozen wallet, then exposed wallet; read the reasons aloud.
2. API: the quickstart request for a P2P trade; then a payout with a SIM swap 3 hours ago and a new
   destination, which moves to reject.
3. `GET /v1/decisions/{id}`, then provd.tech/verify: hash, signature and Merkle checks pass; the Bitcoin
   anchor status.
4. Solana: the lookalike check flagging a poisoned destination against a payee list.
5. Pricing page and the 402 response when the free checks run out.
