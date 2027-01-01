# Historical test protocol

## Research question

Does closing half a short position at 1R improve results after daily price spikes? This test uses hourly data. The available series lack some inputs needed to reconstruct the full A–D entry decisions.

## Sampling

1. Use USDT perpetual contracts for BTC, ETH, SOL, XRP, DOGE, ADA and ENJ from July 5 through December 31, 2026, in UTC. Earlier prices provide the initial lookback.
2. At 00:00 UTC each day, compare the latest close with the close 24 hours earlier. Require 25 consecutive hourly bars.
3. Select the contract with the largest increase. Skip the day if the highest return is zero or negative.
4. Simulate a short entry at the next hourly open. Use a 24-hour horizon and fixed stops 5%, 10% or 20% above the effective entry price.

## Two exit rules applied to the same events

**Baseline.** If the high reaches the stop, take the higher of the stop price and that bar’s opening price before applying slippage. If the stop is never hit, use the final close in the 24-hour window.

**Alternative.** When a closing price implies a favorable move of at least one risk unit per unit of the asset, close half at the next open. The remaining stop trails the lowest close since the trigger at a distance of 1R and can only move down. A baseline stop hit takes priority within the same bar.

The model charges 0.05% per side and applies 0.10% slippage to normal fills and 0.25% to stop fills. The sensitivity test doubles all three rates for the 20% stop. The benchmark excludes funding and liquidation.

## Limitations

The seven-asset sample limits generalization. Hourly bars conceal the order of intrabar price movements. This test does not evaluate the 0.3R or 0.5R targets or establish which A–D variant performs best.

[View benchmark results](../research-results/README.md)

[MTS index](../README.md)
