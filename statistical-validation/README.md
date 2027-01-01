# Statistical validation

## Comparing A–D

Group closed trades by contract and seven-day entry window. Positions in the same contract or week can move together.

- Calculate mean net return in R. Profit factor equals gross gains divided by the absolute value of gross losses. If there are no losses, mark the ratio as unavailable.
- For paired comparisons, match contract, observation time and entry time across all four variants. Also report all trades to capture the effect of rejected signals.
- Once the sample contains at least 30 trades, five contracts and five time windows, independently resample contracts and windows with replacement. Weight each cell by the product of its selection counts in the two dimensions.
- Run 2,000 replicates with random seed 491. If more than 1,800 replicates are nonempty, use the 2.5th and 97.5th percentiles as the 95% interval bounds.

## Sequential evaluation

Record when the 30th trade closes. Sort trades entered after that cutoff by entry time and report the mean for each complete block of ten. Exclude positions opened before the cutoff. Keep the rules fixed when evaluating successive blocks.

## Historical benchmark interval

The seven-asset benchmark uses a separate method. Draw 26 circular seven-day blocks per replicate with replacement from the 180-day calendar. A block that crosses the end of the period wraps to the beginning. Exclude days without an event when calculating the mean. Run 5,000 replicates with random seed 42.

This interval describes uncertainty in the benchmark mean. An interval spanning zero leaves the direction of any advantage unresolved. The 120-day and 60-day split is descriptive and provides no independent validation.

[Methodological references](../references/README.md)

[MTS index](../README.md)
