# Memecoin Research Plugin

A plugin to research memecoins on Solana.

## Features

- **Price Info**: Current price, volume, liquidity
- **Holders**: Number of holders, token distribution
- **Contract Security**: Mint/Freeze authority, LP lock status

## Installation

Copy the `memecoin-research` folder to `.claude/plugins/` in your project.

## Usage

```bash
/memecoin-research <token_address>
```

## Example

```bash
/memecoin-research CLAUDELxrLhj6ymYXELCtGSMTE8FXuzasEpYsTWdiFVq
```

**Output:**

---

## Token: Claude.ai (CLD)

**Address:** `CLAUDELxrLhj6ymYXELCtGSMTE8FXuzasEpYsTWdiFVq`
**Launchpad:** Pump.Fun

### Price Info
| Metric | Value |
|--------|-------|
| Price | $0.0000035 |
| 24h Change | 0% |
| Volume 24h | $0 |
| Liquidity | $2,802 |

### Holders
| Metric | Value |
|--------|-------|
| Total Holders | 2 |
| Top Holder | 100% supply |

### Contract Security
| Check | Status |
|-------|--------|
| Mint Authority | None (immutable) |
| Freeze Authority | None |
| LP Locked | 100% |
| Transfer Fee | 0% |

---

## API Sources

| API | Endpoint | Data |
|-----|----------|------|
| RugCheck | `api.rugcheck.xyz/v1/tokens/{address}/report` | Contract security, holders, liquidity |
| GeckoTerminal | `api.geckoterminal.com/api/v2/networks/solana/tokens/{address}` | Price, volume |
| DexScreener | `api.dexscreener.com/latest/dex/tokens/{address}` | Trading pairs |

## License

MIT
