# Outreach messages

One place for every message we send. The detailed kit for P2P desks and payout platforms (call script,
five-minute demo, objections, pilot terms, scoring, tracker) is in `../research/p2p-payouts/outreach.md`;
this file adds the other audiences and the sequences.

**How every message works:** one concrete thing they get for free, one small ask, no attachments in the
first message, signed with a name. One follow-up after 4 or 5 working days, then stop.

**Proof points we can use** (all measured or live):

- Every check returns in seconds with a score, the reasons, and a signed record timestamped on Bitcoin.
- Tron: 7,727 USDT addresses frozen by Tether, checked on every trade.
- Solana: 13.6% of active payers we sampled were targeted by lookalike-address dust within one day, a median
  of 5 minutes after a real payment (`research/solana-measurement`).
- Pricing: 300 free checks a month, then from $20 for 1,000.

---

## 1. Buyers

### 1a. P2P desks and merchants

Use the messages in `../research/p2p-payouts/outreach.md` (Telegram/WhatsApp Business, X, LinkedIn, email).
The offer: "Send me 20 wallets you traded with last month; I'll tell you which ones I would have held, and why."

### 1b. On- and off-ramps

**Email**

Subject: Screening wallets before you pay out, with a record your bank can check

> Hi <Name>,
>
> I'm Ferdinand, founder of Provd. We run a check before a ramp releases funds: the customer's wallet and the
> wallets it has dealt with, against the US Treasury (OFAC) sanctions list and the addresses Tether and Circle have
> frozen; how the amount compares with their history and yours; and SIM-swap or new-device signals if you already
> collect them. Each check comes back in seconds with the reasons, and every decision is signed and timestamped on
> Bitcoin, so when your bank partner asks how you screen before paying out, you can show them every check you ran.
>
> If useful, send me up to 50 wallets from last month's off-ramp orders and I'll return which I would have held
> and why. Public chain data only; nothing about your customers leaves your side.
>
> Would 20 minutes next week work?
>
> Ferdinand
> provd.tech

**LinkedIn note (300 characters or fewer)**

> Hi <Name>, I'm building pre-release checks for ramps: score the wallet and the amount before you pay out,
> with a signed record for compliance. Happy to run 50 of your recent wallets for free. 15 minutes of your
> view would help.

### 1e. Non-custodial escrows and contract-driven ramps

**Email**

Subject: The check before your escrow releases

> Hi <Name>,
>
> I'm Ferdinand, founder of Provd. In a non-custodial escrow, once the contract releases there's no freeze and no
> clawback, so the only check that counts is the one before. Provd is that check: your arbiter or relayer calls us
> before signing, and only signs when the decision says release. Each decision screens the destination against
> sanctions and issuer-frozen lists, catches lookalike (poisoned) addresses, uses your own dispute history, and comes
> back signed so you can show later why a release went ahead.
>
> If your contract releases by itself, Provd can sign a release attestation that the contract verifies on-chain
> before paying out (we publish a Solidity verifier). I'd value 20 minutes to see whether it fits your escrow.
>
> Ferdinand
> provd.tech/docs/non-custodial

### 1c. Payout platforms (remittance, payroll, marketplaces)

Use section "Messages for payout platforms" in `../research/p2p-payouts/outreach.md`. Mention monthly plans:
Payouts Starter from $300 a month for 25,000 checks, invoiced in USD.

### 1d. Solana payment and payout apps (lookalike-address check)

