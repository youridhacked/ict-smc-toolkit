# ICT × SMC PRO | NQCam Edition

Original Pine Script v6 development build for TradingView. MyFundedPerps conversion follows after its supported scripting interface is verified.

## Locked specification
- Intraday Quarterly Theory: 6-hour daily quarters, 90-minute subdivisions and optional 22.5-minute micro quarters.
- SMT: two configurable comparison symbols (defaults ES and YM for NQ charts).
- Dual-confirmation SMT: experimental confluence marker when both comparison symbols confirm divergence on the same bar. This is not represented as a canonical ICT/SSMT definition.
- NQCam-inspired session backgrounds, highs/lows, session labels and NY opening levels.
- Daily/weekly/monthly open markers.
- BOS/CHoCH, optional HH/HL/LH/LL, swing liquidity sweeps.
- FVG/IFVG, ATR threshold, midpoint and zone cleanup.

## Install
TradingView → Pine Editor → New indicator → paste `ict_smc_pro_v0_2.pine` → Save → Add to chart.

## Important
This is an initial integration build, statically reviewed but not compiled or visually verified in TradingView. Test on NQ first with comparison symbols available on your TradingView data plan. SMT needs synchronized compatible feeds and chart timeframes. Timezone defaults to America/New_York; tune sessions to match the NQCam reference and instrument feed.

The user-provided Quarterly Theory source is licensed MPL-2.0 and credits Danielliuks. This first integration is an independent implementation of the selected intraday time concepts, not a copied source port.

## Known scope limits
- Session highs/lows are drawn and stop extending after a first breach; explicit session-level sweep labels remain to be added.
- Opening-level plotting is a first pass and should be checked on the intended NQ chart timeframe.
- Dual-confirmation SMT is experimental and is not a full sequential SMT model.
- FVG inversion/mitigation behavior needs visual validation and refinement.
- NQCam exact feature parity requires comparing the user's reference settings/screenshots.
- MFP port requires API/scripting compatibility research.

## Next
Compile and test, then fix issues before expanding SSMT and NQCam feature parity.
