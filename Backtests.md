Backtests are wrapper objects that use [[indicator|indicators]] objects to calculate trading indicators on data defined in a [[dataset|datasets]] about an [[instrument|instruments]] obtained from an [[exchange|exchanges]] to run a [[strategy|strategies]] on the data and provide feedback by way of a report and a [[graph|graphs]].

Backtest objects should have the "Backtest" parent class.
The main methods of a backtest are:
## Initialise
- Set up the class parameters and use an [[exchange|exchanges]] object (e.g. Binance) and an [[instrument|instruments]] object (e.g. BTCUSDT) to load data from the exchange.
- They then use one or more [[indicator|indicators]] objects to calculate custom indicators on the data.

## Run
- Step through the candles and execute the [[strategy|strategies]] object as it goes to determine profitability, win ratio etc.

## Report
- Print the results of the backtest to console.

## Graph
- Produce a chart of the backtest using a defined [[chart|charts]] object.


