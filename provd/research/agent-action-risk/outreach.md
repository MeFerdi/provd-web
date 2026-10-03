# Agent action risk — developer conversations

Goal: in 7–10 days, learn whether developers of on-chain agents (Solana first) (1) lose money on swaps
in ways a pre-trade check would catch, (2) already use something (Blockaid, GoPlus, RugCheck, Jupiter
strict list, their own filters), and (3) care about **signed, verifiable decision records**. Target 10
conversations; 3+ asking to try it = go.

## Where to find them (public channels only)

- GitHub: people who opened or commented on swap/slippage/honeypot/security issues in solana-agent-kit,
  elizaOS, coinbase/agentkit, goat-sdk (see `github.md` for the issue list). Reply on the issue or use the
  contact in their profile.
- X: builders posting agent trading demos or post-mortems; Solana/Eliza/AgentKit Discord and Telegram
  developer channels (ask in the open channel, don't cold-DM).
- Hackathon galleries: Colosseum Frontier/Cypherpunk agent projects; Base Batches agent teams.

## First message (under 80 words)

> Hi — I'm Ferdinand, a security engineer researching how on-chain agents decide whether a swap is safe
> (honeypots, thin liquidity, sandwiching). Not selling anything. Could I ask 3 quick questions about
> how your agent handles this today? I'll share the anonymised findings across ~10 agent teams.

## The 3 questions

1. Before your agent swaps, what does it check (if anything)? With what — Blockaid, GoPlus, RugCheck,
   Jupiter's strict list, your own rules?
2. Has your agent (or a user's) ever lost money on a swap — bad token, thin pool, sandwich, prompt
   injection? Roughly how much?
3. If every decision came with a signed record (inputs, signals, score, why) that you or a third party
   could verify later — would that matter to you, your users, funders or insurers? Why / why not?

## Full call (20 min)

- What the agent does, chains, volume per day, typical trade size, how fast it needs to decide (ms budget).
- Current pre-trade checks and what they miss; false positives that blocked good trades.
- Losses or near-misses; who absorbed them.
- Who asks them for accountability today (users, DAO, fund, insurer, auditor)? In what form?
- Reaction to: one API call returns score + reasons + recommended action + signed record. Dealbreakers?
- Would they pay? Per call, monthly, or not at all because Blockaid/GoPlus is "good enough"?

## Scoring

| Signal | Points |
|---|---|
| Agent moves real funds (not a demo) | 1 |
| Has lost money on a swap a pre-trade check could catch | 2 |
| Current tooling has a gap they can name | 2 |
| Someone already asks them for decision accountability/audit trail | 2 |
| Wants to try it / design partner | 3 |
| Names a price | 2 |

**Go:** 3+ teams at 6+ points, at least one where the *signed record* (not just the check) is the reason.
**Stop:** teams are satisfied with Blockaid/GoPlus, or nobody asks them for decision records.

## Log

| Date | Team/agent | Channel | Real funds | Current checks | Loss | Gap | Asked for records by | Wants to try | Price | Score |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
