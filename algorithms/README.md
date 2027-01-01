# Decision rules for A–D

## Conceptual pseudocode

1. For each candidate, check data completeness, liquidity, cooldown, funding and risk flags.
2. If the common filters fail, stop evaluating that candidate for entry.
3. Record whether there is a lower high, a confirmed price decline and a contraction in the dollar value of open interest.
4. Evaluate D independently of those three signals. Evaluate A and C only when a lower high coincides with at least one additional signal. B specifically requires the price decline.
5. Set each variant’s stop. Recheck price and funding, then apply the risk limits separately to each portfolio.
6. Record each decision and the reason for any rejected entry.

## Hypothetical example

Assume a seven-day high of 100 and that all common filters pass. The table shows signal eligibility before portfolio limits.

| Lower high | Hourly close | Current price | Six-hour change in USD open interest | Eligible variants |
| --- | ---: | ---: | ---: | --- |
| No | 79 | 78 | −18% | D |
| Yes | 79 | 83 | −18% | A, C, D |
| Yes | 79 | 78 | −4% | A, B, C, D |
| Yes | 84 | 83 | −4% | D |

In the second row, the price has recovered above 80. The drop in open interest still confirms A and C. B fails its price test.

[A · Structure](structural-confirmation/README.md) · [B · Decline](drawdown-confirmation/README.md) · [C · Volatility](volatility-adaptive/README.md) · [D · Control](control-group/README.md)

[MTS index](../README.md)
