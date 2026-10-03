# Demand research: agent losses, verifiable decision records, pre-swap risk competitors

Research date: 2026-10-03. Web research only. Confidence notes are inline. Several SEO-style blogs (blockeden.xyz, niteagent, spark.money, some substack/medium posts) report large "AI agent" loss figures with **no primary source**. They are flagged as UNVERIFIED and left out of conclusions.

---

## Part A: Publicly reported agent losses (2024-2026)

### A1. Verified incidents

| Date | Agent | Chain | Amount | Mechanism | Would a pre-swap token/liquidity/MEV check have prevented it? | Source |
|---|---|---|---|---|---|---|
| 2024-10-31 | Truth Terminal (founder Andy Ayrey's X account) | Solana | ~$600K made by the hacker from the "IB" scam token; buyers were the victims, not the agent | SIM swap / account takeover. The hacker posted a scam contract address. | No. Key/account security. | [The Block](https://www.theblock.co/post/323422/hacker-exploits-truth-terminal-founders-x-account-nets-600k-by-promoting-a-scam-token) |
| 2024-11-29 | Freysa (adversarial game) | Base | 13.19 ETH (~$47K) | Prompt injection. The attacker redefined `approveTransfer` as "incoming" in the prompt. | No. Plain transfer, no swap. | [The Block](https://www.theblock.co/post/328747/human-player-outwits-freysa-ai-agent-in-47000-crypto-challenge), [OECD AIM](https://oecd.ai/en/incidents/2024-11-29-2e31) |
| 2025-03 | Grok wallet via Bankrbot (first drain) | Base | ~$330K in tokens (secondary reporting) | Prompt injection / social engineering across the Grok to Bankrbot trust path | No | [startupfortune recap](https://startupfortune.com/someone-used-morse-code-to-trick-grok-into-sending-174000-and-it-has-happened-before/) (amount weakly sourced) |
| 2025-03-18 | AIXBT (Virtuals) | Base | 55.5 ETH (~$106K) | Dashboard compromise: the attacker queued malicious prompts. The team said it was "not AI manipulation." | No. Access control/key security. | [The Block](https://www.theblock.co/post/346911/ai-crypto-bot-aixbt-lost-eth-hack-unauthorized-dashboard-access), [Cointelegraph](https://cointelegraph.com/news/hacker-breaches-ai-crypto-bot-aixbt-steals-55-eth) |
| 2026-02-08 | Owockibot | EVM hot wallet | ~$2.1K | The agent leaked its own private key into git commits and env vars | No. Key hygiene. | [vibegraveyard](https://vibegraveyard.ai/story/owockibot-hot-wallet-private-key-leak/) |
| 2026-02-23 | Lobstar Wilde (OpenAI employee Nik Pash's agent) | **Solana** | 52.4M LOBSTAR (~$442K notional; the recipient sold ~$40K) | Decimal/quantity parsing error. It meant to send ~4 SOL worth and sent 1000x. | Not a token-risk check. A **pre-execution sanity check on amount vs. intent/value caps** would have caught it. | [Cointelegraph](https://cointelegraph.com/news/openai-employee-s-ai-agent-accidentally-sent-442k-to-beggar) |
| 2026-05-04 | Grok wallet via Bankrbot (second drain) | Base | ~3B DRB (~$150-200K); ~80% returned | Attacker gifted a Bankr Club NFT to escalate permissions, then a Morse-code prompt injection; Bankrbot executed the transfer. Blockaid called it the "first AI agent exploit" in its H1-2026 report (~$216K). | No. Permission and prompt-injection failure. | [OECD AIM](https://oecd.ai/en/incidents/2026-05-04-4a73), [KuCoin](https://www.kucoin.com/news/flash/grok-ai-hit-by-prompt-injection-attack-175-000-drb-stolen), [Blockaid H1 via bitcoin.com](https://news.bitcoin.com/security/security-firm-blockaid-says-212-onchain-exploits-stole-1-1b-as-ai-and-wallet-attacks-accelerate/) |
| 2026-05-20 | Bankr users (14 wallets) | ETH/Base, bridged | ≥$150K/wallet reported; attacker addresses held ~$440K; Bankr committed to reimburse | Unclear: social engineering across agents, possibly session or seed compromise | No | [Cointelegraph](https://cointelegraph.com/news/bankr-disables-transactions-after-14-wallets-hacked) |

### A2. Research demonstrations (no real losses)
- Princeton + Sentient, "Real AI Agents with Fake Memories" (2025). Memory injection on ElizaOS made agents sign unauthorized transfers. [arXiv 2503.16248](https://arxiv.org/pdf/2503.16248), [Decrypt](https://decrypt.co/318200/elizaos-vulnerability-ai-gaslit-losing-millions)

### A3. Unverified or misattributed claims (do not cite)
- "$45M AI trading agent oracle exploit, early 2026" ([blockeden](https://blockeden.xyz/blog/2026/04/12/ai-trading-agent-45m-exploit-defi-security-breach/)): no agent, protocol, chain or primary source given.
- "Jan 2026 memory poisoning of Solana trading agents, $40M+" (spark.money and others): appears to conflate the **Step Finance** hack. Step Finance (2026-01-31, Solana, ~$40M) was a compromise of **executives' devices**, not an AI agent. [Halborn](https://www.halborn.com/blog/post/explained-the-step-finance-hack-january-2026)
- "$50M+/quarter MEV extracted from agent flow" ([blockeden](https://blockeden.xyz/blog/2026/04/19/agent-mev-predictable-execution-50m-quarterly-extraction/)): a modelled estimate with no measurement. The baseline that is real is Solana sandwiching of *all* users (~$370-500M over 16 months to May 2025).
- "My AI agent lost $12K in a weekend" (blockeden forum): an anecdote about gas and self-slippage. Unverifiable.
- The publish0x "Agent B dumped 500 SOL into a rug" story reads as fiction.

### A4. Aggregate estimates
- No credible aggregate for "AI agent losses" exists. Blockaid H1-2026 counted 212 exploits and ~$1.1B in total crypto losses, and named a single AI-agent exploit (Bankr, ~$216K). It said it "expects more" agent exploits as agent deployment grows ~10x/yr. [bitcoin.com](https://news.bitcoin.com/security/security-firm-blockaid-says-212-onchain-exploits-stole-1-1b-as-ai-and-wallet-attacks-accelerate/)
- **Sum of the verified agent-wallet losses above is about $1.5M across 2024-2026.** It is dominated by prompt injection and key/account compromise.

### A5. Key finding for Part A
**No incident was found, reported by a credible outlet, where an autonomous agent lost meaningful money by buying a honeypot or rug token, getting sandwiched, or taking excess slippage.** Agents almost certainly do this all the time, as human memecoin traders do. It is just not reported as an "agent incident" because:
- the losses are small and spread across many wallets;
- nobody attributes them;
- they look like ordinary bad trades.

Every *headline* agent loss was one of:
- (a) prompt injection or permission escalation into a plain transfer;
- (b) key, dashboard or account compromise;
- (c) an amount-parsing bug.

| Failure class | Share of verified $ lost | Fixed by pre-swap token/liquidity/MEV scoring? | Fixed by what? |
|---|---|---|---|
| Prompt injection / permission escalation (Freysa, Grok/Bankr x2) | ~45-55% | No | Wallet-level policy (allowlists, caps, no transfers to new addresses), separating instruction from data, human approval above a threshold |
| Key/account/dashboard compromise (AIXBT, Bankr-14, Owockibot, Truth Terminal) | ~25-35% | No | Key custody (TEE/MPC wallets like Turnkey/Privy), access control |
| Amount/intent mismatch (Lobstar) | ~25% notional | No for token scoring; **yes for a generic pre-execution intent/amount check** | Value caps and simulation-based "does this do what was intended" checks |
| Bad token / MEV / slippage | No verified headline cases | Yes | Token risk APIs, Jito bundles / private RPC, slippage caps |

---

## Part B: Demand for verifiable/signed decision records

| Signal | What it says | Real demand (paying/requiring) or narrative? | Link |
|---|---|---|---|
| **AIUC-1** (Artificial Intelligence Underwriting Co.) + Lloyd's cover | Agent standard with 51 requirements. Underwriting evidence includes execution-chain logs, tool-call parameters/results, delegation records, approval events, and a tamper-evident hash-chained audit log (per secondary summaries). Lovable was the first coding-agent platform certified, with Lloyd's insurance attached. | **Real, but enterprise SaaS agents, not crypto.** Logs are required; *signed* per-decision records are not clearly required (hash-chain integrity is). | [TNW on Lovable](https://thenextweb.com/news/lovable-aiuc-1-trust-centers-enterprise-procurement), [powertofly explainer](https://powertofly.com/up/aiuc-1-ai-agents) |
| **Armilla AI** (Lloyd's coverholder) | AI liability up to $25M per insured (Jan 2026), covers autonomous agents; each policy includes independent AI system certification and risk reporting | Real insurance being sold. No public crypto-agent product and no signed-record requirement found. | [Armilla](https://www.armilla.ai/resources/armilla-ai-raises-lloyds-backed-coverage-to-25m-as-traditional-insurers-retreat-from-ai-risk) |
| **BDIC "AgentCover Pro"** | Crypto insurance for agent-executed payments ("agent failures, unauthorized transactions"), with "real-time on-chain monitoring" | Product announced. No requirements, pricing or customers public. Weak signal. | [Glenbrook](https://glenbrook.com/payments_news/crypto-insurance-bdic-unveils-agentcover-pro-to-protect-ai-driven-payments-stablecoins-and-cross-chain-transfers/) |
| Nexus Mutual | No AI-agent cover product found. Has added agent-friendly API markers. | Narrative / none | [nexusmutual.io](https://nexusmutual.io/about-us) |
| Hackathon insurance (Insurai on 0G, bond.credit, Nova) | TEE-sealed agents with execution trails stored for claim settlement | Narrative (hackathon) | [Insurai](https://hackquest.io/projects/Insurai), [bond.credit](https://arbitrum-london.hackquest.io/projects/bondcredit-Agentic-Risk-Coverage) |
| **EU AI Act Art. 12/19** | Automatic event logging for *high-risk* systems, retained ≥6 months. Digital Omnibus (Reg. (EU) 2026/1744, in force 2026-07-27) delays Annex III high-risk duties to **2 Dec 2027**. | **Not applicable to crypto trading agents.** Annex III covers credit scoring and insurance pricing, not trading. Narrative for this market. | [Help Net Security](https://www.helpnetsecurity.com/2026/04/16/eu-ai-act-logging-requirements/), [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) |
| **ESMA supervisory briefing on algo trading (26 Feb 2026)** | MiFID II RTS 6 applies to AI-driven algos: pre-trade controls (price collars, max order size), record-keeping, firm "fully and solely responsible" for third-party algos | Real obligation, but only for **licensed investment firms**. It requires pre-trade controls and records, not crypto signatures. MiCA has no agent-specific logging rule (none found). | [CMS](https://cms.law/en/bel/legal-updates/esma-supervisory-briefing-on-algorithmic-trading-in-the-eu-key-points-and-practical-implications), [Macfarlanes](https://www.macfarlanes.com/insights/102mpep/algorithmic-trading-and-artificial-intelligence-esma-supervisory-briefing/) |
| **ERC-8004** (Identity/Reputation/Validation registries) | Mainnet since Jan-Feb 2026. 45K-112K registrations claimed. The **Validation Registry showed ~3 validation requests in 30 days** on the QuickNode explorer (per search snippet). | Identity is used (cheap and speculative). **Validation/attestation of agent work is close to unused.** Narrative. | [QuickNode ERC-8004 explorer](https://erc-8004.quicknode.com/), [Phala ERC-8004 in TEE](https://phala.com/posts/erc-8004-launch) |
| TEE attestation (Phala, Marlin Oyster, EigenCloud, 0G Sealed Inference, Privy/Turnkey enclaves) | Infrastructure exists. Agents can prove "this code ran". Examples: Rabbi Schlomo on Phala; many 0G/ETHGlobal "verifiable AI fund" demos (Vela, Provus, Aegis Vault). | **Supply-side push and hackathon heavy.** Enclave key custody (Privy, Turnkey) is a real paid product, but buyers pay for key safety, not for decision proofs. | [Phala](https://phala.com/solutions/ai-agents), [Vela](https://ethglobal.com/showcase/vela-4fwvn) |
| Agent vaults (Theoriq AlphaVault, Giza, Almanak) | Theoriq markets "logged, explainable actions" plus on-chain "policy cages". Commentary says Giza's performance claims lack third-party verification, which makes them unsuitable for institutional allocators. | Mild real signal: allocators want **verifiable performance and enforced policy**. Nobody is publicly requiring signed per-decision records. | [The Block on Theoriq](https://www.theblock.co/post/381576/theoriq-launches-alphavault-with-ai-powered-active-management), [Staking Rewards](https://events.stakingrewards.com/blog/evaluating-opportunities-risks-of-ai-agents-in-on-chain-yield-generation) |
| Signed-receipt startups and drafts (AgentMarshal, Apohara VOUCH, raucle, AgentField VCs, TrustAtoms, IETF draft-farley-acta-signed-receipts, AEGIS paper) | Ed25519-signed, hash-chained, timestamped decision receipts | **Crowded supply and almost no visible buyers.** Mostly hackathon, OSS or pre-revenue. | [AgentMarshal](https://lablab.ai/ai-hackathons/brightdata-ai-agents-web-data-hackathon/agentmarshal), [raucle](https://pypi.org/project/raucle/), [AgentField](https://agentfield.ai/docs/quick-guides/cryptographic-receipts), [IETF draft](https://ftp.sjtu.edu.cn/pub/internet-drafts/draft-farley-acta-signed-receipts-00.txt), [AEGIS arXiv 2603.12621](https://arxiv.org/abs/2603.12621) |
| GoPlus AgentGuard | Records an "audit timeline" for blocked or allowed actions. Not signed. | Feature, not demand | [GitHub](https://github.com/GoPlusSecurity/agentguard) |

**Bottom line for Part B:** demand for agent *audit logs* is real in enterprise AI, driven by AIUC-1/Lloyd's, Armilla and enterprise procurement. Nobody found in crypto is **paying for or requiring cryptographically signed per-decision records** before an agent moves funds. ERC-8004 validation sits nearly unused. TEE "verifiable agent" work is vendor- and hackathon-driven. The closest real pull is:
1. insurers needing evidence of controls (logs plus policy enforcement);
2. vault depositors and allocators wanting proof that policy was enforced.

Both want *enforcement plus evidence*. Neither wants signatures as such.

---

## Part C: Competitors for "pre-execution risk scoring for agent swaps on Solana"

| Player | Offering | Pricing / free tier | Solana | Traction | Signed decisions/attestations? |
|---|---|---|---|---|---|
| **Blockaid** | Tx simulation + token risk (honeypot/rug) + address/dApp scanning. LangChain tool, MCP, OpenAI function calling for agents. Powers **Privy** global-wallet tx scanning (Apr 2025) and **Bankr** (Nov 2025). | Enterprise / contact sales | Yes | Category leader. Integrated in MetaMask, Coinbase Wallet, Privy and Bankr, the most-exploited agent platform. | No |
| **GoPlus** (Security API + AgentGuard) | Token security, malicious address, tx simulation (EVM + Solana). AgentGuard is an MIT runtime guard for agent actions with an audit timeline (2026). Earlier Eliza plugin (Jan 2025). | Free 150K CU/mo; $199-$3,499/mo tiers; AgentGuard OSS free | Yes | Very wide API usage; AgentGuard ~460 GitHub stars | No (unsigned audit timeline) |
| **OKX OnchainOS security skill** | `token-scan` (honeypot), `tx-scan` pre-execution (**EVM + Solana**), dApp/URL scans. Packaged as agent skills. Helius docs pair it with Sender. | Free with OKX dev access (assumed) | Yes | Distributed via skills.sh and Helius docs | No |
| **Webacy** | Agent-native MCP; "trading-lite" fast risk endpoint for Solana trading bots; wallet and holder intelligence | API key; pricing not public | Yes | Small–mid | No |
| **RugCheck** (rugcheck.xyz) + third-party wrappers | Token report: mint/freeze authority, LP lock, holder concentration, risk score. Built into the **Solana Agent Kit** token plugin (`rugCheck` action). Third-party MCPs (e.g. "RugCheck AI") add sell simulation. | rugcheck.xyz API is largely free. One wrapper charges $0.02/req after 20 free/day via x402-style payments (unclear if official). | Solana-native | De facto default for Solana memecoin traders | No |
| **Birdeye** | Token security endpoint inside its data API | Free 30K CU/mo; $99-$999+/mo | Yes | Widely used data provider | No |
| **Jupiter** | Shield API (`/ultra/v1/shield`): freeze/mint authority, unverified, low organic activity, new listing warnings. Verified token list can be enforced. Ultra V1 is deprecated in favour of Swap API V2. | Free | Native | The routing layer most Solana agents already call | No |
| **Helius** | RPC, Sender, DAS, MCP. No native token-risk score found; docs point to OKX for risk. | Free tier + paid RPC | Native | Dominant Solana RPC | No |
| **Solana Agent Kit (SendAI)** | Token plugin includes a `rugCheck` action (RugCheck-backed) | OSS | Native | Most-used Solana agent framework | No |
| **Turnkey** | Enclave-enforced policy engine with Solana program/recipient/amount policies. 100M+ policies as of Aug 2026; AI agents average 2-3 policies. **No token-risk scoring.** | Usage-based | Yes | Large | Enclave-enforced, but no per-decision record exposed |
| **Privy** (Stripe) | TEE server/agent wallets plus policy engine (limits, program allowlists) plus Blockaid scanning | Usage-based | Yes | Large | No |
| **Coinbase CDP** | Wallet policies (pool allowlists, value caps), KYT, OFAC screening; agentic wallets; EVM + Solana | Usage-based | Yes | Large (x402 / AgentKit ecosystem) | No |
| **Virtuals agent wallets** (Aug 2026) | Owner policies (DENY_ALL, ACP_ONLY) enforced at signing; Base, with Solana expansion | Platform feature | Expanding | 18K+ agents with wallets | No |
| **Hypernative Transaction Guard** | Pre-signing simulation and policy enforcement, positioned for "millions of autonomous agents" / agentic commerce | Enterprise | Partial (mainly EVM) | Institutional (Ethena etc.) | No |
| **Nava Labs** | $8.3M seed (Apr 2026, Polychain/Archetype; ex-EigenLayer founders). Guardrails from intent to settlement, with escrow and dispute resolution. | n/a | Not specified | Pre-traction | Verification-oriented: closest to "decision proofs" |
| Indie / hackathon (Sicarius Guard, Solwatch, Centaurion, AgentShield, AEGIS, AgentMarshal) | Token oracles, intent-vs-simulation firewalls, signed receipts | Free / OSS | Some Solana | Negligible | AEGIS and AgentMarshal: yes (Ed25519, hash-chained) |

**Observation:** token-risk scoring for Solana is commoditized. It is free or cheap from Jupiter Shield, RugCheck (already inside Solana Agent Kit), GoPlus, Birdeye and OKX. Blockaid owns distribution through wallet infrastructure (Privy, Bankr). Wallet infrastructure (Turnkey, Privy, CDP, Virtuals) owns *policy enforcement*. **No incumbent offers signed, verifiable pre-trade decision records.** Only hackathon and OSS projects plus pre-revenue Nava are near that.

---

## Blunt conclusions

**1. Does pre-swap risk checking have real unmet demand among agent builders?**
**Demand is real but met.** Builders do use token checks: RugCheck sits inside Solana Agent Kit, Bankr bought Blockaid, and Privy ships Blockaid by default. The supply is free or cheap from at least six credible providers. Separately, verified agent loss data does **not** show bad-token or MEV losses as the pain. The money was lost to:
- prompt injection and permission escalation;
- key and account compromise;
- an amount bug.

A new Solana token-risk scorer is a commodity entering a crowded, free market with no incident-driven urgency. Unmet demand is thin. The only under-served slice is *combined* pre-execution checks, especially for teams not on Privy, Turnkey or CDP. "Combined" means:
- intent vs. simulated effect;
- amount sanity;
- destination novelty;
- slippage/MEV route;
- token risk.

**2. Are "signed decision records" real demand or a hypothesis?**
**A hypothesis in crypto today.** Enterprise insurers (AIUC-1/Lloyd's, Armilla) require logs and evidence of controls. Nobody found in crypto (insurer, fund, regulator or agent platform) requires *signed* pre-trade decision records:
- the EU AI Act doesn't reach trading agents and is delayed to Dec 2027 anyway;
- ESMA's RTS 6 expectations bind only licensed firms;
- ERC-8004's Validation Registry is nearly unused;
- every TEE/receipt project found is supply-side or hackathon.

Treat it as a differentiating feature, not a wedge.

**3. Where (if anywhere) is an opening?**
- **Narrow opening: "evidence of control" for agent operators who need to convince a third party.** The third parties are an insurer (BDIC- or Armilla-style cover), vault depositors (Theoriq/Giza-style allocators), or a platform after an incident like Bankr's reimbursement. The product would be a pre-execution gate that checks:
  - intent vs. simulation;
  - amount and value caps;
  - new-recipient detection;
  - token/route risk.

  It emits a signed, hash-chained record usable as claims or due-diligence evidence. Sell it to agent *platforms* (Bankr, Virtuals, Griffain-type launchpads) and agent-vault operators, not to individual builders who already get RugCheck for free.
- **Validate before building:** get one insurer or one vault/allocator to say in writing that they would price or require such records. Without that, the "signed records" layer is unpaid overhead on top of a commoditized token check.
- **Avoid:** standalone Solana token-risk scoring (commodity), and "verifiable AI" via TEE/ERC-8004 as the headline (no buyers yet; Phala, 0G and Nava are already there).
