# ICT Session & Liquidity Engine (Pine Script v5)

Open-source TradingView Pine Script v5 indicator built by **QuantPulse Labs** for intraday liquidity mapping across **XAUUSD, XAGUSD, Forex majors, and Crypto** on 5m–15m timeframes.

## Features
- **Previous Day High & Low (`PDH` / `PDL`):** Dynamic daily step-lines plotted automatically across intraday charts.
- **Asian Session Range Box (`00:00–07:00 UTC`):** Real-time accumulation box highlighting Asian highs and lows.
- **Killzone Overlays:** Clean UTC background shading for **London Killzone (`07:00–10:00 UTC`)** and **New York Killzone (`12:00–15:00 UTC`)**.
- **Liquidity Sweep Signals:** Flags wick sweeps and rejections at PDH, PDL, Asian High, and Asian Low with built-in TradingView `alertcondition` hooks.

## Installation on TradingView
1. Copy the contents of [`quantpulse_ict_liquidity.pine`](./quantpulse_ict_liquidity.pine).
2. Open **TradingView** → **Pine Editor** at the bottom of your chart.
3. Paste the code, click **Save**, and select **Add to chart**.
4. Recommended chart timeframes: **5m** or **15m**.

## QuantPulse Labs
- **GitHub:** [github.com/quantpulselabs](https://github.com/quantpulselabs)
- **Telegram:** [t.me/Quantpulselabs](https://t.me/Quantpulselabs)
- **X:** [@quantpulselabs](https://x.com/quantpulselabs)
