# ICT / SMC Toolkit

An original open-source TradingView indicator project in Pine Script v6 for ICT and Smart Money Concepts traders.

## Indicators

### 1. Main ICT / SMC Toolkit
File: `ict_smc_toolkit.pine`

- Configurable Asia, London, New York AM and PM sessions with high/low levels.
- Confirmed swing structure with BOS and CHoCH labels.
- Optional HH / HL / LH / LL swing labels.
- Three-candle bullish and bearish Fair Value Gaps, ATR size filter, midpoint and filled-zone cleanup.
- Alerts for structure breaks and newly formed FVGs.

### 2. Quarterly Theory Ribbon
File: `quarterly_theory_ribbon.pine`

A separate lower-pane visual with two time-aligned ribbons:
- Daily 6-hour quarters: Q1 Asia 18:00–00:00, Q2 London 00:00–06:00, Q3 New York 06:00–12:00, Q4 PM 12:00–18:00.
- New York 90-minute quarters: Q1 06:00–07:30, Q2 07:30–09:00, Q3 09:00–10:30, Q4 10:30–12:00.
- Configurable timezone, colors, labels and ribbon thickness.

The ribbon is based on the published Quarterly Theory overview from Trader Daye: https://traderdaye.com/

## Default session template for the main indicator

New York timezone:
- Asia 20:00–00:00
- London 02:00–05:00
- NY AM 09:30–11:00
- NY PM 13:30–16:00

Tune sessions for your market, broker feed and daylight-saving conventions.

## Install

Open TradingView → Pine Editor → New indicator, paste the desired `.pine` file, save, and add it to the chart. The Quarterly Theory Ribbon is a companion pane indicator and can be added alongside the main overlay indicator.

## Limitations / roadmap

These are early public implementations and still require compilation and chart testing in TradingView. Session levels are plotted and stop extending after the first breach; explicit sweep labels/alerts are planned. BOS/CHoCH relies on confirmed pivots, so detection is delayed by the configured right-side pivot length. FVGs are basic three-candle imbalances, not trade recommendations. The Quarterly Theory Ribbon visualizes time boundaries only; it does not infer market bias or trade signals.

## License

MIT. See LICENSE.
