# ICT × SMC PRO | NQCam Edition

Original Pine Script v6 development build for TradingView, with a later MyFundedPerps port planned after MFP's scripting interface is verified.

## Locked specification
- Intraday Quarterly Theory: 6-hour daily quarters, 90-minute quarters, optional 22.5-minute micro cycle.
- SMT: two configurable comparison symbols (defaults ES and YM for NQ charts).
- Sequential SMT: experimental same-bar dual-comparison confirmation only; this is not represented as a canonical ICT/SSMT definition.
- NQCam-inspired sessions: Asia, London, NY AM, NY PM; session ranges and labels; NY opening levels; daily/weekly/monthly open markers.
- Market structure: swing pivots, BOS/CHoCH, optional HH/HL/LH/LL and swing liquidity sweeps.
- FVG / IFVG: three-candle gaps, ATR threshold, inversion on close through far boundary, mitigation cleanup.

## Install
TradingView → Pine Editor → New indicator → paste `ict_smc_pro_v0_2.pine` → Save → Add to chart.

## Important
This is an initial integration build and has not yet been compiled or visually verified in TradingView. Test on NQ first with the ES and YM comparison feeds selected to match your broker. SMT requires compatible synchronized data and chart timeframes. Session settings default to New York time and may need adjustment to match the exact NQCam reference.

The uploaded Quarterly Theory reference source is separately licensed under MPL-2.0; this implementation is a clean-room time-cycle implementation and does not copy its source.

## Planned next
- Dedicated sequential SMT logic after rule specification is confirmed.
- Full NQCam feature parity audit against the user's screenshots/settings.
- Proper visual ribbon/pane treatment and performance tuning.
- MFP port after its supported scripting API is confirmed.
