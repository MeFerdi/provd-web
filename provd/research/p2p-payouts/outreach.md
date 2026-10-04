# Outreach kit: P2P desks and payout platforms

**Goal:** 15 conversations in 3 weeks (10 P2P desks or ramps, 5 payout platforms) and 3 pilots running.

**Go:** 3 or more platforms send real wallets through the API in a pilot, and at least one asks what it
costs after the pilot. **Stop and rethink:** nobody can name a loss from reversals, fake confirmations or
bad counterparties in the last 6 months, or everyone who has the problem says Binance's own checks cover it.

**The hook is free, concrete work, not a pitch:** "Send me 20 wallets you traded with last month. I'll run
them and send back which ones I would have held, and why." It costs them two minutes, uses only public
chain data, and the answer is about their own business.

## Rules

- Public, professional channels only: company emails, LinkedIn, public Telegram or X accounts that
  advertise the business. Never personal numbers found elsewhere.
- Don't approach merchants through exchange P2P order chats. That breaks the exchanges' terms and burns
  the account.
- One message plus one follow-up. No blasts, no bought lists.
- Only claim what is live: USDT on Tron, Tether's frozen list, your own outcomes, payouts and OTC scoring,
  signed records anchored to Bitcoin. Stellar, Solana and EVM are not live yet.
- Never publish or forward which named business a flagged wallet belongs to.

## Who

| Segment | Who they are | Where to find them | Who to talk to |
|---|---|---|---|
| P2P merchants | Verified merchants and desks trading USDT for local currency on exchange P2P markets and in Telegram groups | Their public Telegram channels, X accounts and websites; local crypto communities and meetups | Owner or operations lead |
| OTC desks | Desks settling larger USDT trades against bank or mobile money | Websites, LinkedIn, crypto events | Head of operations or risk |
| On/off-ramps | Apps converting local money to stablecoins and back | Websites, LinkedIn, app stores, `research/vasp-compliance/targets.md` | Head of risk, compliance, or ops |
| Payout platforms | Remittance, payroll and marketplaces paying out in stablecoins or into local rails | Websites, LinkedIn, fintech and stablecoin events | Head of risk or payments, then a founder |

Start where trust is easiest: Kenya and Nigeria (local context, M-Pesa and bank rails), then one or two of
Brazil (Pix), India (UPI), the Philippines (GCash) or Türkiye through warm intros. Log every contact in the
tracker at the bottom.

## Messages for P2P desks and ramps

### Telegram or WhatsApp Business (only to a number or handle the business advertises)

> Hi, I'm Ferdinand. I build risk checks for USDT trades in Kenya. Quick offer, no cost: send me 20 wallet
> addresses you traded with last month and I'll tell you which ones I would have held before releasing,
> and why. It only uses public Tron data. Interested?

### X direct message

> Hi, I build pre-release checks for P2P USDT trades (Tron). Free offer: send 20 wallets you dealt with
> recently and I'll send back which I'd have held and why. Public chain data only. Want to try?

### LinkedIn connection note (300 characters or fewer)

> Hi <Name>, I'm building risk checks that run before a P2P desk or ramp releases USDT. I'd like to run
> 20 of your recent counterparty wallets for free and show you what I'd have held. 15 minutes of your view
> would help me a lot.

### Email

Subject: Which of last month's wallets would you have held?

> Hi <Name>,
>
> I'm Ferdinand, a security engineer in Kenya. I'm building Provd, a check that runs before a P2P desk or
> ramp releases USDT: it scores the counterparty wallet, explains the score, and keeps a signed record of
> the decision.
>
> A concrete offer: send me up to 20 wallet addresses you traded with last month. I'll send back which
> ones I would have held and the reason for each (for example, direct trades with wallets Tether has
> frozen or that are on the US sanctions list). It uses only public Tron data and takes you two minutes.
>
> You can also try any wallet yourself here: https://provd.tech/check
>
> If it's useful, I'd value 15 minutes on how you decide when to release today.
>
> Ferdinand

## Messages for payout platforms

### LinkedIn connection note

> Hi <Name>, I'm building pre-release risk checks for stablecoin payouts: counterparty wallet, SIM-swap
> and amount signals, with a signed record per decision. I'd value 15 minutes on how you decide a payout
> is safe to send today.

### Email

