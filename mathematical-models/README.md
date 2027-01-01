# Price and cost models

## Price signals

For a seven-day high P and current price S, the percentage decline is **100 × (1 − S/P)**. A positive value indicates a price below the peak. Variant B tests the 20% threshold at both the hourly close and the current price.

Given a high H, a low L and a previous close C, true range is **max(H, C) − min(L, C)**. Variant C averages 14 hourly ranges. If H = 85, L = 81 and C = 87, true range is 6 because the calculation includes the gap from the previous close.

## Short position returns

| Symbol | Definition |
| --- | --- |
| E | Effective entry price, 0.10% below the market price |
| X | Effective exit price, adjusted upward by 0.10% for a normal exit or 0.25% for a stop |
| q | Number of units |
| f | Fee rate of 0.0005 per side |
| F | Net funding, positive when received |
| B | Initial position risk after sizing adjustments |

For a full exit without liquidation, **net profit = q × [E − X − f × (E + X)] + F**. Divide net profit by B to express the result in R. Effective prices already include slippage, so deducting it again would double-count the cost.

**Hypothetical example.** With E = 100, X = 95, q = 2 and F = 0, net profit is 9.805. With B = 10, the return is 0.9805R.

## Risk per unit

For an effective stop fill price Z, planned loss per unit is **Z − E + f × (Z + E)**. Divide the risk budget by this loss to get the maximum quantity, then apply the available margin limit. A price gap beyond the stop may increase the actual loss.

[MTS index](../README.md)
