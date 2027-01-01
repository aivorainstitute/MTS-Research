# Portfolio risk budgets

Each variant has its own simulated portfolio. Recalculate limits before each new entry.

| Check | Rule |
| --- | --- |
| Risk per position | At most 1.5% of current equity |
| Combined risk | Planned losses capped at 3% of current equity |
| Capacity | Up to three positions with isolated margin and 1× to 3× leverage |
| Correlation | Reject if the highest correlation with an open position reaches 0.70, using 48 hourly log returns |
| Holding period | Up to 24 hours per position |
| Daily loss limit | Block new entries once equity reaches or falls below 97% of the opening reference for the day in Western Indonesian Time (UTC+7) |

## Remaining capacity

Set the daily floor at 97% of reference equity. Measure current equity above that floor, then repeat the calculation assuming all open positions hit their stops. The second estimate includes fees and negative funding without relying on positive funding.

Use the smallest of the two estimates, remaining combined risk capacity and the individual position limit. If the daily lock is active or the budget is exhausted, skip the entry.

**Hypothetical example.** With reference equity of 1,000, current equity of 975 and no open positions, the floor is 970. The individual position limit is 14.625, but only 5 remains above the floor. If equity touches 970 and recovers to 980, entries remain locked until the next day in UTC+7.

These limits govern entry decisions. Price gaps, delayed observations and liquidation can lead to larger losses.

[MTS index](../README.md)
