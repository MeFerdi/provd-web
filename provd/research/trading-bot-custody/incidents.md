# Trading-bot security incidents and bot economics, 2023–2026

Compiled 2026-10-03. Web research plus DefiLlama API pulls made on 2026-10-03 (raw JSON is in this folder: `fees.json`, `fee_<slug>.json`, `vol_dexs_<slug>.json`).
Labels: **[confirmed]** means a primary statement or several reputable outlets agree. **[secondary]** means a single secondary source. **[uncertain]** means the claim is disputed or attribution is unproven. "n/d" means not disclosed or not found.

---

## Part A: Incident ledger

### A1. Incidents where a bot's own infrastructure, contracts or staff caused user losses (counted in the totals)

| # | Date | Bot | Chain | Loss (USD) | Users / wallets affected | Root cause | Refund? (paid from) | Sources |
|---|---|---|---|---|---|---|---|---|
| 1 | 2023-10-24 | Maestro (Router 2) | Ethereum | ~280 ETH, about $485–500K **[confirmed]** | n/d. 11 tokens were exploited, and the user count was not published | Contract bug: Router2 allowed arbitrary calls and abused user token approvals (non-custodial path) | **Yes, full plus extra.** 610 ETH (>$1M) from Maestro's own revenue. It bought back tokens for 9 of the 11 tokens and paid ETH +20% for JOE and LMI | [Cointelegraph](https://cointelegraph.com/news/telegram-maestro-bot-610-ether-refund), [Decrypt / Chainwire](https://decrypt.co/204444/maestro-trading-bot-refunds-610-eth-to-users-following-router-exploit), [CertiK](https://www.certik.com/zh-CN/blog/maestro-and-unibot) |
| 2 | 2023-10-31 | Unibot (new router) | Ethereum | $560K–$640K (outlets differ) **[confirmed]** | ~600 wallets **[secondary]** | Contract bug: call injection in an unverified router deployed 10-28, with no input validation. Draining continued through copycat contracts | **Yes, full.** Unibot says it cost $1.78M (buybacks at market, ETH +20–35% on illiquid tokens), plus 10 days of 0% fees **[secondary for the $1.78M]** | [rekt.news](https://www.rekt.news/unibot-rekt), [Decrypt](https://decrypt.co/203795/unibot-telegram-bot-falls-prey-major-exploit-over-640k-crypto-lost), [Cointelegraph](https://cointelegraph.com/news/unibot-contract-560-k-exploit-crashes-token-price-40), [GNcrypto (refund)](https://www.gncrypto.news/news/unibot-fully-compensated-users-for-hacking-losses-dollar650-000/), [revoke.cash](https://revoke.cash/exploits/unibot) |
| 3 | 2024-03-28/29 (late Mar) | Solareum | Solana | $523K first reported. A later US DOJ filing (Jan 2025) puts it at 6,045 SOL, about $1.4M **[confirmed]** | 300+ wallets, more than half of them non-BONKbot | **Insider / key leak.** A DPRK IT worker hired in Dec 2023 helped steal the funds. Solareum said its systems were breached | **No.** The bot shut down and cited lack of funds. The US seized about $1M in stablecoins in forfeiture. Whether victims got restitution is n/d | [Decrypt](https://decrypt.co/224371/solana-telegram-trading-bot-shut-down-users-drained-523k), [Cointelegraph](https://cointelegraph.com/news/telegram-trading-bot-solareum-shutters-after-520k-exploit), [DL News (DOJ filing)](https://www.dlnews.com/articles/regulation/how-a-dprk-developer-tricked-solareum-and-stole-14m) |
| 4 | 2024-09-19 | Banana Gun | Ethereum (EVM bots; Solana bot paused as a precaution) | ~$3M in total. The first report was 563 ETH, about $1.9M **[confirmed]** | 11 users, mostly well-known "smart money" traders | **Custodial wallet abuse via a Telegram message-oracle vulnerability.** Attackers made manual transfers out of bot-held wallets. Team says the back end was not compromised | **Yes, full,** from the Banana Gun treasury with no token sales. Afterwards it added a 2h transfer delay and 2FA on transfers | [The Block](https://www.theblock.co/post/318074/banana-gun-exploit-refund), [Cointelegraph](https://cointelegraph.com/news/banana-gun-crypto-bot-refunds-3m), [Cointelegraph (initial $1.9M)](https://cointelegraph.com/news/telegram-bot-banana-gun-users-drained-500-ether), [The Defiant](https://thedefiant.io/news/defi/banana-gun-pledges-to-pay-back-victims-of-usd3-million-exploit) |
| 5 | 2024-11-16 | DEXX (memecoin trading terminal) | Solana, plus ETH and BSC | $21M first reported. DEXX's own tally is 32,969 SOL + 634.56 ETH + 204.69 BNB, which it put "within $30M" **[confirmed; final figure uncertain]** | DEXX says 12,413 addresses. SlowMist counted 900+ unique victims who reported | **Server compromise leading to custodial key exposure.** A ZenTao (project tool) vulnerability let attackers into production servers and the database | **Partial / promised.** Plan: route recovered funds to victims, put 80% of daily revenue toward compensation, debt-to-equity conversion plus a token airdrop, and new investor funds. The amount actually paid is **n/d** (Yu Xian / SlowMist said they "ultimately were able to provide compensation") | [Cointelegraph](https://cointelegraph.com/news/solana-dexx-hack-november-2024-suspicious-wallets), [ForkLog](https://forklog.com/en/?p=19050), [Mpost](https://mpost.io/dexx-commits-to-compensating-users-for-losses-following-21m-hack), [ChainCatcher](https://www.chaincatcher.com/en/article/2174311) |
| 6 | 2025-09-16 | Nova (Telegram bot) | Solana | ~$500K–$576K **[uncertain attribution]** | 1 publicly documented victim (trader Cupsey). Other complaints are unverified | **Unknown.** Alleged leak of centrally stored keys. The victim's wallet was also connected to Axiom, Photon and Jupiter, so attribution to Nova is not proven | **n/d.** No official Nova statement found | [Cyber Defense Magazine](https://www.cyberdefensemagazine.com/nova-trading-platform-security-breach-half-a-million-dollars-drained-in-manual-attack/), [BitHide](https://bithide.io/blog/security/nova-trading-hack/) |
| 7 | 2026-01-07 | Polycule (Polymarket Telegram bot) | Polygon | ~$230K **[secondary]** | n/d | "Vulnerability" that was not specified. Custodial bot | **Promised from treasury.** By 2026-01-12 there were no updates, users reportedly could not withdraw, and rug-pull allegations followed **[uncertain]** | [Phemex News](https://phemex.com/news/article/polycule-tg-bot-hacked-230000-in-user-funds-compromised-52040), [SlowMist Hacked (Polygon)](https://hacked.slowmist.io/?c=Polygon) |
| 8 | 2026-05-11 | SIGMA (Telegram bot) | Ethereum, Base, BSC | >$200K **[uncertain attribution]** | 1 (trader Unihax0r, 2 wallets) | **Suspected key leak.** Both drained wallets were made via SIGMA. Wallets created elsewhere were untouched. Not confirmed | **n/d.** No SIGMA statement found | [The Crypto Times](https://www.cryptotimes.io/2026/05/11/crypto-trader-drained-of-200k-in-telegram-bot-linked-crypto-hack/), [cryptonews.net](https://cryptonews.net/news/security/32844596/) |
| 9 | 2026-09-07/08 | LootBot (Telegram airdrop-farming bot that holds keys; not strictly a trading bot) | Ethereum, plus suspected zkSync, Linea, Scroll, Polygon zkEVM, Taiko | 259 ETH, about $627K (Bitquery) **[confirmed on-chain; attribution moderate]** | 2,442 drained wallets. 277 of the 557 identifiable LootBot payers were drained (49.7%). Median loss was $26 | **Custodial key exposure.** LootBot's docs say it stores keys server-side, and the attacker signed native transfers | **n/d** | [Bitquery](https://bitquery.io/investigations/lootbot-private-key-drain), [KuCoin Square (community)](https://www.kucoin.com/square/post/content_6a9fe9e196dbb600071b808d) |
| 10 | 2026-09-30 → 10-01 | TradeWiz (Solana copy-trading bot) | Solana | $459,468 (3,523 SOL + 189 SOL rent + tokens) **[confirmed on-chain]** | 20,933 wallets (20,794 lost SOL) | **Custodial key exposure.** TradeWiz attributes it to private-key exposure in its "SOL PVP" key-export feature. The attacker had been a customer since August (27 trades) | **Promised in full.** A "first wave" was sent 9-30. Completion is **n/d** | [Bitquery](https://bitquery.io/investigations/tradewiz-hack), [Bitcoin.com News](https://news.bitcoin.com/security/the-459000-bot-hacker-was-a-customer-first-researchers-say/), [ChainCatcher](https://www.chaincatcher.com/en/article/2293664) |

### A2. Related events that are not counted in the bot-infrastructure totals

| Date | Bot | What happened | Loss | Refund | Why excluded | Sources |
|---|---|---|---|---|---|---|
| 2023-09-11 | Banana Gun ($BANANA token) | A token-contract tax bug broke the launch. The team dumped 63.8% of supply from treasury and relaunched with an airdrop | Losses to token holders; no user-wallet theft | Relaunch airdrop | This was a token bug, not theft of user funds | [The Block](https://www.theblock.co/post/250395/hyped-telegram-bot-banana-guns-team-dumps-treasury-after-token-bug), [The Defiant](https://thedefiant.io/news/defi/hyped-banana-token-launch-wrecked-by-contract-bug) |
| Mar 2024 | BONKbot | Initially blamed for the Solareum drain. BONKbot denied it and said affected users had exported keys to other apps; the data pointed to Solareum | Counted under #3 | n/a | Same event as #3 | [Decrypt](https://decrypt.co/224127/solana-wallets-drained-523k-bonkbot-denies-link) |
| 2024-12-03 | Multiple bots (supply chain) | Malicious @solana/web3.js 1.95.6/1.95.7 exfiltrated keys from apps and bots that hold keys server-side. The release was live for about 5 hours | ~$130K (Helius CEO estimate) **[secondary]** | n/d | Third-party library, and no single bot was named | [The Register](https://www.theregister.com/2024/12/05/solana_javascript_sdk_compromised/), [CNCF TAG-Security](https://tag-security.cncf.io/community/catalog/compromises/2024/solana_web3js/) |
| 2025-10-28 | GMGN | Phishing: a forged third-party token site triggered unauthorized transactions and drained GMGN users ("pixiu" pools) | ~$700K across 107 users | **Yes, 100%,** credited to users' GMGN accounts | GMGN calls it an external phishing attack, not a platform hack. It is still notable because the platform paid | [Phemex](https://phemex.com/news/article/gmgn-to-fully-compensate-users-after-phishing-attack-30566), [Phemex (pixiu detail)](https://phemex.com/news/article/gmgn-users-targeted-in-700000-phishing-scheme-exploiting-pi-xiu-pools-30761) |
| Published Feb 2026 (conduct since early 2025) | Axiom | ZachXBT reported that a BD employee used internal tools to de-anonymize user wallets for insider trading / front-running | No direct theft quantified | n/a. Axiom revoked the employee's internal access | Insider misuse of data, not a loss of funds | [The Block](https://www.theblock.co/post/391423/zachxbt-investigation-into-alleged-employee-insider-trading), [Decrypt](https://decrypt.co/359223/y-combinator-backed-axiom-employees-accused-insider-trading-zachxbt) |
| 2026-06-01 | BullX | Trading disabled, while withdrawals and wallets were left on. No new version and no $BULLX airdrop followed | No theft | n/a | A shutdown, not an incident | [crypto.news](https://crypto.news/bullx-pauses-meme-trading-tool-but-keeps-wallet-access-open/), [The Crypto Times](https://www.cryptotimes.io/2026/06/01/bullx-suspends-trading-app-to-focus-on-next-gen-version-upgrades/) |
| — | Photon, Trojan, Padre/Terminal, Pepeboost, BONKbot (own infra) | **No confirmed infrastructure compromise with user fund loss found.** Seen instead: a 218K-email list from Axiom/Padre/GMGN/Pump.fun users offered for sale, fake-bot GitHub malware, and phishing clones | — | — | No infrastructure compromise found | [Brinztech alert](https://www.brinztech.com/breach-alerts/brinztech-alert-218k-active-trader-emails-from-pump-fun-gmgn-ai-axiom-and-padre-for-sale/), [Cointelegraph (fake GitHub bot)](https://cointelegraph.com/news/solana-trading-bot-github-malware-scam) |

---

## Part B: Economics

### B1. DefiLlama fees by bot (pulled 2026-10-03, `api.llama.fi/summary/fees/<slug>?dataType=dailyFees`)

USD millions. 2026 runs from Jan 1 to Oct 2. Caveats: DefiLlama "fees" means fees users paid as tracked by each adapter, and coverage differs between adapters (see notes). Its volume series for most bots only starts in May–June 2026, so DefiLlama cannot give lifetime volume.

| Bot | Fee rate (published) | 2023 | 2024 | 2025 | 2026 YTD | All-time | Quarterly trend 2025Q1 → 2026Q3 | Notes |
|---|---|---|---|---|---|---|---|---|
| Axiom | 0.75–0.95% by tier, with SOL rebates | — | — | 546.7 | 213.6 | 760.3 | 31→198→226→92 → 77→49→85 | Launched Jan 2025. The Block: $100M revenue in 129 days. Fastest to $200M (Aug 4, 2025) |
| Photon | 1% | — | 254.1 | 179.4 | 8.4 | 441.9 | 123→32→19→5 → 4.9→1.8→1.7 | Collapsed as users moved to Axiom (same team lineage) |
| GMGN | ~1% | 0.0 | 25.4 | 137.0 | 172.5 | 334.9 | 45→17→17→59 → 42→24→105 | The only legacy terminal growing in 2026. GMGN dexs volume: 2025 $12.0B; 2026 YTD $16.9B ($11.8B in Q3) |
| Trojan | 1% (0.9% with referral) | — | 126.8 | 87.3 | 13.6 | 227.7 | 51→18→14→5 → 6.6→3.6→3.4 | Self-reported: 2M+ lifetime users, about $25B volume, 140M trades **[secondary, undated]** |
| BullX | ~1% | — | 96.0 | 106.4 | 0.6 | 203.0 | 87→14→4→0.9 → 0.5→0.1→0 | Trading disabled 2026-06-01. Secondary: >$12B lifetime volume |
| Maestro | 1% (plus an optional subscription) | 31.0 | 57.0 | 45.2 | 10.6 | 144.6 (since 2022) | 21→8→7→9 → 3.2→2.7→4.7 | |
| BONKbot | 1% flat | 4.1 | 66.9 | 20.7 | 3.3 | 95.0 | 13→3→3→2 → 2.1→0.8→0.3 | Blockworks BONK holder report: $1.51M Q2-26 vs $3.13M Q1-26 (−51.7%). Secondary: ~$10B volume, 450K+ users |
| Banana Gun | 0.5% manual, 1% snipes. 40% of revenue goes to token holders | 5.7 | 58.3 | 22.5 | 0.6 | 87.1 | 12→5→3→2 → 0.3→0.3→0 | The Block (Sep 2024): $6.3B volume, ~279K users. Blockworks: daily volume peaked above $16M (2023) |
| Moonshot | ~1–2.5% | — | 6.1 | 55.5 | 3.1 | 64.7 | 45→5→3→2 → 1.7→0.6→0.8 | |
| Bloom | ~1% | — | 9.3 | 50.3 | 3.2 | 62.8 | 29→12→5→4 → 1.5→0.7→0.9 | |
| SolTradingBot | ~1% | 1.1 | 40.7 | 11.2 | 0.9 | 53.9 | 7→2→1→0.5 → … | |
| Terminal (ex-Padre; Pump.fun) | ~1% | — | — | 6.9 (from Oct 25) | 37.9 | 44.8 | — → 6.9 → 14.7→9.0→13.7 | Pump.fun bought Padre on 2025-10-24 and rebranded it Terminal. The Padre series has 10.4 all-time (2024–Oct 2025) |
| fomo (wallet app) | ~1% | — | — | 4.3 | 76.0 | 80.2 | … → 9.3→7.1→58.7 | Fast-growing 2026 entrant. Dexs volume: 2026 Q3 $12.3B |
| Unibot | 1% | 20.0 | 8.7 | 0.7 | 0.0 | 29.3 | — | Effectively dead |
| Pepeboost | ~1% | — | 5.0 | 3.2 | 1.0 | 9.2 | small | |
| TradeWiz | ~1% | — | 1.1 | 3.8 | 0.0 | 5.0 | adapter stops reporting after Jan 2026 | **Coverage gap**: activity after Jan 2026 is not tracked |
| Nova | ~1% | — | — | 0.33 | 0.0 | 0.33 | — | **Adapter almost certainly incomplete**. Starts 2025-05-22 and is tiny, so it does not reflect Nova's real size |

Sources: DefiLlama API ([fees overview](https://api.llama.fi/overview/fees), per-protocol summaries), [The Block: Axiom $100M](https://www.theblock.co/post/355676/axiom-exchange-hits-100-million-in-revenue-just-four-months-after-launch), [DL News: Axiom $150M](https://www.dlnews.com/articles/defi/solana-bot-axiom-takes-over-cursor-with-150m-revenue/), [StepData: Axiom $200M](https://stepdata.substack.com/p/solana-trading-bot-axiom-becomes), [The Block: Banana Gun $6.3B / 279K users](https://www.theblock.co/post/318074/banana-gun-exploit-refund), [Blockworks: Banana Gun $16M/day](https://blockworks.com/news/telegram-trading-bot-banana-gun), [Blockworks BONK Q2-2026 report (PDF)](https://blockworks.com/api/investor-report/bonk-token-holder-report-q2-2026/pdf), [Phemex: Padre → Terminal](https://phemex.com/news/article/padre-rebrands-to-terminal-following-acquisition-by-pumpfun-32914), [SolanaTracker: BullX shutdown](https://www.solanatracker.io/blog/bullx-shutdown), [CoinGecko fee table](https://coingecko.com/learn/top-telegram-trading-bots), [Datawallet fee table](https://www.datawallet.com/crypto/best-crypto-telegram-bots).

Conflicting figures to be aware of: secondary sites give Axiom "$15B volume, ~650K wallets, ~$390M fees by mid-2026", which is lower than DefiLlama's $760M all-time fees. They also give lifetime volumes of Trojan $24B, Banana Gun $16.1B, Maestro $12.8B, BONKbot $13.8B. These are from aggregator blogs and have no dates. Treat them as approximate.

### B2. Market size and trend (2026)

- **Total fees across the 18 tracked bots and terminals (DefiLlama, my sum), USD M by quarter:** 2024Q1 105 · Q2 150 · Q3 116 · Q4 385 · **2025Q1 468 (peak)** · Q2 319 · Q3 313 · Q4 192 · **2026Q1 164 · Q2 100 (trough)** · Q3 275.
  - Peak to trough (2025Q1 → 2026Q2) was **−79%**.
  - 2026Q3 recovered to about $275M, but nearly all of it was GMGN ($105M), Axiom ($85M) and fomo ($59M). The legacy Telegram bots (Trojan, BONKbot, Banana Gun, BullX, Photon) were down 90–99% from their peaks.
- **Full-year totals for the same set:** 2024 ≈ $746M; 2025 ≈ $1.29B; 2026 YTD (to Oct 2) ≈ $545M.
- **Consolidation:**
  - Axiom held about half of Solana bot volume by mid-2026, though its share slipped from 50.3% to 44.6%. Photon fell from about 30% to under 10% between Jan and mid-2026. BullX shut down. **[secondary: graphdex / web3wagmi blogs]**
  - Pump.fun absorbed Padre (Oct 2025).
- **Macro:** spot volumes hit 2026 lows of about $15B/day in Aug–Sep 2026 ([Bitget/news](https://www.bitget.com/news/detail/12560605610004)). Blockworks closed its news division and DL News announced its shutdown in 2026, so there is little outlet coverage of a single "bot market 2026" report. **No authoritative 2026 market-size report was found. The quarterly totals above are my own aggregation.**

---

## Part C: Computed summary

**Totals by year** (counted incidents A1 #1–10; ranges reflect conflicting figures):

| Year | Incidents | Reported loss |
|---|---|---|
| 2023 | Maestro, Unibot | **~$1.05M–$1.14M** |
| 2024 | Solareum, Banana Gun, DEXX | **~$24.5M** (first reports: $0.523M + $3M + $21M) to **~$34.4M** (DOJ $1.4M for Solareum, DEXX's ~$30M tally). DEXX is 85–87% of the year |
| 2025 | Nova (attribution uncertain) | **~$0.50M–$0.58M**. Adding GMGN phishing ($0.7M, excluded) gives ~$1.2–1.3M |
| 2026 YTD | Polycule, SIGMA, LootBot, TradeWiz | **~$1.52M**. With confirmed attribution only (LootBot + TradeWiz): ~$1.09M |
| **2023–2026** | All ten | **~$27.6M (low) to ~$37.6M (high)**. DEXX alone is ~76–80% |

**Custodial key exposure** (the bot held the user's private keys and they were misused or leaked):
- **Confirmed or self-attributed, 5 of 10:** Solareum (insider), Banana Gun (bot-held wallets moved via the oracle bug), DEXX (server/DB), LootBot (server-stored keys; on-chain evidence), TradeWiz (key-export feature).
- **Suspected, a further 3:** Nova, SIGMA, Polycule (custodial bot, vulnerability not disclosed).
- **Not custodial key exposure, 2:** Maestro and Unibot were smart-contract bugs abusing token approvals.
- Custodial-key incidents (confirmed plus suspected) account for about **96–97%** of total reported losses.

**Refunds:**
- **Full refund completed: 3 of 10.** Maestro (610 ETH, more than the 280 ETH lost), Unibot (stated $1.78M cost against ~$0.6M lost), Banana Gun ($3M from treasury). GMGN's phishing payout (100%, ~$0.7M) would make a 4th if counted.
- **Partial or in progress: 2.** DEXX (revenue-share plan; amount paid n/d) and TradeWiz (first wave sent 9-30-2026).
- **Promised but reportedly not delivered: 1.** Polycule **[uncertain]**.
- **No refund: 1.** Solareum (shut down).
- **Unknown: 3.** Nova, SIGMA, LootBot.
- Every completed full refund was paid from the bot's **own revenue or treasury**. None came from insurance or recovered funds.

**Refund size relative to revenue** (DefiLlama fees; USD values at incident time are approximate):

| Bot | Refund or loss | Revenue base | Ratio |
|---|---|---|---|
| Banana Gun | $3M refund | Fees in the 12 months before 2024-09-19: $43.2M; all-time to that date: $44.5M; full-year 2024: $58.3M | **≈6.9%** of trailing-12m fees; **≈5.1%** of 2024 fees; **≈3.4%** of all-time fees ($87.1M) |
| Maestro | 610 ETH, about $1.1M (">$1M") | Trailing-12m fees before 2023-10-24: $25.2M; 2023 fees: $31.0M | **≈4.4%**; **≈3.5%** |
| Unibot | Stated refund cost $1.78M **[secondary]** | All-time fees to 2023-10-30: $16.0M; 2023: $20.0M | **≈11%**; **≈8.9%**. The ~$0.6M actual loss alone is ≈4% |
| TradeWiz | $459K loss, if refunded in full | DefiLlama all-time fees: $4.96M (adapter stale after Jan 2026, so the base is understated) | **≈9%** at most |
| GMGN (phishing) | $0.7M | 2025 fees: $137M | **≈0.5%** |
| DEXX, Nova, SIGMA, Polycule, LootBot | — | No usable DefiLlama revenue series | Ratio n/d |

**Takeaway:** for the large bots, a full refund cost between about 0.5% and 11% of a year's fees, which is easily affordable. The bots that did not refund (Solareum, Polycule, and possibly Nova, SIGMA and LootBot) were small or failing operations. The largest loss (DEXX, $21–30M) was far beyond what the operator could repay.
