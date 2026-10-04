# Search visibility

Goal: people searching for the problem Provd solves find a free Provd tool first, and developers find the docs.
Search sends the most qualified traffic for the least money, but a new domain takes weeks to months to rank.
Expect impressions first, clicks later.

## 1. Technical foundation (done, 4 October 2026)

- `provd.pages.dev`, `provd-docs.pages.dev` and `provd-playground.pages.dev` 301-redirect to the real domains
  (Cloudflare Bulk Redirect list `provd_pages_dev_to_domains`), and send `X-Robots-Tag: noindex` as a fallback.
  This is why Google showed `provd.pages.dev`: the copy was indexable and the homepage had no canonical tag.
- Every page declares its canonical URL on provd.tech, docs.provd.tech or playground.provd.tech.
- The homepage carries structured data (Organization, WebSite, the free check as a WebApplication, the API).
- Sitemaps: `https://provd.tech/sitemap.xml`, `https://docs.provd.tech/sitemap.xml`.
- IndexNow (Bing, Yandex, Seznam, Naver): pinged after every frontend change on `main`
  (`.github/workflows/indexnow.yml`, `npm run seo:indexnow`).

## 2. Register with the search engines (one-off, about 15 minutes)

1. **Google Search Console**: add a *Domain* property for `provd.tech` (covers every subdomain). Google gives a
   TXT record to verify ownership; it goes in Cloudflare DNS. Then submit both sitemaps, and use *URL inspection*
   on `https://provd.tech/` to request indexing. Old `provd.pages.dev` results drop out as Google re-crawls them
   and follows the redirect (usually days to a few weeks).
2. **Bing Webmaster Tools**: *Import from Google Search Console*. Bing also powers DuckDuckGo, Yahoo and
   ChatGPT search, so this one import covers them.

## 3. Pages that match what people search for

The free tools are the best search assets: they answer a question someone types into Google right before they
send money. Today they share one URL (`/check`, with the lookalike check as an anchor). One page per intent ranks
better. Proposed, in order of value:

| Page | Searches it answers | Built on |
|---|---|---|
| `/address-poisoning-check` (built) | "address poisoning check", "lookalike wallet address", "did I get address poisoned", "zero value transfer scam" | the lookalike check |
| `/usdt-frozen-address-check` | "check if USDT address is frozen", "Tether blacklist check", "USDT TRC20 frozen" | Tether/Circle freeze lists |
| `/crypto-sanctions-check` | "OFAC sanctioned crypto address check", "is this wallet sanctioned" | OFAC SDN screening |
| `/research/solana-address-poisoning` | "Solana address poisoning statistics", "how common is address poisoning" | the 147-wallet measurement (13.6% targeted within a day, median 5 minutes) |

Each page: the tool above the fold, a plain explanation of the scam or rule, what the result means, and an FAQ
(with FAQ structured data). The research page is the one other sites will link to; publish the method and the
confidence interval with it.

Developer searches go to docs.provd.tech: "stablecoin payout risk API", "P2P crypto trade risk check API",
"verify escrow release on-chain EIP-712". The docs already cover these; their titles and first paragraphs should
use those words.

## 4. Links from relevant places

- GitHub repository README and topics (`address-poisoning`, `usdt`, `solana`, `tron`, `sanctions-screening`).
- Colosseum project page (12 October 2026 deadline) and Solana ecosystem directories.
- The research write-up cross-posted to dev.to or Hashnode, linking back to the canonical page.
- Answers on forums where people report address-poisoning losses (r/solana, r/Tronix, Stack Exchange), linking
  to the free check only where it genuinely helps the person asking.

## 5. Measure monthly

Search Console: impressions, clicks and the queries that show Provd. Expand the pages whose queries grow; rewrite
titles where impressions are high but clicks are low.
