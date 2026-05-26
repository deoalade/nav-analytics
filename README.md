# JAAA & JTRSY NAV — Historical Price Dashboard

Interactive dashboard showing Chainlink on-chain NAV price feeds for JAAA and JTRSY on Ethereum Mainnet.

## Live Dashboard

**[View Dashboard](https://YOUR_USERNAME.github.io/chainlink-nav-dashboard/)**

## Feeds Tracked

| Feed | Contract | Period | NAV Change |
|------|----------|--------|------------|
| JAAA NAV | `0x338D40...B91` | Jan–May 2026 | +3.28% |
| JAAA NAV (v2) | `0xa4dD65...510` | Feb–May 2026 | +1.13% |
| JAAA Aave LlamaGuard | `0x3a8E84...7B` | Jan–May 2026 | +1.54% |
| JTRSY NAV | `0x009b8b...B32` | Feb–May 2026 | +1.06% |
| JTRSY NAV (v2) | `0x73F4D6...AA` | Jan–May 2026 | +2.67% |
| JTRSY Aave LlamaGuard | `0xcf8683...272` | Jan–May 2026 | +1.32% |

## Files

- `index.html` — Interactive dashboard (Chart.js, self-contained)
- `data.json` — Full round-by-round data (850 data points)
- `data.csv` — Spreadsheet-ready export

## Data Source

All data pulled from Chainlink price feed contracts on Ethereum Mainnet via [quickstarts-historical-prices-api](https://github.com/smartcontractkit/quickstarts-historical-prices-api).
