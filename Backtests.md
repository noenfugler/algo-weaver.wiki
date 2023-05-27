Backtests are wrapper objects which calculate [[indicators]] on data about an [[instrument]] obtained from an [[exchange]] to run a [[strategy]] on the data and provide feedback by way of a report and a [[graph]].

Backtest objects should have the "Backtest" parent class.
The main methods of a backtest are:
## Initialise
- Set up the class parameters and use an [[exchange]] object (e.g. Binance) and an [[instrument]] object (e.g. BTCUSDT) to load data from the exchange.
- They then use [[indicators]] object to calculate custom indicators on the data.

## Run
- Step through the candles and execute the [[strategy]] object as it goes to determine profitability, win ratio etc.

## Report
- Print the results of the backtest to console.

## Graph
- Produce a chart of the backtest using a defined [[chart]] object.


