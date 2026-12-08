# Quarterly Theory Ribbon

This companion indicator renders two time-aligned ribbons in a dedicated lower pane.

## Framework times

Based on the published Quarterly Theory overview from Trader Daye, using New York time:

### Daily 6-hour quarters
- Q1 — Asia: 18:00–00:00
- Q2 — London: 00:00–06:00
- Q3 — New York: 06:00–12:00
- Q4 — PM: 12:00–18:00

### New York 90-minute quarters
- Q1 — Open: 06:00–07:30
- Q2: 07:30–09:00
- Q3: 09:00–10:30
- Q4: 10:30–12:00

## Visual design
- Lower ribbon: four daily 6-hour quarters.
- Upper ribbon: four 90-minute quarters, displayed only during 06:00–12:00 New York time.
- Colors and ribbon thickness are configurable.
- Labels are placed at the temporal midpoint of each quarter.

## Notes
This is a time-visualization layer, not a signal generator. It does not infer accumulation, manipulation, distribution, bias, or trade entries. The chart's symbol timezone is not used; the configured timezone defaults to America/New_York. Validate behavior on the chart's timeframe and feed, especially when bars do not align exactly with quarter boundaries.

## Official reference
Trader Daye — Quarterly Theory overview: https://traderdaye.com/
