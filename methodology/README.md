# Study design

The **unit of observation** is one contract at one screening time. The same asset may appear repeatedly. Each observation can produce zero to four entries across separate simulated portfolios.

## Candidate selection

Rank contracts by their 24-hour price change. Select up to ten candidates that satisfy either condition.

- The price rose by at least 30% over 24 hours.
- The contract ranks in the top ten, its return is positive, and the latest completed hour’s trading volume is at least three times the mean of the preceding 24 hours. This comparison requires 25 consecutive completed hourly bars.

Classify BTC as rising at a 24-hour return of +2% or higher, falling at −2% or lower, and sideways in between. If the reference price is missing, record the regime as unknown.

## Common filters

Require at least 15 million USDT in 24-hour trading volume. Critical inputs cover spot versus perpetual volume, short crowding and funding. Reject candidates with missing critical inputs, an active cooldown or at least two active risk flags. A funding rate below −0.5% per interval blocks entry on its own.

Other flags include proximity to the highest price in the observed history and a low share of supply in circulation. Missing data do not establish that a risk is absent.

## Outcomes

Measure mean net return per closed trade in units of R. Report the observation count, entry rate and maximum equity drawdown alongside it. A selective variant may have a high average return while covering very few observations.

[Compare decisions across A–D](../algorithms/README.md)

[MTS index](../README.md)
