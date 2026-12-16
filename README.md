# Binance Futures Trading Bot for BTC and ETH | Free Voice Alerts | MountAlpha

**Try free voice alerts for simulated BTC and ETH entries and exits.** No exchange API key is needed for simulation. Simulated trades do not place real orders. Live trading requires separate authorization.

[Windows download and setup guide](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/)

**MountAlpha Binance Edition (MountAlpha Flow)** is an English-language Windows desktop trading bot for Binance USDT perpetual futures, including Bitcoin (BTC) and Ethereum (ETH). It includes a simulated account, live-account controls, a positions and activity dashboard, and encrypted support messaging.

## [Bitcoin, Ethereum, BNB and DOGE strategy backtest](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/bitcoin-ethereum-strategy-backtest/)

Nearly six years · 3× leverage · 9 Oct 2020 – 31 Aug 2026 (UTC)

| Asset | Total return | Compound annual return | Max drawdown |
| :--- | ---: | ---: | ---: |
| BTC | +3,199.05% | 80.96% | 45.46% |
| ETH | +7,932.90% | 110.45% | 51.45% |
| BNB | +3,747.91% | 85.75% | 47.78% |
| DOGE | +9,743.23% | 117.83% | 50.31% |
| Portfolio | +6,155.77% | 101.71% | 30.71% |

Each account started with 1,000 USDT. The combined balance grew from 4,000 to 250,230.81 USDT with separate margin and no rebalancing. The four-asset benchmark covers strategy research. This client supports BTC and ETH.

Historical simulation only. Trading fees included. Funding, extra slippage, market impact and liquidation excluded. Actual results may differ.

**Does this trading bot support SOL, XRP or other altcoins?** This edition lists BTC and ETH only. [20-coin support and backtest guide](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/crypto-trading-bot-coin-support/)

**[How the strategy seeks gains and what an early loss means](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/trend-following-strategy/)**

The strategy trades less in quiet ranges and trails exits when a trend persists. Across four assets in the backtest, the average winning trade gained 1.78 times the average percentage lost on a losing trade.

Early unrealized losses can occur. Maximum drawdown measures a decline from an account peak. It can mean giving back profits or losing principal. Repeated reversals can trigger consecutive stops, and recovery is uncertain.

[Strategy returns and drawdowns explained](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/crypto-strategy-returns-drawdown/) · [Windows paper trading guide](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/windows-crypto-paper-trading/)

## Download for Windows

[English download and installation guide](https://hkv-ink.github.io/bitcoin-trading-bot-okx/en/)

[Download MountAlpha-Binance-Setup.exe](https://github.com/hkv-ink/bitcoin-trading-bot-binance/releases/latest/download/MountAlpha-Binance-Setup.exe). Find the version history and `SHA256SUMS.txt` on the [latest release page](https://github.com/hkv-ink/bitcoin-trading-bot-binance/releases/latest). This is the English Binance edition. For the Chinese OKX edition, see [MountAlpha OKX Edition](https://github.com/hkv-ink/bitcoin-trading-bot-okx).

## Bitcoin and Ethereum on Binance Futures

| Market | Contract symbol |
| --- | --- |
| Bitcoin (BTC) | `BTCUSDT` perpetual |
| Ethereum (ETH) | `ETHUSDT` perpetual |

Both markets are selectable in the client. Simulation and live trading have separate symbol settings. This is futures trading software, not a Binance spot bot or an Ethereum wallet.

## Installation and First Launch

1. Use a 64-bit Windows computer with Microsoft Edge WebView2. Before running the installer, verify that its SHA-256 matches `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\MountAlpha-Binance-Setup.exe
   ```
2. Open **MountAlpha Flow** from its Start menu or desktop shortcut. Start with the simulated account; a Binance API key is not needed for simulation.
3. Live execution is separate and starts paused. It requires a valid device license, a configured Binance account, and explicit start. Do not enable live trading in two installations against the same account. Do not uninstall an existing live installation to resolve an update refusal.

## FAQ

**Does this support OKX or Binance spot?** No. This download is for Binance USDT perpetual futures. The Chinese OKX version is a separate download with separate settings and authorization.

**Does the installer include customer data?** Installers are distributed without customer account credentials or ledgers. Never share your API secret or paste it into GitHub Issues or support messages.

**Is simulated performance a promise of live performance?** No. Leveraged trading can result in substantial losses. Simulation and historical results do not predict future results. Verify that the software and the exchange product are permitted where you live. MountAlpha is not an official Binance product.

## Other exchange editions

- [OKX Chinese edition](https://hkv-ink.github.io/bitcoin-trading-bot-okx/): Windows client for OKX USDT perpetual futures.
- [EasiCoin Chinese edition (分析大师)](https://hkv-ink.github.io/bitcoin-trading-bot-okx/easicoin/): Windows client for EasiCoin USDT perpetual futures.

Account settings and device authorization are separate for each edition. Check local eligibility and product availability before use.

## Support

Use **Support** inside the app for compatibility and licensing questions. Include the application version and the problem description, with account identifiers and secrets removed.

The open-source support companion's [corresponding source, build instructions and license notices](https://github.com/hkv-ink/bitcoin-trading-bot-binance/releases/latest/download/MountAlpha-Binance-Support-Source.zip) are a separate attachment. They do not include the proprietary trading strategy.
