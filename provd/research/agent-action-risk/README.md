# Agent action risk — desk validation (2026-10-03)

Brief tested: "risk decision layer for agent-held capital" — a pre-swap check for Solana agents plus signed,
merkle-anchored decision records. Evidence: `github.md` (framework issues, plugin adoption, npm downloads),
`demand.md` (agent losses, demand for decision records, competitors). Developer interview kit: `outreach.md`.

## Findings

1. **The losses aren't swap-risk losses.** Verified agent losses 2024–2026 total ~$1.5M (Freysa, Grok/Bankr ×2,
   AIXBT, Lobstar Wilde, Owockibot, Bankr wallets). Every one was prompt injection, permission escalation, key or
   account compromise, or an amount bug. **None** was a honeypot, rug, sandwich or slippage loss that a pre-swap
   token/liquidity/MEV check would have stopped. Large "agent loss" figures on blogs are unsourced or misattributed.
2. **Developers don't report swap-risk pain.** Zero user-filed loss reports in solana-agent-kit, elizaOS, agentkit
   or goat. The pre-trade-check threads (e.g. agentkit #1168, 92 comments) are ~90% vendors pitching each other;
   maintainers haven't engaged.
3. **The check is a commodity nobody installs.** Jupiter Shield (free), RugCheck (built into Solana Agent Kit),
   GoPlus (free tier, AgentGuard free/open-source), Birdeye, OKX OnchainOS, Webacy, Blockaid (inside Privy and
   Bankr). Safety plugins get ~0.1–0.3% of their framework's downloads; only @goplus/agentguard has real usage
   (~2.6k/month).
4. **Frameworks build it themselves.** elizaOS ships a hash-chained wallet audit log, spend policies and a
   96-scenario Solana "Gauntlet" benchmark for honeypots, rugs, slippage and frontrunning.
5. **Signed decision records are a hypothesis.** No crypto buyer requires them. Real demand for tamper-evident
   agent logs exists in enterprise AI insurance (AIUC-1 / Lloyd's, Armilla), but those programmes don't cover
   crypto agents. The EU AI Act and MiCA don't create the requirement for trading agents. ERC-8004's validation
   registry: ~3 requests in 30 days.
6. **The frameworks themselves are cooling.** solana-agent-kit is stagnant (last release July 2025, ~4.6k
   downloads/month); elizaOS core downloads fell from 163k (Apr 2026) to 44k (Sep).

## Verdict

**No-go as briefed.** The wedge (pre-swap token/liquidity/MEV check) solves a loss that isn't happening, in a
market full of free tools that agent developers mostly don't install. The proof layer has no paying buyer yet.

The only opening found is narrow: a combined pre-execution gate (intent vs simulated effect, amount sanity, new
recipient, then token/route risk) that writes a signed, hash-chained record, sold to agent *platforms* or vault
operators who must show "evidence of control" to insurers or depositors. Do not build it until one insurer or
allocator says in writing that they would require it or price it in.
