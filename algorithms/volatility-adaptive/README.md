# C · Volatility-based stop

C uses A’s entry signals. The stop distance follows recent price fluctuations.

Calculate true range for each of the last 14 completed hourly bars. Use the arithmetic mean as the average true range (ATR). Add twice the ATR to the market price before entry slippage. A wider stop reduces the number of units for a fixed risk budget.

**Example.** A market price of 80 and an ATR of 3 give a stop of 86. At the same price with an ATR of 5, the stop becomes 90. Ignoring costs, a risk budget of 30 permits five units in the first case and three in the second.

Compare returns in R and the frequency of stop hits. Changes in position size make nominal profit alone less informative.

[Return to the A–D examples](../README.md)

[MTS index](../../README.md)
