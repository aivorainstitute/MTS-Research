# Data sources and further reading

## Market data

[Binance · Kline/Candlestick Data](https://developers.binance.com/en/docs/products/derivatives-trading-usds-futures/market-data/rest-api/Kline-Candlestick-Data) describes opening, high, low and closing prices and bar timestamps. The benchmark uses hourly bars for seven USDT perpetual contracts. The [test protocol](../backtesting/README.md) lists the assets and observation period.

## Statistical methods

[Art B. Owen · The pigeonhole bootstrap](https://arxiv.org/abs/0712.1111) discusses resampling data with two crossed dimensions. MTS uses contracts and time windows. The replicate counts and sample thresholds are study design choices.

[Rob J. Hyndman and George Athanasopoulos · Time series cross-validation](https://otexts.com/fpp3/tscv.html) explains why chronological order matters in evaluation. MTS evaluates successive blocks of trades under fixed rules.

## Result provenance

The tables report a recalculation using the MTS historical price sample. The sources above describe the data and analytical methods. The decision thresholds, cost assumptions and empirical findings belong to this study. Independent replication requires collecting historical prices again because the raw dataset is not included.

[MTS index](../README.md)