The check is live (provd.tech/check#lookalike). Lead with "Try a real case" on that page, then the design-partner ask.

**Design-partner email**

Subject: 13% of active Solana payers got lookalike-address dust within a day

> Hi <Name>,
>
> I'm Ferdinand, founder of Provd. We measured address poisoning on Solana: in a random sample of active wallets
> that pay others by hand, 13% received dust from a lookalike of someone they had just paid, within a day,
> typically 5 minutes after the real payment. Exchange payout wallets weren't targeted at all; people and teams
> who copy addresses are.
>
> We're building a check that runs before a payout leaves: does this destination look like an address you've
> paid before without being it? It uses your own payout history, so it catches what generic screening misses.
>
> I'm looking for two design partners to shape it. You'd get it free during the build and a say in how it works.
> Open to a 20-minute call?
>
> Ferdinand
> provd.tech · method and data: <link to the published note>

**X / Telegram (to a project's public account)**

> Hi, we measured Solana address poisoning: 13% of active payers in our sample got lookalike dust within a day,
> about 5 min after a real payment. Building a pre-payout check that compares the destination with your own
> payee history. Looking for 2 design partners. Interested?

---

## 2. Partners

See `partners.md` for who and why. Messages:

### 2a. Ecosystem and community (Superteam chapters, Solana and Tron ecosystem teams)

> Hi <Name>, I'm Ferdinand, building Provd in Kenya: pre-release risk checks for stablecoin payouts and P2P
> trades. We just published a measurement of address poisoning on Solana (13% of active payers targeted
> within a day). I'd love 15 minutes on two things: which payment teams in your network would benefit, and
> whether the work fits a grant or bounty. Write-up: <link>.

### 2b. Data and infrastructure providers (RPC, token data, analytics)

> Hi <Name>, Provd runs pre-release checks on stablecoin transfers (Tron live, Solana next) and we rely on
> <their product> for <what>. We publish our risk research openly with credit to data sources. Do you have a
> startup or research programme? We'd also be glad to share our poisoning dataset with your team.

### 2c. SIM-swap and device-trust providers

> Hi <Name>, Provd scores payouts and P2P trades before funds are released. Platforms already send us SIM-swap
> and device-change timestamps, and a recent SIM swap with a new payout destination is one of our strongest
> reject signals. We'd like to make your API the default source for our customers in <country>: they bring
> their own account with you, we read the result. Who's the right person to talk to about a referral or
> integration partnership?

### 2d. Industry associations (Kenya, Nigeria)

> Hi <Name>, I'm Ferdinand, founder of Provd, a Kenyan company building risk checks for stablecoin trades and
> payouts. We'd like to contribute to the association's work on fraud and consumer protection: we can share
> anonymised data on frozen-wallet exposure and address poisoning, and offer members free checks. Could we
> present at a members' session?

### 2e. Payment providers (Paystack and similar)

> Hi <Name>, Provd (Kenya) takes card and M-Pesa top-ups through Paystack Checkout. Our customers are P2P desks,
> ramps and payout platforms in Africa, several of whom also use Paystack. Is there a partner or startup
> programme we could join, and would a co-written note on fraud before payout be of interest?

---

## 3. Grant programmes and investors

### 3a. Short intro to a grant manager or accelerator

> Hi <Name>, I'm Ferdinand, founder of Provd. We run pre-release risk checks for stablecoin payouts; live on
> Tron with signed, Bitcoin-anchored decision records. On Solana we measured address poisoning (13% of active
> payers targeted within a day) and want to open-source a lookalike-destination detector plus the dataset,
> with a free public check. Applying for <programme>; could I get your view on fit before I submit?

### 3b. Investor update (monthly, 6 lines)

> **Provd, <month>**
> - Built: <one line>
> - Customers: <conversations> calls, <pilots> pilots, <paid> paying, <checks> checks scored
> - Learned: <one honest line>
> - Next month: <one line>
> - Ask: <one specific intro or help>
> - Metrics: <link>

---

## 4. Follow-ups and replies

**Follow-up (once, after 4 or 5 working days)**

> Hi <Name>, following up once. Here's what a result looks like: provd.tech/check. The offer stands if you'd
> like me to run your list. If the timing is wrong, no problem, and I won't keep writing.

**They said yes: booking**

> Great. Here are three times: <time 1>, <time 2>, <time 3> (EAT). If you send the wallet list beforehand
> (CSV or plain text), I'll bring the results to the call.

**After the wallet review**

> Results attached: <n> of <total> wallets I'd have held, <n> I'd have rejected, with the reason for each.
> If this matches what you've seen, the next step is a 30-day pilot on live trades in shadow mode: free,
> nothing changes in your flow, and we compare notes weekly.

**Not now**

> Understood, thanks for saying so. Mind if I check back in <month>? And if someone else in your network
> deals with reversals or payout fraud, I'd be grateful for an intro.

---

## 5. Tracking

Log every message in the tracker at the end of `../research/p2p-payouts/outreach.md` (date, name/business,
segment, country, channel, status, score, notes). Score each conversation with the table in the same file.
Review the tracker every Friday (see `marketing-system.md`, weekly rhythm).
