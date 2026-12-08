# ICT / SMC Toolkit

An original open-source TradingView indicator concept in Pine Script v6.

## Included
- Configurable Asia, London, New York AM and PM sessions with high/low levels.
- Confirmed swing structure with BOS and CHoCH labels.
- Optional HH / HL / LH / LL swing labels.
- Three-candle bullish and bearish Fair Value Gaps, ATR size filter, midpoint and filled-zone cleanup.
- Alerts for structure breaks and newly formed FVGs.

## Default session template
New York timezone:
- Asia 20:00–00:00
- London 02:00–05:00
- NY AM 09:30–11:00
- NY PM 13:30–16:00

Tune sessions for your market, broker feed and daylight-saving conventions.

## Limitations / roadmap
This is an early public implementation and still requires compilation and chart testing in TradingView. Session levels are plotted and stop extending after the first breach; explicit sweep labels/alerts are the next planned module. BOS/CHoCH relies on confirmed pivots, so detection is delayed by the configured right-side pivot length. FVGs are basic three-candle imbalances, not trade recommendations.

## Install
Open TradingView → Pine Editor → New indicator, paste `ict_smc_toolkit.pine`, save, and add to chart.

## License
MIT. See LICENSE.