Subject: Checking a payout before it leaves

> Hi <Name>,
>
> I'm Ferdinand, founder of Provd. We score a payout before it's sent: the receiving wallet's on-chain
> history (including Tether's frozen list), how this amount compares with the recipient's history and
> yours, rapid pass-through, and SIM-swap or new-device signals if you already have them. Every decision
> comes back in seconds with reasons and a signed record you can show an auditor later.
>
> Two ways to look at it:
>
> 1. Send me up to 50 recent payout wallets and I'll return which I would have held and why.
> 2. A 30-day pilot on your live payouts, free, in shadow mode (we score, you don't change anything).
>
> Would 20 minutes next week work to see if this fits how you review payouts today?
>
> Ferdinand
> https://provd.tech

### Follow-up (once, after 4 or 5 working days)

> Hi <Name>, following up once. I ran a few public wallets to show what a result looks like:
> https://provd.tech/check. The offer stands if you'd like me to run your own list. If the timing is
> wrong, no problem, and I won't keep writing.

## The first conversation (20 minutes)

Listen first. Don't demo until question 4.

**P2P desks and ramps**
1. Walk me through the last trade that went wrong. What happened, and what did it cost?
2. How do you decide today that it's safe to release? Who decides, and how long does it take?
3. How often do you see reversals, fake payment confirmations, or a counterparty coming back under a new
   account? Roughly how much a month?
4. (Show the free review of their wallets, or run two wallets at /check.) Would this have changed any of
   those decisions?
5. If this sat in your release flow, what would it need to do for you to pay for it?

**Payout platforms**
1. How do you decide a payout is safe to send? What's checked automatically, what's manual?
2. What did your last payout fraud or account-takeover case look like?
3. What do you already use (KYT vendor, device trust, SIM-swap API)? What does it miss?
4. Who has to approve a new risk vendor, and what do they need to see?
5. Would a 30-day shadow pilot be possible? What would make it a success?

## Five-minute demo

1. Open https://provd.tech/check and run the frozen wallet example: score 1000, reject, and the reason.
2. Run the exposed wallet example: 540, hold, because it traded directly with 3 frozen wallets.
3. Show the same thing through the API with the quickstart request, plus `account_signals` for a
   SIM swap 3 hours ago and a payout destination added 1 hour ago: the decision moves to reject.
4. Open https://provd.tech/verify, click "Try an example", and show that the record checks out without
   trusting Provd.
5. Pricing: 300 free checks a month, then from $20 for 1,000. Payout plans from $300 a month.

## Objections

| They say | Answer |
|---|---|
| "Binance already protects P2P trades." | The exchange checks its own users. It doesn't stop a buyer reversing M-Pesa after you release, and it doesn't cover your own Telegram or OTC trades. Provd runs on every trade you make, wherever it happens. |
| "We use Chainalysis or TRM." | Good for screening. Provd adds what they don't see: your own reversal history, amount patterns, SIM-swap signals, and a release decision per trade. Use both. |
| "We can't share customer data." | Wallet addresses only. Phone numbers are hashed on your side before they reach us. Your outcomes are never pooled with other platforms. |
| "What if you're wrong?" | Every score lists the signals behind it, so your team can overrule it. The pilot runs in shadow mode first. |
| "Too expensive." | 300 checks a month are free. 1,000 checks cost $20. One avoided reversal on a $500 trade pays for 25,000 checks. |

## Pilot offer

- 30 days, up to 10,000 free checks, shadow mode for the first two weeks.
- They report outcomes (completed, reversed, fraud confirmed) through `POST /v1/outcomes`.
- A weekly 15-minute review: what Provd held, what turned out bad, what it missed.
- At the end: their numbers (losses Provd would have prevented versus false holds) and a price.

## Scoring each conversation

| Signal | Points |
|---|---|
| Replied or sent wallets for review | 1 |
| Described a real loss in the last 6 months | 2 |
| Can put a number on monthly losses or hours spent reviewing | 2 |
| Agreed to a pilot | 3 |
| Asked about price or named a budget | 2 |
| Introduced someone else | 1 |

Five points or more is a strong lead. Follow up within 24 hours.

## Tracker

| Date | Name / business | Segment | Country | Channel | Status | Score | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | sent / replied / call / pilot / paid / no | | |
