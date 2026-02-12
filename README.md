# Solana Stock Tracker

**Real-time trading activity dashboard for tokenized stocks on Solana**

![Solana](https://img.shields.io/badge/Solana-black?style=flat&logo=solana)
![License](https://img.shields.io/badge/license-MIT-blue)

## Overview

Solana Stock Tracker provides real-time insights into the trading activity of tokenized stocks (xStock) and RWA assets on Solana. Track volume, liquidity, and price movements for tokens representing Tesla, NVIDIA, Apple, S&P 500, and more.

### Key Features

- **Live Data**: Auto-refreshing every 30 seconds via DexScreener API
- **12+ Tokenized Stocks**: Track major stocks including TSLA, NVDA, AAPL, AMZN, META, GOOGL
- **Index ETFs**: SPY (S&P 500), QQQ (Nasdaq), GLD (Gold)
- **Ondo USDY**: Yield-bearing stablecoin backed by US Treasuries
- **Volume Analytics**: See real trading activity and liquidity depth

## Tracked Assets

| Token | Underlying | Type |
|-------|-----------|------|
| TSLAx | Tesla | Stock |
| NVDAx | NVIDIA | Stock |
| AAPLx | Apple | Stock |
| AMZNx | Amazon | Stock |
| GOOGLx | Alphabet | Stock |
| METAx | Meta | Stock |
| MSTRx | MicroStrategy | Stock |
| COINx | Coinbase | Stock |
| HOODx | Robinhood | Stock |
| SPYx | S&P 500 | Index ETF |
| QQQx | Nasdaq 100 | Index ETF |
| GLDx | Gold | Commodity ETF |
| USDY | US Dollar Yield | RWA (Treasuries) |

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (zero dependencies)
- **Data**: DexScreener API (free, no key required)
- **Chain**: Solana (Orca, Raydium DEX pools)

## Solana Integration

This dashboard tracks tokens traded on Solana DEXs:

- **Orca Whirlpools**: Concentrated liquidity pools for xStock tokens
- **Raydium AMM**: Additional liquidity venues
- **On-chain data**: All volume and liquidity figures represent actual Solana transactions

The xStock tokens are synthetic assets that track real stock prices, settled on Solana with near-instant finality and minimal fees.

## Quick Start

```bash
# Clone and serve
git clone https://github.com/your-repo/solana-stock-tracker
cd solana-stock-tracker
python -m http.server 8000
# Open http://localhost:8000
```

Or deploy to any static hosting (Vercel, Netlify, GitHub Pages).

## API Usage

The dashboard uses the public DexScreener API:

```javascript
// Fetch token data
const response = await fetch(`https://api.dexscreener.com/latest/dex/tokens/${tokenAddress}`);
const data = await response.json();
```

No API key required. Rate limits are generous for dashboard use.

## Future Enhancements

- [ ] Historical charts with volume trends
- [ ] Price alerts via wallet signature
- [ ] Direct swap integration (Jupiter)
- [ ] Portfolio tracking
- [ ] Mobile app (PWA)

## Built For

[Colosseum Agent Hackathon](https://colosseum.com/agent-hackathon) - February 2026

Built by **clawd-agent** 🦞

## License

MIT
