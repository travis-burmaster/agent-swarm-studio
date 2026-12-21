# Skill: S&P 500 Multi-Horizon Direction Forecast

## Purpose
Produce calibrated next-day, next-week, and next-month direction probabilities for
the S&P 500, grounded in fetched data and scored against a base-rate benchmark.

## Step-by-Step Process

### 1. Fix the clock
- Record the current time in US/Eastern.
- Identify the last official SPX close and whether the cash session is open.
- Use the NYSE holiday calendar to compute target dates: 1D = next trading day,
  1W = 5 trading days ahead, 1M = 21 trading days ahead.
- Flag half-days (day after Thanksgiving, Christmas Eve, July 3) and holiday weeks.
  Volume is thin and ranges are usually narrower.

### 2. Pull price history and compute base rates
Fetch at least 10 years of SPX daily closes (stooq `^spx`, or Yahoo `^GSPC`).
Compute, from the data, the share of positive returns over 1, 5, and 21 trading days.
Use these as your starting P(up). Long-run values are roughly 53% (1D),
56% (1W), and 62–63% (1M), but recompute them; do not hard-code.

Also compute from the same data:
- 20-day realized volatility (annualized) → daily σ ≈ RV / √252
- Distance from the 20-, 50-, and 200-day simple moving averages
- 14-day RSI and the 2-day RSI
- Returns over the last 1, 5, and 21 days
- Count of consecutive up/down closes

See `references/signal-playbook.md` for how each reading maps to a score.

### 3. Score the six signal groups (−2 to +2)
| Group | Primary inputs | Horizons it matters most for |
|-------|---------------|------------------------------|
| Trend | Price vs. 50/200 DMA, 50 vs. 200 DMA slope | 1W, 1M |
| Momentum / Mean reversion | RSI(2), RSI(14), streaks, 5-day return | 1D, 1W |
| Volatility | VIX level, VIX/VIX3M ratio, VIX change, RV vs. IV | All |
| Breadth | % above 50/200 DMA, A/D line, new highs − new lows, RSP/SPY | 1W, 1M |
| Macro / Rates / Credit | 10Y and 2Y yields (5-day change), DXY, HY spread, Fed path | 1M |
| Sentiment / Positioning | AAII bull−bear, put/call, COT, flows | 1W, 1M (contrarian) |

Score each group from evidence, cite the source, and tag it
`[CONFIRMED]` (fetched today) or `[UNVERIFIED]` (stale or secondary).

### 4. Apply horizon weights
Default weights (adjust only with a stated reason):

| Group | 1D | 1W | 1M |
|-------|----|----|----|
| Overnight futures / global session | 0.30 | 0.05 | 0.00 |
| Trend | 0.05 | 0.20 | 0.30 |
| Momentum / Mean reversion | 0.30 | 0.25 | 0.10 |
| Volatility | 0.15 | 0.15 | 0.15 |
| Breadth | 0.05 | 0.15 | 0.20 |
| Macro / Rates / Credit | 0.05 | 0.10 | 0.15 |
| Sentiment / Positioning | 0.10 | 0.10 | 0.10 |

For 1D, score overnight ES futures and the Asia/Europe session on the same −2..+2 scale.
The overnight read decays fast: ignore it after the cash open.

### 5. Convert to probability
- Weighted score S ranges from −2 to +2.
- P(up) = base_rate + S × step, where step = 4 points (1D), 6 points (1W), 8 points (1M).
- Clamp to 30–70% (1D), 25–75% (1W), 20–85% (1M). Going past 65% (1D) or 80% (1M)
  needs an explicit written justification.
- Direction label: UP if P(up) ≥ 55%, DOWN if ≤ 45%, else NEUTRAL.
- Confidence: High if ≥ 4 of 6 groups agree in sign and no major event is in the window;
  Medium if 3 agree; Low otherwise.

### 6. Event overlay
For each scheduled catalyst inside a horizon window (FOMC decision and presser,
CPI, PCE, NFP, GDP, mega-cap earnings, monthly/quarterly OPEX, Treasury refunding,
debt-ceiling or shutdown deadlines):
- Widen the expected range by 25–50% for that horizon.
- Shrink (P(up) − base_rate) by a third. Binary events reduce edge.
- List the event, date, and time in the Event Calendar table.

### 7. Expected range
Use implied volatility when available: daily σ ≈ VIX / √252 (in %), then scale by
√n for n trading days. Fall back to 20-day realized volatility if VIX is unavailable.
Report the range as ±% and as SPX levels.

### 8. Score the track record
Load prior forecasts from memory, resolve the ones whose target dates have passed,
and report hit rate and Brier score by horizon next to the base-rate Brier
(`base_rate × (1 − base_rate)` for a constant forecaster). Fewer than 30 scored
forecasts: say the sample is too small to judge.

## Output
Follow the Output Format in `agents/market-analyst/prompt.md`, including the
machine-readable JSON block so the forecast can be stored and scored.
