---
allowed-tools: WebFetch
description: Research a Solana memecoin by token address
user-invocable: true
---

Research the given Solana memecoin token.

**Input:** Token address (e.g., `CLAUDELxrLhj6ymYXELCtGSMTE8FXuzasEpYsTWdiFVq`)

**Steps:**

1. Fetch token data from RugCheck API:
   - URL: `https://api.rugcheck.xyz/v1/tokens/{TOKEN_ADDRESS}/report`
   - Extract: name, symbol, price, liquidity, holders, top holders distribution, mint authority, freeze authority, LP lock status

2. Fetch additional price/pool data from GeckoTerminal:
   - URL: `https://api.geckoterminal.com/api/v2/networks/solana/tokens/{TOKEN_ADDRESS}`
   - Extract: price, volume 24h, price change

3. If no data found, try DexScreener as fallback:
   - URL: `https://api.dexscreener.com/latest/dex/tokens/{TOKEN_ADDRESS}`

4. Output report in format:

## Token: {name} ({symbol})

**Address:** `{address}`
**Launchpad:** {launchpad if available}

### Price Info
| Metric | Value |
|--------|-------|
| Price | ${price} |
| 24h Change | {priceChange24h}% |
| Volume 24h | ${volume24h} |
| Liquidity | ${liquidity} |

### Holders
| Metric | Value |
|--------|-------|
| Total Holders | {holderCount} |
| Top Holder | {topHolderPercentage}% supply |

### Contract Security
| Check | Status |
|-------|--------|
| Mint Authority | {mintAuthority or "None (immutable)"} |
| Freeze Authority | {freezeAuthority or "None"} |
| LP Locked | {lpLockedPercentage}% |
| Transfer Fee | {transferFee}% |
