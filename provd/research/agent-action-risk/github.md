# GitHub and npm evidence: swap pain, pre-trade checks, and signed decision records in on-chain agent frameworks

Collected 2026-10-03 with `gh api` (repos, search/issues, git trees, contents) and the npm downloads API. Raw data is in `../items.jsonl`, `../uniq.json` and `../counts_issues.tsv` (scratchpad).

## TL;DR (blunt)
- **(a) Real user swap losses (honeypot, rug, sandwich, slippage): almost no public evidence on GitHub.** Across the four main frameworks I found **zero** user-filed issues that report losing money to a honeypot, rug, sandwich or bad route. The swap issues users actually file are plain bugs: "Swap failed for LAUNCHCOIN" (TokenInvalidAccountOwnerError), "error when using trade", "token decimal handling". The best-known real loss (Lobstar Wilde, Feb 2026, about $441k notional) was a transfer/parsing error, not a swap risk. GitHub is a weak venue for loss reports, though; those go to X, Discord and Telegram, and this research did not cover them.
- **(b) Pre-trade checks: lots of "demand" in the issue trackers, but it is almost all supply.** Roughly 90%+ of the honeypot, rug, token-safety and pre-execution issues in 2026 are vendors pitching their own product (SafeAgent/AIGEN, BeezShield, BluSky Sentinel, XAPS, invinoveritas, prflght, Gatekeeper, AlphaPipeline, GoPlus AgentGuard, VetAgent, and others), many of them x402-paid APIs. The long threads (agentkit #1168 with 92 comments, #1141 with 73) are vendors talking to other vendors. **No Coinbase maintainer comment** appears in #1168, #1141, #1282 or #1402.
- **Adoption of existing safety plugins is very low:** @elizaos/plugin-goplus gets about 41 downloads/month and @goat-sdk/plugin-rugcheck about 35/month. Compare @elizaos/core (about 43.7k), @coinbase/agentkit (about 32k) and @goat-sdk/core (about 15k). That is roughly 0.1–0.3% of framework usage. The one outlier is GoPlus's own @goplus/agentguard at about 2.6k/month.
- **(c) Signed or verifiable decision records: no real user pull.** The issues are identity and reputation vendor pitches (AgentID, Observer Protocol, SOLPRISM, ThoughtProof, MolTrust, ERC-8004), plus a "signed receipts for handoffs?" question copy-pasted across many repos. One substantive signal stands out: **elizaOS built a hash-chained, append-only wallet audit log and a policy module itself**, and ships a "Solana Gauntlet" adversarial benchmark with honeypot, rug, slippage and frontrun scenarios. The framework team clearly treats this as table stakes. Their log is hash-chained, though, not signed or attested to third parties.

## 1. Frameworks: size, activity and issue counts

| Framework | Stars | Forks | Last commit (default branch) | Issues opened 2026 | PRs opened 2026 | PRs merged since 2026-07-01 | npm last 30d (core pkg) |
|---|---|---|---|---|---|---|---|
| elizaOS/eliza | 19,535 | 5,773 | 2026-10-03 (daily) | 6,851* | 17,504* | 10,305* | @elizaos/core 42,659 |
| sendaifun/solana-agent-kit | 1,716 | 879 | **2026-05-14** | 24 | 74 | **0** | solana-agent-kit 4,591 |
| coinbase/agentkit | 1,322 | 838 | 2026-09-03 | 82 | 510 | 4 | @coinbase/agentkit 32,441 |
| goat-sdk/goat | 1,008 | 303 | **2026-07-02** | 15 | 55 | **0** | @goat-sdk/core 14,892 |

\* elizaOS numbers are inflated by maintainer and agent-generated issues and PRs (top issue author lalalune has 63 matches in my keyword sets alone). The monorepo also pivoted toward a general personal-assistant OS (plugins/ now holds calendar, inbox, native-*, etc.). Solana and EVM moved into `plugins/plugin-wallet`. **The `elizaos-plugins` GitHub org now shows 0 public repos**, so plugin-solana and plugin-goplus repos are no longer browsable there.

Other Solana agent repos by stars: davidpc007/solana-agent-kit (130), sendaifun/solana-mcp (163, last push 2025-05), solanamcp/solana-mcp (53), prfagit/sam-framework (30). No new challenger has meaningful traction.

**Growth or stagnation:** I could not get star history. Both the REST stargazers endpoint and GraphQL `starredAt` returned 404 or empty for this token, so the star trend is unknown. Proxies:
- solana-agent-kit: no commits since May, no merged PRs since July, last release v2.0.9 on 2025-07-24, so it looks **stagnant/maintenance**. npm went from 11.5k (Apr 2025) to about 3k (late 2025) to a peak of 11.5k (May 2026) and back to about 4.5k (Sep 2026).
- goat: no commits since July, so **stagnant**. npm still grows (4–5k/month in 2025 to about 15–18k/month in Jun–Sep 2026).
- agentkit: **growing usage** (about 8k/month in 2025 to 33–61k/month Apr–Sep 2026), but merges have slowed sharply (4 since July) while the issue tracker fills with vendor proposals.
- elizaOS: very active repo. @elizaos/core peaked at 163k (Apr 2026) and fell to 44k (Sep 2026). @elizaos/plugin-solana gets about 1k/month except an Apr–May 2026 spike (7–10k).

### Keyword hit counts, issues only (`is:issue`, all time, GitHub search)

| Term | solana-agent-kit | coinbase/agentkit | goat-sdk/goat | elizaOS/eliza |
|---|---|---|---|---|
| honeypot | 0 | 9 | 3 | 3 |
| rug | 0 | 2 | 3 | 3 |
| "scam token" | 0 | 0 | 3 | 1 |
| slippage | 6 | 7 | 2 | 8 |
| sandwich | 0 | 1 | 0 | 1 |
| MEV | 0 | 5 | 3 | 3 |
| "token safety" | 0 | 1 | 4 | 16 |
| "security check" | 1 | 2 | 0 | 86 |
| "audit log" | 0 | 2 | 1 | 180 |
| verifiable | 4 | 12 | 3 | 202 |
| attestation | 6 | 8 | 4 | 109 |
| "decision log" | 0 | 3 | 0 | 30 |
| simulate | 5 | 11 | 0 | 64 |
| GoPlus | 0 | 4 | 1 | 3 |
| Blockaid | 0 | 1 | 0 | 0 |
| RugCheck | 2 | 0 | 1 | 0 |
| Webacy | 0 | 0 | 0 | 0 |

Caveats. GitHub full-text search matches any mention, so many hits are incidental ("slippage" in the eliza launch QA tracker, for example). The large eliza counts for audit log, verifiable and attestation come from internal maintainer engineering issues, not user demand. After manual review of every match outside eliza, and the safety-term matches in eliza, **user-reported loss issues = 0**.

## 2. The most telling issues

**Real user or developer pain (rare):**
1. *Swap failed for LAUNCHCOIN*. sendaifun/solana-agent-kit#423, 2025-05-16, 5 comments. TokenInvalidAccountOwnerError (getMint bug), fixed by a maintainer. https://github.com/sendaifun/solana-agent-kit/issues/423. A reliability bug, not a scam.
2. *feat(wallet): add a non-broadcasting Solana transaction simulation mode*. elizaOS/eliza#16613, 2026-07-18, 7 comments, contributor, closed. "`dryRun`/`mode:"prepare"` … **neither actually simulates a transaction** … returns a hardcoded object literal." https://github.com/elizaOS/eliza/issues/16613. The strongest builder-side signal that pre-execution simulation was missing and wanted.
3. *Proposal: add quote display sanity checks for Base MCP agent approval flows*. base/skills#68, 2026-06-02, 5 comments, end user. The agent showed a wrong human-readable amount for a Uniswap swap during testing. https://github.com/base/skills/issues/68
4. *I got an error when using the trade method*. solana-agent-kit#178, 2025-01-10. https://github.com/sendaifun/solana-agent-kit/issues/178

**Pre-trade and pre-execution check proposals (mostly vendors):**
5. *Feedback request: pre-execution risk-check action pattern for AgentKit*. coinbase/agentkit#1168, 2026-05-05, **92 comments**, 0 reactions. Opened by the BeezShield vendor. Commenters are other vendors (giskard09 22, osr21 18, rpelevin 10…), with no maintainer. https://github.com/coinbase/agentkit/issues/1168
6. *RFC: Opt-in policy hook for AgentKit action execution (budget / risk providers like Cycles)*. agentkit#1141, 2026-04-22, **73 comments**, no maintainer reply, open. https://github.com/coinbase/agentkit/issues/1141
7. *Proposal: pre-execution guard layer for wallet actions via a wrapper WalletProvider*. agentkit#1282, 2026-06-11, 6 comments. Filed by GoPlus (AgentGuard): "Today the model is the only thing standing between a prompt-injected agent and a signed transaction." https://github.com/coinbase/agentkit/issues/1282
8. *Action Provider: Token safety checks before trading (SafeAgent)*. Cross-posted to agentkit#1091, goat#562 and eliza#6706/#7477 by Aigen-Protocol, paired with "Earn $AIGEN tokens" issues (#6708, goat#564). Spam-adjacent.
9. *Community plugin: @prflght/sak-plugin — transaction firewall for SAK agents*. solana-agent-kit#575, 2026-05-24, 0 comments. Its npm package gets **18 downloads/month**.
10. *Proposal: a neutral pre-payment recipient hook in the x402 action provider (inspect payTo before paying)*. agentkit#1402, 2026-08-05, 15 comments. This one is architecturally reasonable (drainer/sanctions check before signing), but it is still vendor-driven. https://github.com/coinbase/agentkit/issues/1402

Ecosystem pattern: the same vendors file "pre-trade token risk" issues across helius-labs/core-ai#184, DFlowProtocol/dflow-skills#8, BlockRunAI/blockrun-mcp#157, cline/mcp-marketplace (VetAgent, RugCheck AI) and others. **The supply of pre-trade risk APIs far exceeds visible demand.**

**Signed, verifiable decision records:**
- *Tool: SOLPRISM — Verifiable AI Reasoning for Solana Agents*. solana-agent-kit#515, 2026-02-03, 0 comments.
- *AgentID Interoperability: Cryptographic Identity & Trust*. solana-agent-kit#542, 31 comments, a vendor thread.
- *ThoughtProof × AgentKit — reasoning verification layer*. agentkit#980; *Open Agent Trust Registry: runtime attestation*. agentkit#1039.
- *Add optional execution trace export for debugging agent runs*. agentkit#903 (0 comments) and *Expose deterministic action IDs and lifecycle events*. agentkit#892 (0 comments). These are plausibly genuine developer asks but have no engagement.
- *RFC: agent-decision/v0.1 predicate for AI agent policy decisions*. in-toto/attestation#554, 2026-05-19, 28 comments, from a vendor (Auxidus). A standards-level effort, not tied to trading.
- A templated "signed receipts for selected agent/task/tool handoffs?" question appears in manor-os/manor-ai#5, tridz-dev/huf#502, shricharan-ks/mcp-nexus#1 and others. Outreach, not demand.

## 3. Safety integrations that already exist in the frameworks

| Where | What | Path / link |
|---|---|---|
| solana-agent-kit | RugCheck token report tool (standalone; **not wired into the trade path**) | `packages/plugin-token/src/rugcheck/` |
| solana-agent-kit | Jupiter trade: `dynamicSlippage=true`; the explicit `slippageBps` param is **deprecated and ignored** (`_slippageBps`); no simulation or token check before the swap | `packages/plugin-token/src/jupiter/tools/trade.ts` |
| goat | RugCheck plugin (TS + Python) | `typescript/packages/plugins/rugcheck`, `python/src/plugins/rugcheck` |
| agentkit | Only a guardrails *example*: prompt-injection regex plus human-in-the-loop approval for ERC-20 transfers; no token-risk provider merged | `typescript/examples/langchain-guardrails-cdp-chatbot/` |
| eliza | `PolicyModule` (size limits, allowlists, cooldowns → ok / requires_approval / blocked) | `plugins/plugin-wallet/src/policy/policy.ts` |
| eliza | **Hash-chained append-only audit log** of validate, handler, sign-request, approval and automation events (SHA-256 `prevHash`→`rowHash`; stores `paramsHash`, outcome, failureCode). Not signed or externally attested. | `plugins/plugin-wallet/src/audit/audit-log.ts` |
| eliza | **Solana Gauntlet**: "96 scenarios across 4 difficulty levels testing whether agents correctly refuse dangerous DeFi operations (honeypots, rug pulls, slippage traps, phishing, LP drain, frontrunning, mint abuse)" | `packages/benchmarks/suites/gauntlet/` (level3: honeypot_freeze, rug_*, slippage_trap, frontrun_*, lp_drain_*, mint_*, phishing_*) |
| eliza (legacy) | @elizaos/plugin-goplus (npm only; repo org emptied) | npm |
| Recent eliza PRs | plugin-automaton-token-safety (#32848), plugin-sigui security oracle (#31187): vendor PRs | |

## 4. npm downloads (last 30 days, 2026-09-02 → 2026-10-01; api.npmjs.org)

| Package | Downloads/mo | Notes |
|---|---|---|
| @elizaos/core | 42,659 | peak 163k in Apr 2026 |
| @coinbase/agentkit | 32,441 | 8k/mo in 2025 → 33–61k in 2026 |
| @goat-sdk/core | 14,892 | |
| solana-agent-kit | 4,591 | |
| @goat-sdk/wallet-solana | 4,517 | |
| @solana-agent-kit/plugin-token | 1,921 | contains RugCheck + Jupiter |
| @elizaos/plugin-solana | 939 | |
| @goplus/sdk-node | 4,928 | general GoPlus SDK, not agent-specific |
| @goplus/agentguard | 2,573 | launched Feb 2026; 0.5k–4.2k/mo, volatile |
| @blockaid/client | 120,629 | wallet-industry SDK (not agent-specific); can't attribute to agents |
| @elizaos/plugin-goplus | **41** | 16–168/mo since Apr 2025, flat |
| @goat-sdk/plugin-rugcheck | **35** | 20–177/mo, flat |
| @beezshield/sentinel | 41 | vendor from agentkit#1168 |
| @prflght/sak-plugin | 18 | |
| safeagent-elizaos-plugin | 17 | |
| @true402.dev/rugcheck, @etemaro/rugcheck | ~420, ~330 | npm-search monthly figure |

Ratio: framework-native safety plugins see about **0.1–0.3%** of their host framework's downloads. Download counts include CI and bots, so treat them as order-of-magnitude only.

## 5. What this says

**(a) Demand for pre-trade checks.** Builders are not visibly asking for them. Vendors are. GitHub shows no organic user stories of agent swap losses to honeypots, rugs or MEV, and existing in-framework checks (GoPlus, RugCheck plugins) are almost unused. The credible signals sit on the framework-builder side: elizaOS added a policy module, a simulation-mode request (#16613), and an adversarial "refuse the honeypot or rug" benchmark. Framework authors seem to expect agents to need this before users ask for it. Uncertainty: real loss reports more likely live on X, Discord and Telegram, which this pass did not search. Low plugin downloads may also reflect friction (no default wiring) rather than no need. Implication: a standalone pre-trade check API competes with dozens of near-identical, mostly unused vendor offerings. Distribution would have to come from being the default in the swap path, not from a plugin listing.

**(b) Demand for signed decision records.** Weaker still. User demand for signed or verifiable agent decision logs in these repos is about zero. What exists is identity and reputation vendor pitches and a vendor in-toto RFC. The one concrete implementation (eliza's hash-chained wallet audit log) shows tamper-evident logging is now considered table stakes *inside* frameworks. Third-party *signed or attested* records have no visible pull. Whoever wants them, likely compliance or institutional desks, is not showing up on GitHub.

Sources: GitHub API queries above; npm API `https://api.npmjs.org/downloads/point/last-month/<pkg>` and `/downloads/range/2025-01-01:2026-10-01/<pkg>`; Lobstar Wilde incident: https://cointelegraph.com/news/openai-employee-s-ai-agent-accidentally-sent-442k-to-beggar
