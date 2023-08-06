This documentation is currently under construction!

# Welcome to Algo-weaver
Algo-weaver is a algorithmic trading platform written in Python.  This program is made available with a GPL v3 license.  Please familiarise yourself with the terms of this licence.  No closed-sourcing or commercialising any of this code.

You should be somewhat familiar with Python if you want to use Algo-weaver.  It's intended for people wanting to develop their own trading strategies, and as such requires some tinkering.

Say you invented a new trading indicator that you thought might make you money and you decided to use Algo-weaver as your platform to do it.  The high-level steps you would follow would be:
- Use an [[exchange|exchanges]] already set up in Algo-weaver, or create a new one.
- Use a [[dataset|datasets]] already set up in Algo-weaver, or create a new one.
- Use an [[instrument|instruments]] already set up in Algo-weaver, or create a new one.
- Create a new [[indicator|indicators]].
- Create a new [[strategy|strategies]] that uses your indicator, or even a combination of indicators to create [[orders]].
- Create a new [[graph|graphs]] to display the indicator and the trading results of the strategy.
- (Optionally) create or use a [[communicator|communicators]] to interact with Also-weaver remotely.
- Create a new [[backtest|backtests]] to pull everything so far together
- Run your backtest and tinker until you are happy.
- Create a new [[bot|bots]] to trade your indicator|strategy live.