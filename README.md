# MTS · Price reversals after sharp rallies

Does waiting for a weakening rebound improve short returns after costs on Binance USD-M perpetual futures? A short position gains when prices fall. The main risk in this study is a renewed rally after an initial decline.

**Preliminary finding** · Across 135 historical events, closing half the position at 1R did not improve average returns at any of the three stop distances tested. This benchmark compares exit rules only. Whether any of the four signal variants has an edge remains an open question.

[Benchmark results](research-results/README.md) · [Decision diagrams](diagrams/README.md) · [Study design](methodology/README.md)

## Four variants

| Variant | Research question | Comparator |
| --- | --- | --- |
| [A · Price structure](algorithms/structural-confirmation/README.md) | Does a weakening rebound help screen signals? | D |
| [B · Confirmed decline](algorithms/drawdown-confirmation/README.md) | What changes when a 20% decline is mandatory? | A |
| [C · Volatility](algorithms/volatility-adaptive/README.md) | What changes when volatility determines the stop distance instead of price structure? | A |
| [D · Control](algorithms/control-group/README.md) | What happens when the structural confirmation requirement is removed? | A |

## Reading guide

1. [Pseudocode and worked examples](algorithms/README.md)
2. [Prices, costs and risk units](mathematical-models/README.md)
3. [Risk budgets and position limits](risk-management/README.md)
4. [Historical test protocol](backtesting/README.md)
5. [Statistical validation and uncertainty](statistical-validation/README.md)
6. [Data sources and references](references/README.md)

This exploratory study describes simulated trades. Historical results do not guarantee future performance.
