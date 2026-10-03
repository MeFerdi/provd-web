# Trading-bot custody — validation kit

Goal: in 7–10 days, learn whether trading-bot teams feel key custody as a costly problem and would adopt a
"drain-proof" wallet kit. Target: 10–15 conversations, 3+ teams asking to see a prototype.

## Who to contact

Teams of the bots listed in `findings.md` (custody table), via their **public** channels only — official X
account DMs, the support/community Telegram they list, or the email on their site. Prioritise:

1. Custodial bots that have **had an incident** (they know the cost first-hand).
2. Custodial bots of similar size that **haven't** (they fear it).
3. One or two non-custodial/Turnkey/Privy bots (to learn why they chose it and what it cost them).

Don't message individuals' personal accounts or anyone who hasn't listed a contact channel.

## First message (Telegram / X DM) — keep it under 80 words

> Hi — I'm Ferdinand, a security engineer researching key custody in trading bots after the TradeWiz drain
> (20,933 wallets, Sep 30). I'm not selling anything yet. Could I ask you 3 quick questions about how you
> handle user keys and what a leak would cost you? Happy to share what I learn across the bots I talk to —
> anonymised, no names.

Variant for a bot that had an incident:

> Hi — I'm researching how trading bots handle user keys after leaks like yours on <date>. Not selling
> anything. Would you share, even roughly, what the incident cost you in refunds and lost users? In return
> I'll send you the anonymised comparison across ~15 bots when it's done.

Follow up once after 3 days. If no reply, move on.

## The 3 questions (if they'll only answer a few)

1. How are users' trading keys held today — your servers, a provider (Turnkey/Privy/…), or the user's wallet?
2. If those keys leaked tomorrow, what would it cost you — refunds, users lost, downtime?
3. If a kit let users keep funds in a wallet they own while your bot keeps a limited trading key —
   swaps only, spending caps, withdrawals only to the owner — with no added latency, would you try it?
   What would stop you?

## Full interview (20 min, if they agree to a call)

- Volume, users, fee model; how fast execution must be (ms budget).
- Current custody setup; who in the team can access keys; past incidents or near-misses.
- What security work is on their roadmap; what they've already evaluated (Turnkey, Privy, Swig, MPC).
- Cost of the last (or a hypothetical) leak: refunds, user churn, reputational damage.
- Reaction to the drain-proof design; dealbreakers (latency, integration time, UX, cost).
- Would they pay? Model that fits: per-wallet, % of fees, flat monthly. Rough amount.
- Would they be a design partner (free integration in exchange for feedback and a public case study)?

## Scoring each conversation

| Signal | Points |
|---|---|
| Replied at all | 1 |
| Shared custody setup honestly | 1 |
| Can put a number on a leak's cost | 2 |
| Said latency would be acceptable / not a blocker | 1 |
| Asked to see a prototype or join as design partner | 3 |
| Named a price they'd pay | 3 |

**Go:** 3+ teams at 6+ points. **Pivot/stop:** fewer than 2 teams above 3 points after 15 contacts.

## Log

| Date | Bot | Channel | Replied | Custody | Leak cost | Latency OK | Wants prototype | Price | Score | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
