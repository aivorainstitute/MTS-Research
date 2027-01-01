# Historical benchmark · 180 days

**Closing half the position at 1R did not improve mean returns in this sample.** On 135 of the 180 observation days, the top-ranked contract had a positive return. The remaining 45 days were skipped. All three stop distances used the same events.

| Stop distance | Baseline mean | Partial exit and trailing stop mean | Partial exits |
| --- | ---: | ---: | ---: |
| 5% | −0.07633R | −0.07770R | 9 of 135 |
| 10% | −0.03879R | −0.03879R | 0 of 135 |
| 20% | −0.02059R | −0.02059R | 0 of 135 |

At 5%, the mean difference was approximately −0.00137R per event. At 10% and 20%, the results matched because no partial exit occurred. Other market conditions could produce different outcomes.

[Download the 180-day summary (CSV)](benchmark-180d.csv) · Comma-separated columns with decimal points.

## Cost sensitivity at the 20% stop

| Period | Events | Standard costs | Double costs |
| --- | ---: | ---: | ---: |
| First 120 days | 94 | −0.01739R | −0.03151R |
| Final 60 days | 41 | −0.02791R | −0.04198R |
| Full period | 135 | −0.02059R | −0.03469R |

The 95% interval for the baseline mean at the 20% stop runs from **−0.0618R to +0.0146R** and includes zero. Returns are expressed in risk units per event. They do not measure percentage growth of a portfolio.

## Interpretation

These results apply only to the [seven-asset protocol](../backtesting/README.md), which omits funding and the full A–D filters. Changing the stop distance also changes the denominator of R. A mean closer to zero alone cannot identify the best stop distance.

[Interval estimation](../statistical-validation/README.md) · [Data sources](../references/README.md)

[MTS index](../README.md)
