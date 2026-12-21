# Signal Playbook — Reading → Score

Starting heuristics for turning each reading into a −2..+2 score. They are
deliberately simple. Recalibrate them against your own scored track record.

## Trend
| Reading | Score |
|---------|-------|
| Above rising 50 and 200 DMA, 50 > 200 | +2 |
| Above 200 DMA, below 50 DMA | +1 |
| Within ±1% of 200 DMA, slope flat | 0 |
| Below 200 DMA, above 50 DMA | −1 |
| Below falling 50 and 200 DMA, 50 < 200 | −2 |

## Momentum / Mean reversion
Short horizons on an index tend to mean-revert inside an uptrend.
| Reading | 1D / 1W score |
|---------|---------------|
| RSI(2) < 10 and price above 200 DMA | +2 |
| 3+ consecutive down closes above 200 DMA | +1 |
| RSI(2) between 30 and 70 | 0 |
| RSI(2) > 90 after 5+ up days | −1 |
| RSI(14) > 75 with breadth diverging | −1 to −2 |
For 1M, weight RSI(14) and 21-day return as momentum (strength follows strength)
rather than mean reversion.

## Volatility
| Reading | Score |
|---------|-------|
| VIX < 15, VIX/VIX3M < 0.85, falling | +1 |
| VIX 15–20, contango | 0 to +1 |
| VIX 20–30, curve flattening | −1 |
| VIX/VIX3M > 1.0 (backwardation) | −2 for 1D/1W; can flip to +1 for 1M after a spike peaks (capitulation) |
| VIX up > 20% in a day | −1 for 1D; watch for reversal |

## Breadth
| Reading | Score |
|---------|-------|
| > 70% of members above 50 DMA and rising; new highs expanding | +2 |
| 50–70% above 50 DMA | +1 |
| 40–50% | 0 |
| Index near highs but < 40% above 50 DMA (narrow leadership) | −1 |
| < 20% above 50 DMA | −1 for trend, but oversold: +1 for 1M |

## Macro / Rates / Credit
| Reading | Score |
|---------|-------|
| HY spread tightening, yields stable, dollar steady or weaker | +1 to +2 |
| 10Y yield up > 25 bp in 5 days | −1 |
| HY spread widening > 50 bp in a month | −2 |
| Dollar index up > 2% in a month | −1 |
| Fed path repricing hawkish into a meeting | −1 |

## Sentiment / Positioning (contrarian)
| Reading | Score |
|---------|-------|
| AAII bull−bear spread < −20 | +1 to +2 |
| Equity put/call 5-day avg > 0.80 | +1 |
| AAII bull−bear > +30 and put/call < 0.50 | −1 |
| Extreme CTA/leveraged long positioning reported | −1 |

## Seasonality and calendar (tiebreakers only, max ±0.5)
- Pre-holiday sessions and the turn of the month have historically leaned positive.
- OPEX week can pin price; the week after monthly OPEX has historically been weaker.
- December's second half has historically leaned positive (the "Santa Claus rally"
  window covers the last 5 sessions of December and the first 2 of January).
- Midterm-year and election-cycle effects are weak and noisy. Mention, don't weight.
Verify any seasonal claim against the fetched history before using it.
